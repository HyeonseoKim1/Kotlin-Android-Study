# 에러 / 빈 화면 / 로딩 상태를 한 번에 다루는 UiState 패턴

## 목차

1. 개요: 왜 화면 상태가 꼬이는가
2. 구성 요소
3. 가장 기본적인 구현
4. 상태 설계: 진실의 원천은 UiState 하나
5. 상태를 만드는 법: 데이터 소스별 구현
6. 로딩의 종류: 하나로 뭉치지 않기
7. 에러 분류와 표시
8. 빈 화면: 종류를 구분하기
9. 기존 데이터를 유지하면서 갱신하기
10. 재사용 가능한 UiStateHost
11. State와 Effect 구분하기
12. MVI에서의 상태 관리
13. 깜빡임 없이 자연스럽게 전환하기
14. 테스트
15. 흔한 실수
16. 전체 예제 (복붙용)

<br>

# 1. 개요: 왜 화면 상태가 꼬이는가

목록 화면 하나만 해도 사용자가 보게 되는 상황은 여러 가지다.

1. 처음 불러오는 중이다.
2. 불러왔는데 데이터가 없다. (처음부터 없음 / 검색 결과 없음)
3. 불러오지 못했다. (인터넷 없음 / 서버 오류)
4. 목록이 있는 상태에서 새로고침 중이다.
5. 목록이 있는 상태에서 새로고침이 실패했다.
6. 목록에서 항목을 지우려는데 실패했다.

이걸 `isLoading`, `error`, `items` 같은 값으로 따로 들고 있으면 "로딩 중인데 에러도 있음", "에러인데 빈 목록으로 보임" 같은 **불가능한 조합**이 생긴다. 화면마다 이 조합을 다르게 처리하면 같은 앱 안에서 로딩, 에러, 빈 화면의 모양과 동작이 제각각이 된다.

해결 원칙은 세 가지다.

- 화면의 상태는 `UiState` **하나의 sealed 타입**으로 표현해서 불가능한 조합을 타입 수준에서 없앤다.
- 상태를 **결정**하는 일은 ViewModel이 하고, **그리는** 일은 재사용 가능한 `UiStateHost` 하나가 한다.
- 화면 전체를 대체하는 상태(로딩, 에러)는 **보여줄 데이터가 없을 때만** 쓰고, 데이터가 있으면 유지한 채 갱신과 오류를 얹어서 보여준다.

데이터 흐름은 다음과 같다.

```text
Repository(예외를 던짐) -> ViewModel(try/catch -> UiState로 변환) -> UiStateHost(상태별 화면) -> 사용자
                                  ^                                          |
                                  +------------- Intent(Retry/Refresh) ------+
```

<br>

# 2. 구성 요소

| 구성 요소 | 역할 |
| --- | --- |
| `UiState<T>` | 화면의 상태. `Loading` / `Content` / `Error` 중 하나 |
| `UiError` | 사용자에게 보여줄 오류의 종류 (네트워크, 서버, 없음, 알 수 없음) |
| `Throwable.toUiError()` | 예외를 `UiError`로 분류하는 순수 함수 |
| `UiStateHost` | 상태에 따라 로딩, 에러, 빈 화면, 콘텐츠를 그리는 공용 Composable |
| `ErrorView` / `EmptyView` / `LoadingView` | 상태별 기본 화면 (앱 전체에서 같은 모양) |
| `RefreshErrorBanner` | 기존 데이터를 보여주면서 "새로고침 실패"를 알리는 배너 |
| `ViewModel` | 로드, 재시도, 새로고침을 처리하고 `UiState`를 만든다 |
| `Effect` | 스낵바처럼 한 번만 알리는 오류 (액션 실패 등) |

<br>

# 3. 가장 기본적인 구현

가장 흔한 형태는 값을 따로 들고 화면에서 `if`로 분기하는 것이다.

```kotlin
data class PostListState(
    val isLoading: Boolean = false,
    val error: String? = null,
    val items: List<Post> = emptyList(),
)

@Composable
fun PostListScreen(state: PostListState) {
    when {
        state.isLoading -> CircularProgressIndicator()
        state.error != null -> Text(state.error)
        state.items.isEmpty() -> Text("게시글이 없어요")
        else -> LazyColumn { items(state.items) { PostRow(it) } }
    }
}
```

```kotlin
fun load() {
    viewModelScope.launch {
        _state.update { it.copy(isLoading = true) }
        try {
            val posts = repository.load()
            _state.update { it.copy(isLoading = false, items = posts) }
        } catch (e: Exception) {
            _state.update { it.copy(isLoading = false, error = e.message) }
        }
    }
}
```

동작은 하지만 곧 문제가 보인다.

- 초기 상태가 `isLoading = false`, `items = emptyList()`라서 **첫 프레임에 "게시글이 없어요"가 번쩍**한다.
- 에러가 난 뒤 재시도하면 `error`를 지우지 않는 한 로딩과 에러가 동시에 켜진다.
- 새로고침을 `isLoading = true`로 처리하면 **목록이 사라지고 스피너만** 남는다.
- `e.message`를 그대로 보여주면 사용자는 "Unable to resolve host..." 같은 문구를 보게 된다.
- 에러를 `emptyList()`로 삼키면 "데이터가 없음"과 "불러오지 못함"을 구분할 수 없다.
- `isLoading`, `error`, `items`의 조합은 많지만 유효한 조합은 몇 개뿐이다. 나머지는 모두 버그의 씨앗이다.

이후 챕터는 이 기본형을 보완해 나간다.

<br>

# 4. 상태 설계: 진실의 원천은 UiState 하나

## 4-1. 플래그를 따로 두면 안 되는 이유

```kotlin
// 안티패턴
data class State(
    val isLoading: Boolean,
    val isRefreshing: Boolean,
    val error: String?,
    val items: List<Post>,
    val isEmpty: Boolean,
)
```

- `isLoading = true`와 `error != null`이 동시에 존재할 수 있다.
- `isEmpty`가 `items.isEmpty()`와 어긋날 수 있다.
- 화면마다 우선순위(`isLoading`이 먼저인가, `error`가 먼저인가)를 다르게 구현한다.

## 4-2. 상태를 sealed로 표현

```kotlin
sealed interface UiState<out T> {

    /** 보여줄 데이터가 아직 없는 상태에서의 로딩 */
    data object Loading : UiState<Nothing>

    /** 보여줄 데이터가 없는 상태에서의 실패 */
    data class Error(val error: UiError) : UiState<Nothing>

    /** 데이터가 있는 상태. 갱신 중이거나 갱신에 실패했어도 기존 데이터를 유지한다 */
    data class Content<out T>(
        val data: T,
        val isRefreshing: Boolean = false,
        val refreshError: UiError? = null,
    ) : UiState<T>
}
```

`Loading`과 `Error`는 `UiState<Nothing>`이라서 어떤 `T`의 `UiState`에도 대입할 수 있다. UI는 `when (state)` 하나로 끝나고, sealed라서 상태를 추가하면 빠진 분기를 컴파일러가 알려준다.

## 4-3. 상태 전이

```text
Loading ----성공----> Content
Loading ----실패----> Error
Error   ---Retry---> Loading

Content ---Refresh--> Content(isRefreshing = true)
Content(isRefreshing) ---성공---> Content(새 데이터)
Content(isRefreshing) ---실패---> Content(refreshError)     <- 기존 데이터 유지
Content(refreshError) ---Retry--> Content(isRefreshing = true)
```

핵심은 **Content에서는 절대 Loading이나 Error로 되돌아가지 않는다**는 점이다. 데이터가 있는 한 사용자는 그 데이터를 계속 볼 수 있다.

## 4-4. 초기 값은 Loading

ViewModel의 초기 상태를 `Loading`으로 둔다. 첫 프레임이 빈 화면이나 "데이터가 없어요"로 시작하지 않는다.

## 4-5. 빈 화면은 어디서 결정하는가

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| **파생**: `Content`의 `data`가 비어 있으면 UI가 빈 화면으로 표시 (`isEmpty` 조건) | `Content`로 통일되어 새로고침/갱신 처리가 같은 경로. 상태 종류가 적다 | 빈 이유(검색 결과 없음 등)는 화면이 다른 상태(`query`)를 보고 정해야 한다 |
| **1급 상태**: `UiState.Empty(reason)`을 따로 둠 | 빈 이유를 ViewModel이 결정해서 테스트하기 쉽다 | 새로고침/제거로 비었다 채워지는 전이가 늘어남. 제네릭 타입에 맞추기 번거로움 |

이 문서는 **파생 방식**을 쓴다. 비었는지는 `isEmpty` 조건으로 판단하고, 빈 이유에 맞는 문구는 화면이 `query` 같은 값으로 고른다. (8장)

## 4-6. 보조 확장

```kotlin
val <T> UiState<T>.dataOrNull: T?
    get() = (this as? UiState.Content)?.data

fun <T, R> UiState<T>.map(transform: (T) -> R): UiState<R> = when (this) {
    UiState.Loading -> UiState.Loading
    is UiState.Error -> this
    is UiState.Content -> UiState.Content(transform(data), isRefreshing, refreshError)
}
```

<br>

# 5. 상태를 만드는 법: 데이터 소스별 구현

## 5-1. 요청/응답형 (네트워크 API 한 번 호출)

가장 흔한 형태다. ViewModel이 직접 로드 함수를 가지고, 호출할 때마다 상태를 전이시킨다. 전체 코드는 12장에 있다.

```kotlin
private fun load() {
    loadJob?.cancel()                                  // 이전 요청이 남아 있으면 취소
    loadJob = viewModelScope.launch {
        val previous = _state.value.ui as? UiState.Content
        _state.update { it.copy(ui = previous?.copy(isRefreshing = true, refreshError = null) ?: UiState.Loading) }

        try {
            val posts = repository.load(_state.value.query)
            _state.update { it.copy(ui = UiState.Content(posts)) }
        } catch (e: CancellationException) {
            throw e
        } catch (e: Exception) {
            val error = e.toUiError()
            _state.update { it.copy(ui = previous?.copy(isRefreshing = false, refreshError = error) ?: UiState.Error(error)) }
        }
    }
}
```

`previous`(이전 Content)가 있으면 유지한 채 갱신 표시만 켜고, 없으면 전체 로딩으로 간다.

## 5-2. 관찰형 (Room 등 Flow가 원천)

DB가 진실의 원천이면 `Flow`를 `UiState`로 변환한다.

```kotlin
private val reload = MutableSharedFlow<Unit>(replay = 1).apply { tryEmit(Unit) }

val state: StateFlow<UiState<List<Post>>> = reload
    .flatMapLatest {
        repository.observePosts()
            .map<List<Post>, UiState<List<Post>>> { UiState.Content(it) }
            .onStart { emit(UiState.Loading) }
            .catch { emit(UiState.Error(it.toUiError())) }
    }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), UiState.Loading)

fun retry() { reload.tryEmit(Unit) }
```

- `catch`는 Flow를 **종료**시킨다. 이후 DB가 바뀌어도 더 이상 관찰하지 않으므로, 재시도를 위해 `reload` 같은 트리거로 Flow를 다시 시작한다. (`flatMapLatest`)
- `catch`는 **업스트림**의 예외만 잡는다. `collect` 안에서 터지는 예외는 잡지 못한다.
- `WhileSubscribed(5_000)`은 화면 회전 같은 짧은 끊김에서 재구독을 피한다.

## 5-3. 어떤 방식을 쓸 것인가

| 소스 | 방식 | 이유 |
| --- | --- | --- |
| 한 번 호출하는 네트워크 API | 5-1 (명시적 `load()`) | 새로고침, 검색, 재시도를 쉽게 표현 |
| Room 등 변경을 관찰하는 데이터 | 5-2 (Flow 변환) + 9장의 `combine` | 데이터가 바뀌면 자동으로 갱신 |
| 캐시 + 네트워크 갱신 | DB를 원천으로 하고 갱신 상태를 따로 합침 (9-3) | 오프라인에서도 기존 데이터를 계속 보여줌 |
| Paging | `LoadState`를 변환 (6-3) | Paging이 자체 상태를 제공 |

<br>

# 6. 로딩의 종류: 하나로 뭉치지 않기

## 6-1. 네 가지 로딩

| 종류 | 상황 | 상태 | 표시 |
| --- | --- | --- | --- |
| 최초 로딩 | 보여줄 데이터가 없음 | `UiState.Loading` | 스켈레톤 또는 전체 스피너 |
| 새로고침 / 검색 갱신 | 데이터가 있고 다시 불러오는 중 | `Content(isRefreshing = true)` | 기존 목록 유지 + 상단 인디케이터 |
| 추가 로딩 | 페이징에서 다음 페이지 | 리스트 하단의 footer 상태 | 목록 끝의 스피너 / 재시도 |
| 사용자 액션 진행 | 저장, 삭제 같은 버튼 동작 | 별도 필드 (`isSaving`, `deletingIds`) | 버튼 비활성 + 스피너 |

**화면 전체를 대체하는 로딩은 보여줄 데이터가 없을 때만 쓴다.** 새로고침이나 검색어 변경에 전체 스피너를 쓰면 목록이 사라졌다 나타나서 화면이 깜빡인다.

## 6-2. 액션 진행은 화면 상태와 분리한다

저장, 삭제 같은 액션의 진행 상태를 `UiState.Loading`으로 표현하면 멀쩡한 목록이 스피너로 바뀐다. 화면 상태와 별개의 필드로 둔다.

```kotlin
data class PostListState(
    val query: String = "",
    val ui: UiState<List<Post>> = UiState.Loading,
    val deletingIds: Set<Long> = emptySet(),    // 삭제 중인 항목만 흐리게 표시
)
```

## 6-3. Paging과 함께 쓰기

Paging 3는 자체 `LoadState`(`refresh`, `append`, `prepend`)를 제공한다. 같은 규칙으로 변환한다.

```kotlin
val posts = viewModel.posts.collectAsLazyPagingItems()
val refresh = posts.loadState.refresh

when {
    refresh is LoadState.Loading && posts.itemCount == 0 -> LoadingView()
    refresh is LoadState.Error && posts.itemCount == 0 ->
        ErrorView(refresh.error.toUiError(), onRetry = { posts.retry() })
    posts.itemCount == 0 -> EmptyView(message = stringResource(R.string.posts_empty))
    else -> LazyColumn {
        items(posts.itemCount, key = posts.itemKey { it.id }) { index -> posts[index]?.let { PostRow(it) } }
        item { AppendFooter(posts.loadState.append, onRetry = { posts.retry() }) }   // 하단 스피너/재시도
    }
}
```

- `refresh`는 전체 갱신(= 이 문서의 `Loading` / `Error`와 같은 개념)이고 `append`는 하단 추가 로딩이다. 이미 `itemCount > 0`이면 `refresh` 오류가 와도 화면을 에러로 바꾸지 않고 배너로 알린다.

<br>

# 7. 에러 분류와 표시

## 7-1. 에러를 분류해야 하는 이유

"문제가 발생했어요" 하나로는 사용자가 무엇을 해야 하는지 알 수 없다. 오류의 종류에 따라 안내와 행동이 달라진다.

| 분류 | 예 | 표시 | 사용자 행동 |
| --- | --- | --- | --- |
| 연결 오류 | 인터넷 끊김, 타임아웃 | 화면 전체 또는 배너 | 연결 확인 후 재시도 |
| 서버 오류 | 5xx | 화면 전체 | 잠시 후 재시도 |
| 찾을 수 없음 | 404 | 화면 전체 | 뒤로 가기 (재시도 의미 없음) |
| 인증 오류 | 401 | **화면 에러가 아님.** 전역에서 처리 (로그인 화면 이동) | - |
| 알 수 없음 | 그 외 | 화면 전체 + 로그/크래시 리포트 | 재시도 |

401은 인증 계층(Authenticator, `SessionManager`)이 전역으로 처리한다. 각 화면이 401을 에러 화면으로 만들지 않는다.

## 7-2. UiError

```kotlin
sealed interface UiError {
    data object Network : UiError
    data class Server(val code: Int) : UiError
    data object NotFound : UiError
    data object Unknown : UiError
}

@StringRes
fun UiError.messageRes(): Int = when (this) {
    UiError.Network -> R.string.error_network
    is UiError.Server -> R.string.error_server
    UiError.NotFound -> R.string.error_not_found
    UiError.Unknown -> R.string.error_unknown
}

val UiError.retryable: Boolean
    get() = this !is UiError.NotFound
```

메시지는 `@StringRes`로 들고 UI에서 해석한다. ViewModel이 문자열을 만들면 언어를 바꿨을 때 이전 언어가 남는다.

## 7-3. 예외 → UiError 변환

```kotlin
fun Throwable.toUiError(): UiError = when (this) {
    is IOException -> UiError.Network                 // UnknownHost, Timeout, ConnectException 등
    is HttpException -> when (code()) {
        404 -> UiError.NotFound
        in 500..599 -> UiError.Server(code())
        else -> UiError.Unknown
    }
    else -> UiError.Unknown                           // 직렬화 오류 등
}
```

Retrofit의 `HttpException`은 `IOException`이 아니라서 `IOException` 분기에 걸리지 않는다. 이 함수는 외부 의존이 없어서 단위 테스트가 쉽다. (14장)

`Unknown`은 사용자에게는 같은 문구를 보여주되 **로그나 크래시 리포트에는 원본 예외를 남긴다.** 사용자에게 `e.message`를 그대로 보여주지 않는다.

## 7-4. 연결이 복구되면 자동 재시도 (선택)

```kotlin
viewModelScope.launch {
    connectivityObserver.isOnline
        .filter { it }
        .collect {
            val ui = _state.value.ui
            if (ui is UiState.Error && ui.error == UiError.Network) load()
        }
}
```

연결 오류로 에러 화면이 떠 있을 때 네트워크가 돌아오면 사용자가 버튼을 누르지 않아도 다시 불러온다.

<br>

# 8. 빈 화면: 종류를 구분하기

## 8-1. 빈 화면의 종류

| 종류 | 문구 예 | 행동 |
| --- | --- | --- |
| 처음부터 데이터가 없음 | "아직 게시글이 없어요" | 첫 항목 만들기 유도 (CTA) |
| 검색 결과 없음 | "‘{검색어}’에 대한 결과가 없어요" | 검색어 지우기 |
| 필터 결과 없음 | "조건에 맞는 항목이 없어요" | 필터 초기화 |
| 오류로 인해 비어 보임 | **빈 화면이 아니라 `Error`** | 재시도 |

## 8-2. 에러를 빈 화면으로 보여주지 않는다

```kotlin
// 안티패턴
try { repository.load() } catch (e: Exception) { emptyList() }   // 오류가 "데이터 없음"이 된다
```

사용자는 "게시글이 없는 것"과 "불러오지 못한 것"을 구분해야 한다. 불러오지 못했다면 반드시 `Error`로 표현한다.

## 8-3. 빈 화면 컴포넌트

```kotlin
@Composable
fun EmptyView(
    message: String,
    modifier: Modifier = Modifier,
    actionLabel: String? = null,
    onAction: (() -> Unit)? = null,
) {
    Column(
        modifier = modifier.fillMaxSize().padding(32.dp).testTag("empty"),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.spacedBy(16.dp, Alignment.CenterVertically),
    ) {
        Text(message, textAlign = TextAlign.Center, style = MaterialTheme.typography.bodyLarge)
        if (actionLabel != null && onAction != null) {
            OutlinedButton(onClick = onAction) { Text(actionLabel) }
        }
    }
}
```

화면이 빈 이유에 맞는 문구를 고른다.

```kotlin
@Composable
private fun PostEmptyView(query: String, onClearQuery: () -> Unit) {
    if (query.isBlank()) {
        EmptyView(message = stringResource(R.string.posts_empty))
    } else {
        EmptyView(
            message = stringResource(R.string.posts_search_empty, query),
            actionLabel = stringResource(R.string.action_clear_query),
            onAction = onClearQuery,
        )
    }
}
```

<br>

# 9. 기존 데이터를 유지하면서 갱신하기

## 9-1. Stale-while-revalidate

데이터가 있는 상태에서 새로고침을 시작하면 **기존 데이터를 그대로 보여주면서** 뒤에서 갱신한다. 갱신이 실패해도 목록을 지우지 않고 오류만 알린다.

| 상황 | 상태 | 표시 |
| --- | --- | --- |
| 갱신 중 | `Content(isRefreshing = true)` | 기존 목록 + 상단 인디케이터 |
| 갱신 성공 | `Content(새 데이터)` | 새 목록으로 교체 |
| 갱신 실패 | `Content(refreshError = e)` | 기존 목록 + 상단 배너 "새로고침하지 못했어요" |
| 배너에서 재시도 | `Content(isRefreshing = true)` | 다시 갱신 |

## 9-2. 오류를 State로 둘 것인가, Effect로 보낼 것인가

| 오류 | 표현 | 이유 |
| --- | --- | --- |
| 새로고침 실패 (이전 데이터를 보여주는 중) | `Content.refreshError` (**State**) | 화면이 오래된 데이터임을 계속 알려야 한다. 회전/복귀 후에도 유지 |
| 삭제, 저장 같은 액션 실패 | `Effect` (스낵바) | 한 번 알리면 되고 화면 상태는 그대로 |

## 9-3. Room이 원천이라면: 갱신 상태를 따로 합친다

DB의 데이터 Flow와 네트워크 갱신 상태를 `combine`으로 합치면 같은 `Content`로 표현할 수 있다.

```kotlin
private data class RefreshState(val isRefreshing: Boolean = false, val error: UiError? = null)

private val refresh = MutableStateFlow(RefreshState())

val state: StateFlow<UiState<List<Post>>> = combine(
    repository.observePosts(),
    refresh,
) { posts, r -> UiState.Content(posts, r.isRefreshing, r.error) as UiState<List<Post>> }
    .catch { emit(UiState.Error(it.toUiError())) }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), UiState.Loading)

fun refresh() {
    viewModelScope.launch {
        refresh.value = RefreshState(isRefreshing = true)
        refresh.value = try {
            repository.refreshFromNetwork()        // 성공하면 DB가 바뀌고 observePosts()가 새 값을 방출
            RefreshState()
        } catch (e: CancellationException) {
            throw e
        } catch (e: Exception) {
            RefreshState(error = e.toUiError())
        }
    }
}
```

오프라인이라 네트워크가 실패해도 DB의 데이터가 그대로 있으므로 사용자는 계속 목록을 볼 수 있다.

<br>

# 10. 재사용 가능한 UiStateHost

## 10-1. 목적

모든 화면이 같은 `when (state)`을 반복하지 않도록 상태별 표시를 한 곳으로 모은다. 앱 전체에서 로딩, 에러, 빈 화면의 모양과 동작이 일관된다.

## 10-2. UiStateHost

```kotlin
@Composable
fun <T> UiStateHost(
    state: UiState<T>,
    onRetry: () -> Unit,
    modifier: Modifier = Modifier,
    onRefresh: (() -> Unit)? = null,            // null이면 pull-to-refresh 없음
    isEmpty: (T) -> Boolean = { false },
    loading: @Composable () -> Unit = { LoadingView() },
    error: @Composable (UiError) -> Unit = { ErrorView(it, onRetry) },
    empty: @Composable () -> Unit = {},
    content: @Composable (T) -> Unit,
) {
    AnimatedContent(
        targetState = state,
        // 상태의 "종류"가 바뀔 때만 전환 애니메이션. 같은 종류에서 데이터만 바뀌면 애니메이션 없이 갱신
        contentKey = { s ->
            when (s) {
                UiState.Loading -> "loading"
                is UiState.Error -> "error"
                is UiState.Content -> if (isEmpty(s.data)) "empty" else "content"
            }
        },
        transitionSpec = { fadeIn(tween(200)) togetherWith fadeOut(tween(200)) },
        modifier = modifier,
        label = "uiState",
    ) { s ->
        when (s) {
            UiState.Loading -> loading()

            is UiState.Error -> error(s.error)

            is UiState.Content -> {
                val body: @Composable () -> Unit = {
                    Column(Modifier.fillMaxSize()) {
                        s.refreshError?.let { RefreshErrorBanner(it, onRetry) }

                        Box(Modifier.weight(1f)) {
                            if (isEmpty(s.data)) {
                                // 스크롤 가능해야 빈 화면에서도 pull-to-refresh가 동작한다
                                Box(Modifier.fillMaxSize().verticalScroll(rememberScrollState())) { empty() }
                            } else {
                                content(s.data)
                            }
                        }
                    }
                }

                if (onRefresh != null) {
                    PullToRefreshBox(
                        isRefreshing = s.isRefreshing,
                        onRefresh = onRefresh,
                        modifier = Modifier.fillMaxSize(),
                    ) { body() }
                } else {
                    Column {
                        if (s.isRefreshing) LinearProgressIndicator(Modifier.fillMaxWidth())
                        body()
                    }
                }
            }
        }
    }
}
```

- `contentKey`가 같은 상태끼리는 `AnimatedContent`가 전환 애니메이션 없이 내용만 갱신한다. 그렇지 않으면 데이터가 바뀔 때마다 화면이 깜빡인다. (이 동작은 Compose 버전에 따라 다를 수 있으니 사용 중인 버전에서 확인한다.)
- `PullToRefreshBox`는 Material3 1.3 이상에서 제공된다. 더 낮은 버전이라면 `pullRefresh`(Material 1) 같은 대안을 쓴다.

## 10-3. 기본 화면들

```kotlin
@Composable
fun LoadingView(modifier: Modifier = Modifier) {
    Box(
        modifier = modifier.fillMaxSize().testTag("loading"),
        contentAlignment = Alignment.Center,
    ) {
        DelayedVisibility { CircularProgressIndicator() }     // 13장: 아주 짧은 로딩에서 깜빡이지 않게
    }
}

@Composable
fun ErrorView(error: UiError, onRetry: () -> Unit, modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(32.dp)
            .testTag("error")
            .semantics { liveRegion = LiveRegionMode.Polite },     // 스크린 리더가 변경을 안내
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.spacedBy(16.dp, Alignment.CenterVertically),
    ) {
        Icon(Icons.Default.Warning, contentDescription = null, tint = MaterialTheme.colorScheme.error)
        Text(
            text = stringResource(error.messageRes()),
            textAlign = TextAlign.Center,
            style = MaterialTheme.typography.bodyLarge,
        )
        if (error.retryable) {
            Button(onClick = onRetry, modifier = Modifier.testTag("retry")) {
                Text(stringResource(R.string.action_retry))
            }
        }
    }
}

@Composable
fun RefreshErrorBanner(error: UiError, onRetry: () -> Unit, modifier: Modifier = Modifier) {
    Surface(
        color = MaterialTheme.colorScheme.errorContainer,
        modifier = modifier
            .fillMaxWidth()
            .testTag("refreshError")
            .semantics { liveRegion = LiveRegionMode.Polite },
    ) {
        Row(
            modifier = Modifier.padding(start = 16.dp, end = 8.dp),
            verticalAlignment = Alignment.CenterVertically,
        ) {
            Text(
                text = stringResource(R.string.refresh_failed_showing_old),
                modifier = Modifier.weight(1f),
                style = MaterialTheme.typography.bodyMedium,
            )
            if (error.retryable) {
                TextButton(onClick = onRetry) { Text(stringResource(R.string.action_retry)) }
            }
        }
    }
}
```

## 10-4. 화면에서 사용

```kotlin
UiStateHost(
    state = state.ui,
    onRetry = { viewModel.onIntent(PostListIntent.Retry) },
    onRefresh = { viewModel.onIntent(PostListIntent.Refresh) },
    isEmpty = { it.isEmpty() },
    empty = {
        PostEmptyView(
            query = state.query,
            onClearQuery = { viewModel.onIntent(PostListIntent.QueryChanged("")) },
        )
    },
) { posts ->
    LazyColumn(Modifier.fillMaxSize()) {
        items(posts, key = { it.id }) { post -> PostRow(post) }
    }
}
```

화면은 "데이터가 있을 때 어떻게 그릴지"와 "비었을 때 무슨 문구를 쓸지"만 알면 된다. 로딩과 에러의 모양, 재시도 버튼, 전환 애니메이션은 Host가 책임진다.

## 10-5. 접근성

- 에러와 배너에 `liveRegion`을 지정하면 상태가 바뀔 때 스크린 리더가 내용을 알려준다.
- 재시도 버튼은 기본 크기(48dp 이상의 터치 영역)를 유지한다.
- 로딩 인디케이터에는 "불러오는 중"을 `semantics`로 제공하는 것을 고려한다.

<br>

# 11. State와 Effect 구분하기

## 11-1. 기준

| 종류 | 예 | 표현 | 이유 |
| --- | --- | --- | --- |
| 화면의 **현재 상태** | 로딩 중, 목록을 못 불러옴, 오래된 데이터 표시 중 | `UiState` | 화면이 다시 그려져도(회전, 복귀) 같은 모습이어야 함 |
| **한 번 알리는** 이벤트 | 삭제 실패 스낵바, 화면 이동 | `Effect` | 다시 그려질 때 반복되면 안 됨 |
| 사용자 **액션 진행** | 저장 중, 삭제 중 | 별도 필드 (`deletingIds`) | 화면 전체 상태와 분리 |

## 11-2. 자주 하는 두 가지 반대 실수

| 실수 | 결과 |
| --- | --- |
| **목록 로드 실패**를 Effect(스낵바)로만 알림 | 스낵바가 사라진 뒤 화면은 빈 채로 남고 다시 시도할 방법이 없다 |
| **삭제 실패**를 `UiState.Error`로 바꿈 | 멀쩡한 목록이 에러 화면으로 대체된다 |

화면을 대체하거나 구성하는 것은 State, 사용자에게 한 번 알려주는 것은 Effect다.

<br>

# 12. MVI에서의 상태 관리

## 12-1. 무엇을 어디에 두는가

| 종류 | 위치 | 이유 |
| --- | --- | --- |
| 화면 상태 (`UiState`) | `UiState` | 유일한 화면 상태 |
| 검색어(`query`) | `UiState` (+ 필요하면 `SavedStateHandle`) | 빈 화면 문구를 결정하는 재료이고 입력창에 즉시 반영돼야 함 |
| 요청 job | ViewModel 내부 필드 | 이전 요청 취소용. 화면이 알 필요 없음 |
| 액션 실패 알림 | `Effect` | 1회성 |
| 재시도, 새로고침, 검색어 변경, 삭제 | `Intent` | 사용자 입력 |

## 12-2. 계약

```kotlin
data class PostListState(
    val query: String = "",
    val ui: UiState<List<Post>> = UiState.Loading,     // 초기 값은 Loading
)

sealed interface PostListIntent {
    data object Retry : PostListIntent
    data object Refresh : PostListIntent
    data class QueryChanged(val query: String) : PostListIntent
    data class Delete(val id: Long) : PostListIntent
}

sealed interface PostListEffect {
    data class ShowError(val error: UiError) : PostListEffect
}
```

## 12-3. ViewModel

```kotlin
@HiltViewModel
class PostListViewModel @Inject constructor(
    private val repository: PostRepository,
) : ViewModel() {

    private val _state = MutableStateFlow(PostListState())
    val state = _state.asStateFlow()

    private val _effect = Channel<PostListEffect>(Channel.BUFFERED)
    val effect = _effect.receiveAsFlow()

    private val queryFlow = MutableStateFlow("")
    private var loadJob: Job? = null

    init {
        load()

        // 검색어는 입력이 멈춘 뒤에 요청한다. 초기 값("")은 건너뛴다
        viewModelScope.launch {
            queryFlow
                .drop(1)
                .debounce(300)
                .distinctUntilChanged()
                .collect { load() }
        }
    }

    fun onIntent(intent: PostListIntent) {
        when (intent) {
            PostListIntent.Retry, PostListIntent.Refresh -> load()

            is PostListIntent.QueryChanged -> {
                _state.update { it.copy(query = intent.query) }   // 입력창은 즉시 반영
                queryFlow.value = intent.query                    // 요청은 debounce 후
            }

            is PostListIntent.Delete -> delete(intent.id)
        }
    }

    /**
     * 데이터가 있으면(Content) 유지한 채 갱신 표시만 켜고, 없으면 전체 로딩으로 간다.
     * 이전 요청이 진행 중이면 취소해서 느린 응답이 최신 결과를 덮어쓰지 못하게 한다.
     */
    private fun load() {
        loadJob?.cancel()
        loadJob = viewModelScope.launch {
            val previous = _state.value.ui as? UiState.Content

            _state.update {
                it.copy(
                    ui = previous?.copy(isRefreshing = true, refreshError = null) ?: UiState.Loading
                )
            }

            try {
                val posts = repository.load(_state.value.query)
                _state.update { it.copy(ui = UiState.Content(posts)) }
            } catch (e: CancellationException) {
                throw e                                           // 취소는 에러가 아니다
            } catch (e: Exception) {
                val error = e.toUiError()
                _state.update {
                    it.copy(
                        ui = previous?.copy(isRefreshing = false, refreshError = error)  // 데이터가 있으면 유지
                            ?: UiState.Error(error)                                      // 없으면 에러 화면
                    )
                }
            }
        }
    }

    private fun delete(id: Long) {
        viewModelScope.launch {
            try {
                repository.delete(id)
                _state.update { s ->
                    val ui = s.ui
                    if (ui is UiState.Content) s.copy(ui = ui.copy(data = ui.data.filterNot { it.id == id })) else s
                }
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                // 액션 실패는 화면 상태를 바꾸지 않고 Effect로만 알린다
                _effect.send(PostListEffect.ShowError(e.toUiError()))
            }
        }
    }
}
```

`Retry`와 `Refresh`가 같은 `load()`를 쓰는 이유는 현재 상태가 알아서 분기하기 때문이다. `Error`에서는 전체 로딩으로, `Content`(배너 재시도 포함)에서는 기존 데이터를 유지한 채 갱신한다.

## 12-4. 화면

```kotlin
@Composable
fun PostListScreen(viewModel: PostListViewModel = hiltViewModel()) {
    val context = LocalContext.current
    val state by viewModel.state.collectAsStateWithLifecycle()
    val snackbarHostState = remember { SnackbarHostState() }

    LaunchedEffect(Unit) {
        viewModel.effect.collect { effect ->
            when (effect) {
                is PostListEffect.ShowError ->
                    snackbarHostState.showSnackbar(context.getString(effect.error.messageRes()))
            }
        }
    }

    Scaffold(snackbarHost = { SnackbarHost(snackbarHostState) }) { padding ->
        Column(Modifier.padding(padding).fillMaxSize()) {
            OutlinedTextField(
                value = state.query,
                onValueChange = { viewModel.onIntent(PostListIntent.QueryChanged(it)) },
                singleLine = true,
                modifier = Modifier.fillMaxWidth().padding(16.dp),
            )

            UiStateHost(
                state = state.ui,
                onRetry = { viewModel.onIntent(PostListIntent.Retry) },
                onRefresh = { viewModel.onIntent(PostListIntent.Refresh) },
                isEmpty = { it.isEmpty() },
                empty = {
                    PostEmptyView(
                        query = state.query,
                        onClearQuery = { viewModel.onIntent(PostListIntent.QueryChanged("")) },
                    )
                },
                modifier = Modifier.weight(1f),
            ) { posts ->
                LazyColumn(Modifier.fillMaxSize()) {
                    items(posts, key = { it.id }) { post ->
                        PostRow(post, onDelete = { viewModel.onIntent(PostListIntent.Delete(post.id)) })
                    }
                }
            }
        }
    }
}
```

로드는 `LaunchedEffect(Unit)`이 아니라 ViewModel의 `init`에서 시작한다. UI에서 시작하면 화면 회전 같은 재구성마다 다시 요청된다. (13-4)

<br>

# 13. 깜빡임 없이 자연스럽게 전환하기

## 13-1. 아주 짧은 로딩에서 스피너가 번쩍이는 문제

응답이 100ms에 오는데 스피너가 바로 나타났다 사라지면 화면이 번쩍인다. 일정 시간 뒤에야 스피너를 보여준다. (인위적으로 로딩을 늘리지 않는다.)

```kotlin
@Composable
fun DelayedVisibility(
    delayMillis: Long = 200,
    content: @Composable () -> Unit,
) {
    var visible by remember { mutableStateOf(false) }
    LaunchedEffect(Unit) {
        delay(delayMillis)
        visible = true
    }
    if (visible) content()
}
```

## 13-2. 스켈레톤

스피너 대신 실제 레이아웃과 비슷한 자리 표시자를 보여주면 로딩에서 콘텐츠로 넘어갈 때 레이아웃이 덜 튄다. 스켈레톤의 높이와 개수를 실제 목록과 비슷하게 맞춘다.

```kotlin
@Composable
fun SkeletonList(count: Int = 6, modifier: Modifier = Modifier) {
    val alpha by rememberInfiniteTransition(label = "skeleton").animateFloat(
        initialValue = 0.4f,
        targetValue = 1f,
        animationSpec = infiniteRepeatable(tween(800), RepeatMode.Reverse),
        label = "skeletonAlpha",
    )

    Column(
        modifier = modifier.fillMaxSize().padding(16.dp).testTag("loading"),
        verticalArrangement = Arrangement.spacedBy(12.dp),
    ) {
        repeat(count) {
            Box(
                Modifier
                    .fillMaxWidth()
                    .height(72.dp)
                    .clip(RoundedCornerShape(12.dp))
                    .background(MaterialTheme.colorScheme.onSurface.copy(alpha = 0.12f * alpha))
            )
        }
    }
}
```

`UiStateHost(loading = { SkeletonList() }, ...)`처럼 `loading` 슬롯으로 바꾼다.

## 13-3. 상태 종류가 같으면 전환 애니메이션을 만들지 않는다

10-2의 `contentKey`가 이 역할을 한다. 새로고침으로 데이터가 바뀔 때마다 페이드가 일어나면 화면이 깜빡인다. **Loading ↔ Error ↔ Content ↔ Empty**처럼 종류가 바뀔 때만 전환한다.

## 13-4. 화면을 다시 그릴 때 재요청하지 않기

| 위치 | 결과 |
| --- | --- |
| `LaunchedEffect(Unit) { load() }` | 화면 회전, 백스택 복귀로 컴포지션이 다시 만들어질 때마다 재요청 |
| ViewModel `init { load() }` | ViewModel이 만들어질 때 한 번만 요청. 회전에서 살아남음 |
| `stateIn(WhileSubscribed(5_000))` | 짧은 끊김에서는 재구독하지 않음 (5-2) |

프로세스가 죽으면 ViewModel도 사라지므로 다시 `init`에서 로드한다. 검색어처럼 복원해야 하는 값만 `SavedStateHandle`에 둔다.

<br>

# 14. 테스트

## 14-1. 순수 함수: 예외 분류

```kotlin
class ToUiErrorTest {
    @Test fun IOException은_Network() =
        assertEquals(UiError.Network, IOException().toUiError())

    @Test fun UnknownHost는_Network() =
        assertEquals(UiError.Network, UnknownHostException().toUiError())

    @Test fun 타임아웃은_Network() =
        assertEquals(UiError.Network, SocketTimeoutException().toUiError())

    @Test fun HTTP_404는_NotFound() =
        assertEquals(UiError.NotFound, httpException(404).toUiError())

    @Test fun HTTP_503은_Server() =
        assertEquals(UiError.Server(503), httpException(503).toUiError())

    @Test fun 그_외_예외는_Unknown() =
        assertEquals(UiError.Unknown, IllegalStateException().toUiError())
}

private fun httpException(code: Int) = HttpException(
    Response.error<Any>(code, "".toResponseBody("application/json".toMediaType()))
)
```

## 14-2. ViewModel: Fake로 상태 전이 검증

```kotlin
class FakePostRepository : PostRepository {
    var loadCount = 0
    var loadHandler: suspend (String) -> List<Post> = { emptyList() }
    var deleteHandler: suspend (Long) -> Unit = {}

    override suspend fun load(query: String): List<Post> {
        loadCount++
        return loadHandler(query)
    }
    override suspend fun delete(id: Long) = deleteHandler(id)
}

private val posts = listOf(Post(1, "A"), Post(2, "B"))
```

`StandardTestDispatcher`를 Main으로 설정해야 "로딩 중" 상태를 중간에 관찰할 수 있다. (Unconfined면 응답이 즉시 처리되어 `Loading`을 볼 수 없다.)

```kotlin
@Test
fun 처음에는_Loading이고_성공하면_Content가_된다() = runTest {
    val gate = CompletableDeferred<List<Post>>()
    val repo = FakePostRepository().apply { loadHandler = { gate.await() } }
    val vm = PostListViewModel(repo)

    runCurrent()
    assertEquals(UiState.Loading, vm.state.value.ui)

    gate.complete(posts)
    runCurrent()
    assertEquals(UiState.Content(posts), vm.state.value.ui)
}

@Test
fun 실패하면_빈_목록이_아니라_Error가_된다() = runTest {
    val repo = FakePostRepository().apply { loadHandler = { throw IOException() } }
    val vm = PostListViewModel(repo)

    runCurrent()

    assertEquals(UiState.Error(UiError.Network), vm.state.value.ui)
}

@Test
fun Error에서_Retry하면_Loading을_거쳐_Content가_된다() = runTest {
    var fail = true
    val gate = CompletableDeferred<List<Post>>()
    val repo = FakePostRepository().apply {
        loadHandler = { if (fail) throw IOException() else gate.await() }
    }
    val vm = PostListViewModel(repo)
    runCurrent()
    assertTrue(vm.state.value.ui is UiState.Error)

    fail = false
    vm.onIntent(PostListIntent.Retry)
    runCurrent()
    assertEquals(UiState.Loading, vm.state.value.ui)

    gate.complete(posts)
    runCurrent()
    assertEquals(UiState.Content(posts), vm.state.value.ui)
}

@Test
fun 새로고침_중에도_기존_데이터를_유지한다() = runTest {
    val gate = CompletableDeferred<List<Post>>()
    var first = true
    val repo = FakePostRepository().apply {
        loadHandler = { if (first) { first = false; posts } else gate.await() }
    }
    val vm = PostListViewModel(repo)
    runCurrent()

    vm.onIntent(PostListIntent.Refresh)
    runCurrent()

    assertEquals(UiState.Content(posts, isRefreshing = true), vm.state.value.ui)   // 목록이 사라지지 않는다
}

@Test
fun 새로고침이_실패하면_기존_데이터와_refreshError를_유지한다() = runTest {
    var first = true
    val repo = FakePostRepository().apply {
        loadHandler = { if (first) { first = false; posts } else throw IOException() }
    }
    val vm = PostListViewModel(repo)
    runCurrent()

    vm.onIntent(PostListIntent.Refresh)
    runCurrent()

    assertEquals(
        UiState.Content(posts, isRefreshing = false, refreshError = UiError.Network),
        vm.state.value.ui,
    )
}

@Test
fun 삭제가_실패해도_목록은_그대로이고_Effect로만_알린다() = runTest {
    val repo = FakePostRepository().apply {
        loadHandler = { posts }
        deleteHandler = { throw IOException() }
    }
    val vm = PostListViewModel(repo)
    runCurrent()

    vm.onIntent(PostListIntent.Delete(1))
    runCurrent()

    assertEquals(UiState.Content(posts), vm.state.value.ui)
    assertEquals(PostListEffect.ShowError(UiError.Network), vm.effect.first())
}

@Test
fun 느린_이전_응답이_최신_결과를_덮어쓰지_못한다() = runTest {
    val slow = CompletableDeferred<List<Post>>()
    val fast = CompletableDeferred<List<Post>>()
    var call = 0
    val repo = FakePostRepository().apply {
        loadHandler = { if (++call == 1) slow.await() else fast.await() }
    }
    val vm = PostListViewModel(repo)
    runCurrent()                                    // 첫 요청(느림) 진행 중

    vm.onIntent(PostListIntent.Retry)               // 두 번째 요청 -> 첫 요청은 취소된다
    runCurrent()

    fast.complete(listOf(Post(2, "B")))
    slow.complete(listOf(Post(1, "A")))             // 취소된 요청의 응답은 무시되어야 한다
    runCurrent()

    assertEquals(UiState.Content(listOf(Post(2, "B"))), vm.state.value.ui)
}

@Test
fun 검색어는_입력이_멈춘_뒤에_한_번만_요청한다() = runTest {
    val repo = FakePostRepository().apply { loadHandler = { posts } }
    val vm = PostListViewModel(repo)
    runCurrent()
    assertEquals(1, repo.loadCount)                 // 초기 로드

    vm.onIntent(PostListIntent.QueryChanged("a"))
    vm.onIntent(PostListIntent.QueryChanged("ab"))
    advanceTimeBy(299)
    runCurrent()
    assertEquals(1, repo.loadCount)                 // 아직 debounce 중

    advanceTimeBy(2)
    runCurrent()
    assertEquals(2, repo.loadCount)                 // 마지막 입력 후 한 번만
}
```

`Dispatchers.setMain(StandardTestDispatcher())`를 테스트 규칙으로 설정한다.

## 14-3. UiStateHost: Compose UI 테스트

```kotlin
@get:Rule val composeRule = createComposeRule()

@Test
fun Loading이면_로딩이_보인다() {
    composeRule.setContent {
        UiStateHost<List<String>>(state = UiState.Loading, onRetry = {}) {}
    }
    composeRule.mainClock.advanceTimeBy(500)   // DelayedVisibility 대기
    composeRule.onNodeWithTag("loading").assertIsDisplayed()
}

@Test
fun Error이면_재시도_버튼이_보이고_누르면_콜백이_호출된다() {
    var retried = false
    composeRule.setContent {
        UiStateHost<List<String>>(
            state = UiState.Error(UiError.Network),
            onRetry = { retried = true },
        ) {}
    }

    composeRule.onNodeWithTag("retry").performClick()

    assertTrue(retried)
}

@Test
fun NotFound는_재시도_버튼이_없다() {
    composeRule.setContent {
        UiStateHost<List<String>>(state = UiState.Error(UiError.NotFound), onRetry = {}) {}
    }
    composeRule.onNodeWithTag("retry").assertDoesNotExist()
}

@Test
fun 데이터가_비어_있으면_빈_화면이_보인다() {
    composeRule.setContent {
        UiStateHost(
            state = UiState.Content(emptyList<String>()),
            onRetry = {},
            isEmpty = { it.isEmpty() },
            empty = { Text("비어 있음", Modifier.testTag("empty")) },
        ) {}
    }
    composeRule.onNodeWithTag("empty").assertIsDisplayed()
}

@Test
fun refreshError가_있으면_데이터와_배너가_함께_보인다() {
    composeRule.setContent {
        UiStateHost(
            state = UiState.Content(listOf("A"), refreshError = UiError.Network),
            onRetry = {},
        ) { items -> Text(items.first(), Modifier.testTag("content")) }
    }
    composeRule.onNodeWithTag("refreshError").assertIsDisplayed()
    composeRule.onNodeWithTag("content").assertIsDisplayed()
}
```

## 14-4. 모든 상태를 프리뷰로 확인

```kotlin
class PostUiStateProvider : PreviewParameterProvider<UiState<List<Post>>> {
    override val values: Sequence<UiState<List<Post>>> = sequenceOf(
        UiState.Loading,
        UiState.Error(UiError.Network),
        UiState.Content(emptyList()),
        UiState.Content(samplePosts),
        UiState.Content(samplePosts, isRefreshing = true),
        UiState.Content(samplePosts, refreshError = UiError.Network),
    )
}

@Preview(showBackground = true)
@Composable
private fun PostListPreview(@PreviewParameter(PostUiStateProvider::class) state: UiState<List<Post>>) {
    AppTheme {
        UiStateHost(state = state, onRetry = {}, isEmpty = { it.isEmpty() }) { posts ->
            LazyColumn { items(posts, key = { it.id }) { PostRow(it, onDelete = {}) } }
        }
    }
}
```

스크린샷 테스트(Paparazzi, Roborazzi 등)에 같은 상태 목록을 넣으면 에러, 빈 화면, 로딩의 모양이 바뀌는 회귀를 잡을 수 있다.

## 14-5. 수동 확인 체크리스트

- 앱을 켜면 빈 화면이 아니라 로딩(또는 스켈레톤)으로 시작한다.
- 비행기 모드에서 처음 열면 에러 화면이 뜨고, 연결을 켠 뒤 "다시 시도"를 누르면 로딩을 거쳐 목록이 나온다.
- 목록이 있는 상태에서 비행기 모드로 새로고침하면 **목록은 그대로**이고 배너만 뜬다.
- 새로고침 중에 목록이 사라지거나 깜빡이지 않는다.
- 검색어를 빠르게 입력해도 요청이 한 번만 나가고, 이전 결과가 최신 결과를 덮지 않는다.
- 검색 결과가 없을 때와 처음부터 데이터가 없을 때 문구가 다르다.
- 빈 화면에서도 아래로 당겨서 새로고침할 수 있다.
- 삭제가 실패하면 스낵바만 뜨고 목록은 그대로다.
- 화면을 회전해도 다시 요청하지 않는다.
- TalkBack에서 에러와 배너가 나타날 때 내용이 안내된다.

<br>

# 15. 흔한 실수

## 15-1. 에러를 빈 목록으로 삼킴

`catch { emptyList() }`는 "불러오지 못함"을 "데이터 없음"으로 바꾼다. 반드시 `Error`로 표현한다.

## 15-2. 불리언 플래그 조합

`isLoading`, `error`, `items`를 따로 두면 불가능한 조합이 생긴다. `UiState` 하나로 표현한다.

## 15-3. 새로고침에 전체 로딩 사용

목록이 사라지고 스피너만 남는다. 데이터가 있으면 `Content(isRefreshing = true)`로 유지한다.

## 15-4. 액션 실패를 `UiState.Error`로 바꿈

삭제나 저장이 실패했다고 목록 전체가 에러 화면으로 바뀐다. 액션 실패는 Effect(스낵바)로 알리고 화면 상태는 유지한다.

## 15-5. 목록 로드 실패를 스낵바로만 알림

스낵바가 사라지면 빈 화면만 남고 재시도할 방법이 없다. 화면을 구성하는 오류는 State로 표현하고 재시도 버튼을 둔다.

## 15-6. 원시 예외 메시지를 사용자에게 노출

`e.message`는 "Unable to resolve host" 같은 문구라 사용자가 이해할 수 없고 언어도 맞지 않는다. 분류된 `UiError`에 대응하는 문자열 리소스를 보여주고 원본 예외는 로그에만 남긴다.

## 15-7. 재시도했는데 화면이 바뀌지 않음

`Error`에서 재시도를 눌러도 `Loading`으로 전이하지 않으면 사용자는 버튼이 동작하지 않는다고 느낀다. 재시도는 즉시 로딩으로 전이한다.

## 15-8. `CancellationException`을 에러로 처리

`catch (e: Exception)`이 취소까지 잡으면 새 요청으로 대체된 이전 요청이 에러 화면을 덮는다. 먼저 `CancellationException`을 다시 던진다.

## 15-9. 이전 요청을 취소하지 않음

느린 이전 응답이 최신 결과를 덮어쓴다. 새 요청을 시작하기 전에 `loadJob.cancel()`을 호출한다.

## 15-10. 로드를 `LaunchedEffect(Unit)`에서 시작

회전, 백스택 복귀로 컴포지션이 다시 만들어질 때마다 재요청된다. ViewModel의 `init`에서 시작한다.

## 15-11. 빈 이유를 구분하지 않음

검색 결과가 없는데 "아직 게시글이 없어요"가 뜨면 사용자가 혼란스럽다. 빈 이유에 맞는 문구와 행동(검색어 지우기, 필터 초기화)을 제공한다.

## 15-12. 빈/에러 화면이 스크롤되지 않음

스크롤이 없으면 pull-to-refresh 제스처가 동작하지 않는다. 빈 화면은 `verticalScroll`을 가진 컨테이너로 감싼다.

## 15-13. 짧은 로딩에서 스피너가 번쩍임

100ms 안에 끝나는 요청에 스피너를 바로 그리면 번쩍인다. 일정 시간 뒤에 표시하거나 스켈레톤을 쓴다.

## 15-14. 401을 화면 에러로 처리

인증 만료는 앱 전체의 문제다. 인증 계층에서 전역으로 처리하고(로그인 화면 이동) 각 화면이 에러로 보여주지 않는다.

## 15-15. 상태 결정을 Composable에서 함

`if (isLoading && items.isEmpty())` 같은 판단이 화면마다 흩어진다. 상태는 ViewModel이 결정하고 UI는 그리기만 한다. 그래야 단위 테스트로 상태 전이를 검증할 수 있다.

## 15-16. `AnimatedContent`가 데이터가 바뀔 때마다 전환

상태 객체 전체를 대상으로 쓰면 데이터만 바뀌어도 페이드가 일어난다. `contentKey`로 상태의 "종류"만 전환 기준으로 쓴다.

## 15-17. Flow `catch`의 범위를 오해

`catch`는 업스트림 예외만 잡고 Flow를 종료시킨다. `collect` 안의 예외는 잡지 못하고, 종료 후에는 재시도 트리거로 다시 시작해야 한다.

## 15-18. 모든 오류를 같은 문구로 처리

"문제가 발생했어요"만 있으면 사용자가 무엇을 해야 하는지 모른다. 연결 오류, 서버 오류, 없음을 구분해서 안내와 재시도 가능 여부를 다르게 한다.

## 15-19. 캐시가 있는데 전체 에러 화면

오프라인에서도 이전 데이터를 보여줄 수 있는데 에러 화면으로 대체하면 사용자가 앱을 쓸 수 없다. 데이터가 있으면 `Content`를 유지하고 `refreshError`로 알린다.

<br>

# 16. 전체 예제 (복붙용)

## 16-1. 모델 / 계약

```kotlin
sealed interface UiState<out T> {
    data object Loading : UiState<Nothing>
    data class Error(val error: UiError) : UiState<Nothing>
    data class Content<out T>(
        val data: T,
        val isRefreshing: Boolean = false,
        val refreshError: UiError? = null,
    ) : UiState<T>
}

sealed interface UiError {
    data object Network : UiError
    data class Server(val code: Int) : UiError
    data object NotFound : UiError
    data object Unknown : UiError
}

data class Post(val id: Long, val title: String)

// PostListState, PostListIntent, PostListEffect -> 12-2
```

## 16-2. 코드 위치

| 코드 | 위치 |
| --- | --- |
| `UiState`, 확장 함수(`dataOrNull`, `map`) | 4장 |
| `messageRes()`, `retryable`, `toUiError()` | 7장 |
| `EmptyView`, `PostEmptyView` | 8-3 |
| `UiStateHost`, `LoadingView`, `ErrorView`, `RefreshErrorBanner` | 10장 |
| `DelayedVisibility`, `SkeletonList` | 13장 |
| `PostListViewModel` | 12-3 |
| `PostListScreen` | 12-4 |
| Flow(Room) 기반 변형 | 5-2, 9-3 |
| `FakePostRepository` 및 테스트 | 14장 |

위 코드를 그대로 사용한다.

## 16-3. Repository

```kotlin
interface PostRepository {
    suspend fun load(query: String): List<Post>
    suspend fun delete(id: Long)
}

class NetworkPostRepository @Inject constructor(
    private val api: PostApi,
) : PostRepository {

    override suspend fun load(query: String): List<Post> =
        api.getPosts(query).map { Post(id = it.id, title = it.title) }   // 예외는 삼키지 말고 그대로 던진다

    override suspend fun delete(id: Long) = api.deletePost(id)
}

interface PostApi {
    @GET("posts")
    suspend fun getPosts(@Query("q") query: String): List<PostDto>

    @DELETE("posts/{id}")
    suspend fun deletePost(@Path("id") id: Long)
}

@Serializable
data class PostDto(val id: Long, val title: String)
```

Repository는 예외를 **삼키지 않고 던진다.** 어떤 상태로 바꿀지는 ViewModel이 결정한다.

## 16-4. Hilt 모듈

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class PostBindsModule {
    @Binds
    abstract fun bindPostRepository(impl: NetworkPostRepository): PostRepository
}
```

## 16-5. 문자열 리소스

```xml
<!-- res/values/strings.xml -->
<string name="error_network">인터넷 연결을 확인해주세요</string>
<string name="error_server">서버에 문제가 생겼어요. 잠시 후 다시 시도해주세요</string>
<string name="error_not_found">요청한 내용을 찾을 수 없어요</string>
<string name="error_unknown">알 수 없는 오류가 발생했어요</string>
<string name="action_retry">다시 시도</string>
<string name="refresh_failed_showing_old">새로고침하지 못했어요. 이전 내용을 보여드려요</string>
<string name="posts_empty">아직 게시글이 없어요</string>
<string name="posts_search_empty">‘%1$s’에 대한 결과가 없어요</string>
<string name="action_clear_query">검색어 지우기</string>
```

## 16-6. 의존성

```kotlin
// build.gradle.kts (app)
implementation("androidx.compose.material3:material3:<최신 버전>")           // PullToRefreshBox는 1.3 이상
implementation("androidx.hilt:hilt-navigation-compose:<최신 버전>")
implementation("androidx.lifecycle:lifecycle-runtime-compose:<최신 버전>")

implementation("com.squareup.retrofit2:retrofit:<최신 버전>")

testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:<최신 버전>")
testImplementation("com.squareup.retrofit2:retrofit:<최신 버전>")             // HttpException 생성용
androidTestImplementation("androidx.compose.ui:ui-test-junit4:<최신 버전>")
```

<br>

# 정리

1. 화면 상태가 꼬이는 이유는 `isLoading`, `error`, `items` 같은 값을 따로 들고 있어서 불가능한 조합이 생기기 때문이다. 화면 상태는 `UiState`(`Loading` / `Content` / `Error`) **하나의 sealed 타입**으로 표현하고, 초기 값은 `Loading`으로 두어 첫 프레임이 빈 화면으로 시작하지 않게 한다.
2. **`Content`에서는 `Loading`이나 `Error`로 되돌아가지 않는다.** 데이터가 있으면 새로고침 중에는 `isRefreshing`, 갱신 실패는 `refreshError`로 얹어서 기존 목록을 계속 보여준다. 화면 전체 로딩과 에러는 보여줄 데이터가 없을 때만 쓴다.
3. 로딩은 최초 로딩, 새로고침, 추가 로딩(페이징), 사용자 액션 진행 네 가지로 나눈다. 액션 진행은 화면 상태가 아니라 별도 필드(`deletingIds`)로 두어서 멀쩡한 목록이 스피너로 바뀌지 않게 한다.
4. 오류는 연결, 서버, 없음, 알 수 없음으로 분류(`toUiError()`)하고, 사용자에게는 `@StringRes` 문구와 재시도 가능 여부를 보여준다. 401은 인증 계층이 전역으로 처리하고, 원본 예외는 로그에만 남긴다.
5. **에러를 빈 목록으로 삼키지 않는다.** 빈 화면은 `Content`의 데이터가 비었는지로 파생하고, 처음부터 없음 / 검색 결과 없음 / 필터 결과 없음에 맞는 문구와 행동을 화면이 선택한다.
6. 상태별 표시는 재사용 가능한 `UiStateHost` 한 곳에 모은다. `contentKey`로 상태 **종류**가 바뀔 때만 전환 애니메이션을 만들고, 빈 화면도 스크롤 가능하게 해서 pull-to-refresh가 동작하게 하며, 에러와 배너에는 `liveRegion`을 지정한다.
7. **화면을 구성하는 것은 State, 한 번 알리는 것은 Effect**다. 목록 로드 실패를 스낵바로만 알리면 빈 화면이 남고, 삭제 실패를 `UiState.Error`로 바꾸면 멀쩡한 목록이 사라진다.
8. ViewModel은 `load()` 하나로 현재 상태에 따라 전환한다. 데이터가 있으면 갱신 표시만 켜고 없으면 전체 로딩으로 가며, 이전 요청을 취소해서 느린 응답이 최신 결과를 덮지 못하게 하고 `CancellationException`은 다시 던진다. 로드는 `LaunchedEffect`가 아니라 `init`에서 시작한다.
9. 깜빡임은 지연 표시(`DelayedVisibility`)와 스켈레톤으로 줄이고 인위적으로 로딩을 늘리지 않는다. 데이터 소스가 Room 같은 Flow라면 `combine`으로 DB 데이터와 갱신 상태를 합쳐 같은 `Content`로 표현하고, `catch`가 Flow를 종료시키므로 재시도 트리거(`flatMapLatest`)를 둔다.
10. 흔한 실수는 에러를 빈 목록으로 삼킴, 플래그 조합, 새로고침에 전체 로딩, 액션 실패를 `UiState.Error`로 변환, 로드 실패를 스낵바로만 알림, 원시 예외 메시지 노출, 취소 예외 처리, 이전 요청 미취소, 회전마다 재요청, 빈 이유 미구분, 스크롤 없는 빈 화면, 401의 화면 처리, 상태 결정을 Composable에서 함이다.
