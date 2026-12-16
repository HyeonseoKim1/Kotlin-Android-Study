# 네비게이션 설계: Type-safe 라우트, 결과 반환, 백스택 · 탭 상태 보존

## 목차

1. 개요: 왜 네비게이션 설계가 어려운가
2. 전체 구조와 선택지
3. 가장 기본적인 구현
4. 상태 설계: 진실의 원천은 백스택 하나
5. Type-safe 라우트 정의
6. NavHost 구성과 화면 간 의존 분리
7. 인자 받기: Composable과 ViewModel
8. 결과 반환
9. 백스택 제어
10. 바텀 탭과 탭별 백스택 상태 보존
11. 최상위 전환: 인증, 온보딩, 딥링크
12. Navigation 3에서는
13. MVI에서의 상태 관리
14. 테스트
15. 흔한 실수
16. 전체 예제 (복붙용)

<br>

# 1. 개요: 왜 네비게이션 설계가 어려운가

화면 이동은 `navigate()` 한 줄이지만, 앱이 커지면 이 한 줄이 여러 문제의 출발점이 된다.

1. **화면이 서로를 직접 안다.** 문자열 라우트와 `NavController`가 화면 코드 곳곳에 퍼져서, 라우트를 바꾸면 어디서 깨지는지 알 수 없다.
2. **인자가 타입 없이 오간다.** 문자열로 만든 경로에 값을 끼워 넣고, 받는 쪽에서 `getString("id")!!`로 꺼낸다. 오타와 인코딩 문제는 런타임에야 드러난다.
3. **돌아올 때 결과를 받기 어렵다.** 카테고리 선택 화면에서 고른 값을 이전 화면에 돌려줄 표준적인 길이 없어서 전역 이벤트나 싱글톤으로 우회한다.
4. **탭을 옮기면 화면 상태가 사라진다.** 목록의 스크롤 위치, 탭 안에서 들어가 있던 하위 화면이 매번 초기화된다.
5. **뒤로 가기가 예측되지 않는다.** 로그인 후 로그인 화면으로 돌아가거나, 같은 화면이 두 번 쌓이거나, 탭에서 뒤로 가기를 누르면 엉뚱한 곳으로 간다.

해결 원칙은 네 가지다.

- **라우트는 타입이다.** `@Serializable` 클래스/객체로 정의해서 인자가 컴파일 타임에 검증되고, 오타가 사라진다.
- **인자는 식별자만 넘긴다.** 데이터는 목적지가 저장소에서 읽는다. 진실의 원천이 둘로 갈라지지 않는다.
- **화면은 `NavController`를 모른다.** 화면은 "상세로 가고 싶다"는 콜백만 알고, 실제 이동은 `NavHost` 한 곳이 책임진다.
- **백스택은 하나이고, 탭별 상태는 저장했다가 복원한다.** 결과는 한 번만 소비한다.

데이터 흐름은 다음과 같다.

```text
화면(UI)  --콜백-->  NavHost(이동 결정)  --navigate(타입 라우트)-->  백스택
  ^                                                                    |
  |                      결과(한 번만) <--- savedStateHandle ----------+
  +--- ViewModel(Intent/Effect)가 "이동하고 싶다"는 의도를 콜백으로 전달
```

이 문서는 **Navigation Compose 2.8+의 type-safe API**로 구현하고, 12장에서 **Navigation 3**에서는 각 개념이 어떻게 대응되는지 정리한다.

<br>

# 2. 전체 구조와 선택지

## 2-1. 구성 요소

| 구성 요소 | 역할 |
| --- | --- |
| 라우트 (`@Serializable`) | 목적지와 그 인자를 나타내는 타입 |
| `NavHost` | 라우트를 화면에 연결하고 이동을 처리하는 유일한 곳 |
| 화면 (Screen) | UI와 콜백. `NavController`를 받지 않는다 |
| ViewModel | 화면 상태와 Effect. 인자는 `SavedStateHandle`에서 읽는다 |
| `ResultKey` / `ResultEffect` | 돌아올 때 한 번만 전달되는 결과 |
| `TopLevelTab` | 바텀 탭의 정의 (그래프, 시작 라우트, 라벨) |
| `AppRoot` | 인증/온보딩 같은 최상위 전환을 상태로 결정 |

## 2-2. 어떤 라이브러리를 쓸 것인가

| 선택 | 상황 | 비고 |
| --- | --- | --- |
| **Navigation Compose 2.8+ (type-safe)** | 이미 Navigation Compose를 쓰는 프로젝트 | 이 문서의 기본. 문자열 라우트에서 옮기기 쉽다 |
| **Navigation 3** | 새 프로젝트, 백스택을 직접 소유하고 싶을 때, 적응형(목록-상세) 레이아웃 | 2025년 11월에 1.0이 안정화되었다. 백스택을 앱이 소유하는 구조 (12장) |

두 라이브러리를 한 앱에서 섞지 않는다. 이 문서의 **원칙**(타입 라우트, ID만 전달, 콜백으로 분리, 결과는 한 번만, 탭별 백스택 보존)은 어느 쪽을 쓰든 같다.

## 2-3. 예시 앱 구조

```text
[바텀 탭]   메모(NoteList)      즐겨찾기(FavoriteList)      설정(SettingsHome -> LanguageSettings)
               |                        |
               +---- 탭 위에 전체 화면으로 쌓임 ----+
                     NoteDetail -> NoteEdit -> CategoryPicker (결과 반환)
                                \-> ConfirmDelete (다이얼로그, 결과 반환)
```

<br>

# 3. 가장 기본적인 구현

문자열 라우트와 `NavController`를 화면에 넘기는 형태다.

```kotlin
NavHost(navController, startDestination = "notes") {
    composable("notes") { NoteListScreen(navController) }
    composable("note/{id}") { entry ->
        val id = entry.arguments?.getString("id")!!
        NoteDetailScreen(id, navController)
    }
    composable("note_edit?title={title}&content={content}") { /* ... */ }
}

// 화면 안에서
navController.navigate("note/$id")
navController.navigate("note_edit?title=${Uri.encode(note.title)}&content=${Uri.encode(note.content)}")
```

동작은 하지만 곧 문제가 보인다.

- 라우트 문자열을 한 글자만 틀려도 **런타임에 크래시**한다. 컴파일러가 알려주지 못한다.
- 인자 타입이 보장되지 않는다. `getString("id")!!`에서 `null`이 나면 크래시하고, 숫자는 매번 직접 변환한다.
- 제목과 본문을 경로에 밀어 넣으면 **`/`, `?`, `%`** 같은 문자에서 깨지고, 길이 한도(Bundle 크기)에도 걸린다.
- 객체를 통째로 넘기면 편집 화면이 가진 데이터와 저장소의 데이터가 **둘이 된다.** 어느 쪽이 최신인지 알 수 없다.
- 화면이 `NavController`를 받으므로 프리뷰와 테스트가 어렵고, 모듈 경계도 지켜지지 않는다.
- 결과를 돌려주는 방법이 정해져 있지 않아 팀마다 다른 방식이 생긴다.
- 탭을 옮기면 이전 탭의 상태가 사라진다.

이후 챕터는 이 구조를 하나씩 바꿔 나간다.

<br>

# 4. 상태 설계: 진실의 원천은 백스택 하나

## 4-1. 네비게이션 상태를 여러 곳에 두면 안 되는 이유

```kotlin
// 안티패턴
data class MainState(
    val selectedTab: Int,           // NavController의 현재 목적지와 따로 존재
    val isDetailOpen: Boolean,      // 백스택과 따로 존재
    val currentNoteId: String?,     // 인자와 따로 존재
)
```

- 뒤로 가기, 딥링크, 시스템 동작으로 백스택은 바뀌는데 이 값들은 그대로라서 **어긋난다.**
- "지금 어느 화면인가"를 알려면 두 군데를 확인해야 한다.

## 4-2. 규칙

| 규칙 | 이유 |
| --- | --- |
| "지금 어느 화면인가"는 **백스택에서 파생**한다 | `currentBackStackEntryAsState()`에서 읽고, 선택된 탭도 거기서 계산한다 |
| 라우트에는 **식별자와 가벼운 초기값만** 둔다 | 데이터는 저장소(Room 등)에서 읽는다. 데이터의 원천을 하나로 유지 |
| 화면의 입력 중인 값은 **ViewModel**에 둔다 | 결과를 받아 돌아와도, 탭을 옮겨도 유지된다 |
| 이동은 **`NavHost` 한 곳**에서 일어난다 | 라우트와 이동 로직이 한 파일에 모인다 |

## 4-3. 누가 무엇을 소유하는가

| 소유자 | 책임 |
| --- | --- |
| 라우트 | 목적지의 이름과 인자 정의 |
| `NavHost` (그래프) | 라우트 → 화면 연결, 이동과 결과 전달, 백스택 규칙 |
| 화면 | UI, 사용자의 의도를 콜백으로 전달 |
| ViewModel | 상태, 비즈니스 로직, "이동하고 싶다"는 의도(Effect) |
| `NavController` | 백스택 상태 (`NavHost` 밖으로 새어 나가지 않게) |

<br>

# 5. Type-safe 라우트 정의

## 5-1. 설정

```kotlin
// build.gradle.kts (app)
plugins {
    kotlin("plugin.serialization")
}

dependencies {
    implementation("androidx.navigation:navigation-compose:<2.8 이상>")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:<최신 버전>")
}
```

## 5-2. 라우트는 `@Serializable` 클래스와 객체

```kotlin
// ---- 탭 그래프 ----
@Serializable data object NotesGraph
@Serializable data object NoteList

@Serializable data object FavoritesGraph
@Serializable data object FavoriteList

@Serializable data object SettingsGraph
@Serializable data object SettingsHome
@Serializable data object LanguageSettings

// ---- 탭 위에 전체 화면으로 쌓이는 화면 ----
@Serializable data class NoteDetail(val noteId: String)
@Serializable data class NoteEdit(val noteId: String? = null)          // null = 새 메모
@Serializable data class CategoryPicker(val selectedId: String? = null)
@Serializable data class ConfirmDelete(val noteId: String)             // 다이얼로그
```

| 종류 | 사용 |
| --- | --- |
| 인자가 없는 화면 | `data object` |
| 인자가 있는 화면 | `data class` (프로퍼티 이름이 곧 인자 이름) |
| 선택 인자 | 기본값(`= null` 등)을 준다 |
| 중첩 그래프 | `data object`를 그래프의 ID로 쓴다 |

## 5-3. 이동은 라우트 인스턴스로

```kotlin
navController.navigate(NoteDetail(noteId = "n1"))     // 타입 검사
navController.navigate(NoteEdit())                    // 새 메모 (기본값 null)
navController.navigate(NoteEdit(noteId = "n1"))       // 수정
```

문자열을 조립하지 않으므로 **오타, 인코딩, 타입 변환 문제가 모두 사라진다.** 인자 이름을 바꾸면 컴파일러가 사용처를 모두 알려준다.

## 5-4. 지원되는 인자 타입

| 타입 | 비고 |
| --- | --- |
| `String`, `Int`, `Long`, `Float`, `Boolean`, `Double` | 기본 지원 |
| 위 타입의 nullable | `String?` 등 + 기본값 |
| `enum` | `@Serializable` enum |
| 기본 타입의 `List` / `Array` | 지원되지만 작은 값에만 쓴다 |
| 직접 만든 클래스 | `typeMap`으로 `NavType`을 등록해야 한다. **권장하지 않는다** |

지원 타입은 라이브러리 버전에 따라 달라질 수 있으니 사용하는 버전의 문서를 확인한다.

## 5-5. 인자는 식별자만 넘긴다

```kotlin
// 안티패턴: 데이터를 통째로 넘김
@Serializable data class NoteEdit(val title: String, val content: String)

// 권장: 식별자만 넘기고, 목적지가 저장소에서 읽는다
@Serializable data class NoteEdit(val noteId: String? = null)
```

| 식별자만 넘길 때 | 데이터를 넘길 때 |
| --- | --- |
| 목적지가 **항상 최신 데이터**를 읽는다 | 넘기는 순간의 사본이 남고, 저장소와 어긋난다 |
| Bundle 크기 한도(약 1MB)와 무관 | 큰 값은 `TransactionTooLargeException`의 원인 |
| 딥링크, 프로세스 종료 후 복원이 단순 | 복원 시 사본이 낡은 값이 된다 |

## 5-6. 라우트 설계 규칙

- **프로퍼티 이름은 인자 이름**이고 딥링크 URL에도 쓰인다. 공개한 딥링크가 있다면 함부로 바꾸지 않는다.
- 새 인자를 추가할 때는 **기본값을 줘서** 기존 호출과 딥링크가 깨지지 않게 한다.
- 라우트 파일은 한 곳(`Routes.kt`)에 모아서 앱의 화면 지도로 쓴다.

<br>

# 6. NavHost 구성과 화면 간 의존 분리

## 6-1. 화면은 `NavController`를 받지 않는다

```kotlin
// 안티패턴
@Composable
fun NoteListScreen(navController: NavController) { /* navController.navigate(...) */ }

// 권장: 의도를 콜백으로 표현
@Composable
fun NoteListScreen(
    onOpenNote: (noteId: String) -> Unit,
    onCreateNote: () -> Unit,
    viewModel: NoteListViewModel = hiltViewModel(),
) { /* ... */ }
```

화면은 "이 메모를 열고 싶다"만 말하고, 어디로 어떻게 가는지는 모른다. 이렇게 하면 프리뷰와 테스트에서 콜백만 넘기면 되고, 라우트가 바뀌어도 화면 코드는 그대로다.

## 6-2. 이동 보조 함수

더블 탭으로 같은 화면이 두 번 쌓이는 문제를 막기 위해, 이동은 **현재 화면이 RESUMED일 때만** 처리한다.

```kotlin
private fun NavBackStackEntry.isResumed(): Boolean =
    lifecycle.currentState == Lifecycle.State.RESUMED

fun <T : Any> NavController.navigateIfResumed(
    from: NavBackStackEntry,
    route: T,
    builder: NavOptionsBuilder.() -> Unit = {},
) {
    if (from.isResumed()) navigate(route, builder)
}

fun NavController.popBackStackIfResumed(from: NavBackStackEntry) {
    if (from.isResumed()) popBackStack()
}
```

사용자가 목록의 항목을 빠르게 두 번 누르면 첫 번째 `navigate`가 처리되는 동안 현재 항목은 RESUMED가 아니게 되어 두 번째 호출이 버려진다.

## 6-3. NavHost

```kotlin
@Composable
fun AppNavHost(navController: NavHostController, modifier: Modifier = Modifier) {
    NavHost(
        navController = navController,
        startDestination = NotesGraph,
        modifier = modifier,
    ) {
        // ---- 탭 그래프: 각 탭의 루트 ----
        navigation<NotesGraph>(startDestination = NoteList) {
            composable<NoteList> { entry ->
                NoteListScreen(
                    onOpenNote = { id -> navController.navigateIfResumed(entry, NoteDetail(id)) },
                    onCreateNote = { navController.navigateIfResumed(entry, NoteEdit()) },
                )
            }
        }

        navigation<FavoritesGraph>(startDestination = FavoriteList) {
            composable<FavoriteList> { entry ->
                FavoriteListScreen(
                    onOpenNote = { id -> navController.navigateIfResumed(entry, NoteDetail(id)) },
                )
            }
        }

        navigation<SettingsGraph>(startDestination = SettingsHome) {
            composable<SettingsHome> { entry ->
                SettingsHomeScreen(
                    onOpenLanguage = { navController.navigateIfResumed(entry, LanguageSettings) },
                )
            }
            composable<LanguageSettings> { entry ->
                LanguageSettingsScreen(onBack = { navController.popBackStackIfResumed(entry) })
            }
        }

        // ---- 탭 위에 전체 화면으로 쌓이는 화면 (여러 탭에서 공유) ----
        noteFlowDestinations(navController)
    }
}
```

## 6-3-1. 메모 흐름(상세, 편집, 선택, 삭제 확인)

```kotlin
private fun NavGraphBuilder.noteFlowDestinations(navController: NavController) {

    composable<NoteDetail> { entry ->
        val viewModel: NoteDetailViewModel = hiltViewModel()

        // 삭제 확인 다이얼로그가 돌려주는 결과
        entry.ResultEffect(NoteResults.DeleteConfirmed) {
            viewModel.onIntent(NoteDetailIntent.ConfirmDelete)
        }

        NoteDetailScreen(
            viewModel = viewModel,
            onEdit = { id -> navController.navigateIfResumed(entry, NoteEdit(id)) },
            onRequestDelete = { id -> navController.navigateIfResumed(entry, ConfirmDelete(id)) },
            onClose = { navController.popBackStackIfResumed(entry) },
        )
    }

    composable<NoteEdit> { entry ->
        val viewModel: NoteEditViewModel = hiltViewModel()

        // 카테고리 선택 화면이 돌려주는 결과
        entry.ResultEffect(NoteResults.Category) { categoryId ->
            viewModel.onIntent(NoteEditIntent.CategorySelected(categoryId))
        }

        NoteEditScreen(
            viewModel = viewModel,
            onPickCategory = { selectedId -> navController.navigateIfResumed(entry, CategoryPicker(selectedId)) },
            onClose = { navController.popBackStackIfResumed(entry) },
        )
    }

    composable<CategoryPicker> { entry ->
        val route = entry.toRoute<CategoryPicker>()
        CategoryPickerScreen(
            selectedId = route.selectedId,
            onPicked = { id -> navController.popWithResult(entry, NoteResults.Category, id) },
            onBack = { navController.popBackStackIfResumed(entry) },
        )
    }

    dialog<ConfirmDelete> { entry ->
        ConfirmDeleteDialog(
            onConfirm = { navController.popWithResult(entry, NoteResults.DeleteConfirmed, true) },
            onDismiss = { navController.popBackStackIfResumed(entry) },    // 취소: 결과를 남기지 않는다
        )
    }
}
```

## 6-4. 모듈이 나뉜 프로젝트에서는

기능 모듈이 다른 기능으로 이동해야 할 때 `NavController`를 넘기지 않고 **콜백을 인자로 받는 그래프 확장 함수**를 둔다.

```kotlin
// :feature:notes
fun NavGraphBuilder.notesGraph(
    onOpenSettings: () -> Unit,          // 다른 기능 모듈로 가는 이동은 바깥에서 결정한다
    onNavigateToNote: (String) -> Unit,
) { /* ... */ }
```

라우트 타입은 `:core:navigation` 같은 공용 모듈에 두거나, 기능 모듈이 `api` 모듈로 공개하는 방식을 쓴다. (멀티모듈 구조는 별도 문서에서 다룬다.)

<br>

# 7. 인자 받기: Composable과 ViewModel

## 7-1. ViewModel에서 받기

```kotlin
@HiltViewModel
class NoteDetailViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    private val repository: NoteRepository,
) : ViewModel() {

    private val route = savedStateHandle.toRoute<NoteDetail>()      // 타입이 보장된 인자

    val note: StateFlow<Note?> = repository.observeNote(route.noteId)
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), null)
}
```

`SavedStateHandle.toRoute<T>()`로 라우트 객체를 그대로 복원한다. 키를 문자열로 꺼낼 필요가 없다.

## 7-2. Composable에서 받기

```kotlin
composable<CategoryPicker> { entry ->
    val route = entry.toRoute<CategoryPicker>()
    CategoryPickerScreen(selectedId = route.selectedId, /* ... */)
}
```

## 7-3. 인자는 "초기값"이다

인자로 받은 값은 화면이 처음 열릴 때의 값일 뿐이다. 편집 중에 바뀌는 값은 ViewModel의 상태가 되고, 인자를 다시 읽어 덮어쓰지 않는다.

```kotlin
@HiltViewModel
class NoteEditViewModel @Inject constructor(savedStateHandle: SavedStateHandle, ...) : ViewModel() {

    private val route = savedStateHandle.toRoute<NoteEdit>()
    private val isNewNote = route.noteId == null                  // 인자는 한 번 읽어서 의미를 정한다

    private val _state = MutableStateFlow(NoteEditState())        // 이후의 변화는 상태가 관리한다
}
```

## 7-4. 인자와 프로세스 종료

백스택과 라우트의 인자는 프로세스가 종료되어도 복원된다. 따라서 인자는 **직렬화 가능한 작은 값**이어야 하고, 복원된 화면이 인자만으로 다시 그려질 수 있어야 한다. (그래서 식별자를 넘긴다.)

<br>

# 8. 결과 반환

## 8-1. 방법 비교

| 방법 | 설명 | 적합한 경우 |
| --- | --- | --- |
| **`savedStateHandle` 결과** (이 문서) | 이전 `NavBackStackEntry`의 `savedStateHandle`에 값을 쓰고 이전 화면이 읽는다 | 선택 결과, 확인/취소처럼 **작은 값**. 프로세스 종료에도 유지 |
| 그래프 범위 공유 ViewModel | 같은 중첩 그래프의 화면들이 ViewModel을 공유 | 여러 화면에 걸친 **작업 중인 데이터**(위저드) |
| 저장소에 저장 | 선택 화면이 저장소에 쓰고 이전 화면은 관찰 | 값이 영속되어야 할 때 |
| 전역 `SharedFlow` / 싱글톤 이벤트 | 어디서나 이벤트 발행 | **쓰지 않는다.** 구독 시점에 따라 이벤트를 놓치고, 프로세스 종료에서 사라지고, 누가 소비하는지 알 수 없다 |

## 8-2. 타입이 있는 결과 키

문자열 키를 직접 쓰면 오타와 키 충돌이 생긴다. 키를 타입으로 감싼다.

```kotlin
class ResultKey<T : Any>(val name: String)

object NoteResults {
    val Category = ResultKey<String>("note_edit.category")
    val DeleteConfirmed = ResultKey<Boolean>("note_detail.delete_confirmed")
}
```

## 8-3. 결과를 보내고 돌아가기

```kotlin
fun <T : Any> NavController.popWithResult(
    from: NavBackStackEntry,
    key: ResultKey<T>,
    value: T,
) {
    if (!from.isResumed()) return
    previousBackStackEntry?.savedStateHandle?.set(key.name, value)    // 이전 화면의 entry에 결과를 쓴다
    popBackStack()
}
```

## 8-4. 결과를 한 번만 받기

```kotlin
@Composable
fun <T : Any> NavBackStackEntry.ResultEffect(
    key: ResultKey<T>,
    onResult: (T) -> Unit,
) {
    val currentOnResult by rememberUpdatedState(onResult)

    LaunchedEffect(this, key) {
        savedStateHandle.getStateFlow<T?>(key.name, null)
            .filterNotNull()
            .collect { value ->
                currentOnResult(value)
                savedStateHandle.remove<T>(key.name)            // 소비했으면 지운다
            }
    }
}
```

결과를 **지우지 않으면** 이 화면이 다시 composition될 때마다(화면 회전, 다른 화면에 다녀온 뒤) 같은 결과가 또 전달된다.

## 8-5. 사용 흐름

```text
NoteEdit  --navigate(CategoryPicker(selectedId))-->  CategoryPicker
NoteEdit  <--popWithResult(Category, id)------------  CategoryPicker
   |
   +-- ResultEffect(Category) { id -> viewModel.onIntent(CategorySelected(id)) }
```

결과는 **Intent로 변환해서 ViewModel에 전달**한다. 입력 중이던 제목과 본문은 ViewModel에 있으므로 결과를 받고 돌아와도 유지된다.

> ViewModel의 `SavedStateHandle`과 `NavBackStackEntry.savedStateHandle`이 같은 객체라고 가정하지 않는다. 결과는 `entry` 쪽에서 받아 Intent로 ViewModel에 넘긴다.

## 8-6. 결과의 규칙

| 규칙 | 이유 |
| --- | --- |
| **취소는 아무것도 쓰지 않는다** | "선택 안 함(null)"과 "취소"를 구분하기 위해. 취소하면 이전 화면은 아무 일도 일어나지 않는다 |
| 키 이름에 **화면 이름을 접두어**로 붙인다 | 다른 화면의 결과와 충돌하지 않는다 |
| 값은 **Bundle에 담을 수 있는 타입** (문자열, 숫자, Boolean, enum) | 프로세스 종료에서 복원되어야 한다. 커스텀 객체는 식별자로 바꿔서 보낸다 |
| 다이얼로그도 **같은 방식**이다 | 다이얼로그 목적지의 이전 entry는 그 아래 화면이다 |
| 받는 쪽이 결과를 **Intent로 변환** | 결과를 받는 시점의 처리 로직이 ViewModel(MVI)에 모인다 |

## 8-7. 같은 그래프에서 작업 중인 데이터를 공유해야 한다면

여러 화면에 걸쳐 **편집 중인 데이터**(회원가입 단계별 입력, 위저드)는 결과 전달이 아니라 그래프 범위로 공유한 ViewModel이 맞다.

```kotlin
composable<StepOne> { entry ->
    val parentEntry = remember(entry) { navController.getBackStackEntry<SignupGraph>() }
    val shared: SignupViewModel = hiltViewModel(parentEntry)      // 그래프가 살아 있는 동안 유지
    // ...
}
```

`getBackStackEntry`는 `remember(entry)`로 감싼다. 화면이 백스택에서 제거되는 순간에 그냥 호출하면 예외가 난다.

<br>

# 9. 백스택 제어

## 9-1. 옵션 정리

| 옵션 | 의미 |
| --- | --- |
| `popUpTo<T> { inclusive = false }` | `T`가 나올 때까지 백스택을 비우고 `T`는 남긴다 |
| `popUpTo<T> { inclusive = true }` | `T`까지 포함해서 비운다 |
| `launchSingleTop = true` | 이미 맨 위에 같은 목적지가 있으면 새로 쌓지 않는다 |
| `saveState = true` / `restoreState = true` | 비워지는 화면의 상태를 저장하고, 다시 들어올 때 복원한다 (10장) |
| `popBackStack<T>(inclusive)` | 이동 없이 `T`까지 되돌아간다 |

## 9-2. 자주 쓰는 상황

```kotlin
// 흐름이 끝났을 때 그 흐름의 화면들을 모두 제거하고 결과 화면으로
navController.navigate(OrderComplete) {
    popUpTo<CartGraph> { inclusive = true }
}

// 특정 화면까지 돌아가기 (이동 없음)
navController.popBackStack<NoteList>(inclusive = false)

// 같은 화면이 맨 위에 이미 있으면 다시 쌓지 않기
navController.navigate(SettingsHome) { launchSingleTop = true }
```

## 9-3. 뒤로 가기 처리

| 상황 | 처리 |
| --- | --- |
| 화면의 뒤로 가기 버튼 / 시스템 뒤로 가기 | `popBackStack()`. 스택에 더 이상 없으면 Activity가 종료된다 |
| 편집 중 변경사항이 있을 때 | `BackHandler(enabled = hasUnsavedChanges)`로 가로채서 확인 다이얼로그를 띄운다 |
| 바텀 시트나 검색창이 열려 있을 때 | 그 UI를 먼저 닫는 `BackHandler` |

```kotlin
BackHandler(enabled = state.hasUnsavedChanges) {
    viewModel.onIntent(NoteEditIntent.ClickBack)       // 확인 다이얼로그 표시 여부는 ViewModel이 결정
}
```

`BackHandler`는 **필요할 때만 `enabled = true`** 로 둔다. 항상 켜 두면 시스템의 예측 뒤로 가기 애니메이션이 동작하지 않는다.

## 9-4. 예측 뒤로 가기

```xml
<application android:enableOnBackInvokedCallback="true" ...>
```

이 설정을 켜면 Android 13 이상에서 뒤로 가기 제스처 중에 이전 화면의 미리보기가 보인다. Navigation Compose 2.8의 기본 전환은 이를 지원하고, 화면별 전환은 `enterTransition` / `popExitTransition` / `predictivePopEnterTransition` 등으로 바꿀 수 있다. 커스텀 `BackHandler`가 필요한 화면에서만 `PredictiveBackHandler`를 고려한다.

## 9-5. 더블 탭 방지

6-2의 `navigateIfResumed`로 대부분 막는다. `launchSingleTop`은 **같은 목적지가 맨 위에 있을 때**만 효과가 있고, 인자가 다른 같은 타입(예: `NoteDetail("a")` 직후 `NoteDetail("b")`)은 별개로 쌓일 수 있으므로 RESUMED 확인이 더 확실하다.

<br>

# 10. 바텀 탭과 탭별 백스택 상태 보존

## 10-1. 목표

| 상황 | 기대 동작 |
| --- | --- |
| 탭을 옮겼다가 돌아옴 | 그 탭의 **스크롤 위치와 하위 화면**이 그대로 |
| 탭 안에서 깊이 들어간 상태에서 다른 탭으로 | 돌아오면 같은 깊이로 복원 |
| 현재 탭을 다시 누름 | 탭 루트이면 **맨 위로 스크롤**, 깊은 화면이면 **탭 루트로** |
| 다른 탭의 루트에서 뒤로 가기 | 시작 탭으로 이동, 시작 탭에서 뒤로 가기는 앱 종료 |

## 10-2. 탭 정의

```kotlin
enum class TopLevelTab(
    val graph: Any,
    val startRoute: Any,
    @StringRes val labelRes: Int,
    @DrawableRes val iconRes: Int,
) {
    Notes(NotesGraph, NoteList, R.string.tab_notes, R.drawable.ic_notes),
    Favorites(FavoritesGraph, FavoriteList, R.string.tab_favorites, R.drawable.ic_favorite),
    Settings(SettingsGraph, SettingsHome, R.string.tab_settings, R.drawable.ic_settings),
}
```

## 10-3. 탭으로 이동: save / restore

```kotlin
fun NavController.navigateToTab(tab: TopLevelTab) {
    navigate(tab.graph) {
        // 시작 목적지까지 백스택을 비우되, 비워지는 화면들의 상태는 저장한다
        popUpTo(graph.findStartDestination().id) { saveState = true }
        launchSingleTop = true         // 같은 탭을 연속으로 눌러도 중복 쌓이지 않는다
        restoreState = true            // 이전에 저장한 상태가 있으면 복원한다
    }
}
```

`saveState`와 `restoreState`는 **짝**이다. 둘 중 하나만 있으면 상태가 저장되지 않거나 복원되지 않는다. (`graph.findStartDestination()`은 `androidx.navigation.NavGraph.Companion.findStartDestination`을 import한다.)

## 10-4. 백스택이 이렇게 바뀐다

```text
시작                   [NoteList]
즐겨찾기 탭으로        [NoteList, FavoriteList]                     (NoteList는 시작 목적지라 남는다)
설정 탭으로            [NoteList, SettingsHome]                     FavoriteList는 저장됨
  설정 > 언어로 들어감  [NoteList, SettingsHome, LanguageSettings]
즐겨찾기 탭으로        [NoteList, FavoriteList]                     SettingsHome, LanguageSettings 저장됨
설정 탭으로 돌아옴     [NoteList, SettingsHome, LanguageSettings]    복원됨
```

- 시작 탭의 루트(`NoteList`)가 항상 백스택 바닥에 남는다. 그래서 **다른 탭의 루트에서 뒤로 가기를 누르면 시작 탭으로 돌아가고**, 시작 탭에서 누르면 앱이 종료된다. 별도의 `BackHandler`가 필요 없다.
- 저장된 화면은 스크롤 위치(`rememberLazyListState`는 `rememberSaveable` 기반), 입력 중인 텍스트(`rememberSaveable`), **ViewModel**까지 일반적으로 함께 복원된다.

## 10-5. 무엇이 보존되고 무엇이 아닌가

| 상태 | 탭 전환 후 |
| --- | --- |
| `rememberSaveable`, `rememberLazyListState()` | 복원됨 |
| ViewModel (해당 entry에 범위가 지정된 것) | 유지됨 |
| `remember { mutableStateOf(...) }` (saveable 아님) | **사라짐** |
| 진행 중인 애니메이션, 포커스 | 사라짐 |
| 탭 루트가 아닌 다른 탭의 `NoteList`(시작 탭) | 백스택에 남아 있어서 그대로 유지됨 |

## 10-6. 선택된 탭 표시

```kotlin
val selected = destination?.hierarchy?.any { it.hasRoute(tab.graph::class) } == true
```

`destination.route == "notes"` 같은 문자열 비교를 하지 않는다. `hierarchy`(현재 목적지와 그 부모 그래프들)를 따라가면서 `hasRoute`로 확인하면 **탭 안의 하위 화면에서도** 해당 탭이 선택된 상태로 남는다.

## 10-7. 탭을 다시 눌렀을 때

```kotlin
class TabReselectEvents {
    private val _events = MutableSharedFlow<TopLevelTab>(extraBufferCapacity = 1)
    val events: SharedFlow<TopLevelTab> = _events.asSharedFlow()
    fun emit(tab: TopLevelTab) { _events.tryEmit(tab) }
}

val LocalTabReselectEvents = staticCompositionLocalOf<TabReselectEvents> {
    error("TabReselectEvents가 제공되지 않았어요")
}

/** 탭 루트 화면에서 "같은 탭을 다시 눌렀을 때"를 받는다 */
@Composable
fun TabReselectEffect(tab: TopLevelTab, onReselect: suspend () -> Unit) {
    val events = LocalTabReselectEvents.current
    val currentOnReselect by rememberUpdatedState(onReselect)
    LaunchedEffect(events, tab) {
        events.events.filter { it == tab }.collect { currentOnReselect() }
    }
}

// 목록 화면에서
TabReselectEffect(TopLevelTab.Notes) { listState.animateScrollToItem(0) }
```

| 현재 위치 | 같은 탭을 다시 누르면 |
| --- | --- |
| 탭 루트 화면 | 맨 위로 스크롤 (`TabReselectEffect`) |
| 탭 안의 깊은 화면 | 탭 루트까지 `popBackStack(tab.startRoute, inclusive = false)` |

이 이벤트는 **한 번만 전달되면 충분한 UI 신호**이므로 `SharedFlow`가 맞다. (화면 상태가 아니고, 놓쳐도 문제가 없다.)

## 10-8. 탭 바를 보여줄 화면

| 방식 | 구현 | 특징 |
| --- | --- | --- |
| **탭 루트에서만 표시** (이 문서) | 목적지가 탭의 시작 라우트일 때만 `bottomBar` 표시 | 상세/편집 같은 전체 화면 흐름이 탭 바를 덮는다. 화면이 넓게 쓰이고 구현이 단순 |
| 탭 안의 모든 화면에서 표시 | 목적지의 `hierarchy`에 탭 그래프가 있으면 표시 | 깊이 들어가도 탭을 바꿀 수 있다. 같은 상세 화면을 여러 탭에서 열어야 하면 탭마다 별도의 라우트가 필요 |

```kotlin
private fun NavDestination?.isTopLevelScreen(): Boolean =
    this != null && TopLevelTab.entries.any { hasRoute(it.startRoute::class) }
```

## 10-9. 같은 상세 화면을 여러 탭에서 여는 방법

| 방식 | 설명 |
| --- | --- |
| **루트 그래프에 한 번만 등록** (이 문서의 `NoteDetail`) | 어느 탭에서 열어도 같은 목적지. 탭 위에 전체 화면으로 쌓이고 뒤로 가면 호출한 탭으로 돌아간다 |
| 탭마다 별도 라우트 (`NotesNoteDetail`, `FavoritesNoteDetail`) | 탭 바를 유지하면서 각 탭의 백스택 안에서 열린다. 라우트가 중복되지만 탭 상태가 더 자연스럽다 |

같은 라우트 타입을 **두 그래프에 등록하지 않는다.** 이동할 목적지가 모호해진다.

## 10-10. 탭마다 NavHost를 두는 대안

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| 하나의 `NavHost` + `saveState/restoreState` (이 문서) | 표준 방식. 메모리 효율적 | 탭 전환 시 이전 탭의 composition은 해제된다 (상태는 복원) |
| 탭마다 `NavHost`, 비활성 탭도 composition 유지 | 탭 전환이 즉각적이고 완전한 상태 유지 | 메모리와 composition 비용, 딥링크·공유 목적지 처리가 복잡 |

대부분의 앱은 하나의 `NavHost`로 충분하다.

<br>

# 11. 최상위 전환: 인증, 온보딩, 딥링크

## 11-1. 최상위 화면 전환은 `navigate`가 아니라 상태로

로그인, 온보딩, 메인처럼 **앱 전체의 모드**가 바뀌는 전환을 `navigate(Login)`으로 처리하면, 백스택과 실제 상태(로그인 여부)가 어긋난다. 뒤로 가기로 로그인 화면이 되돌아오거나, 세션이 만료된 시점에 이미 쌓인 화면 위에 로그인 화면이 얹힌다.

```kotlin
sealed interface AppEntryState {
    data object Loading : AppEntryState
    data object NeedsOnboarding : AppEntryState
    data object NeedsLogin : AppEntryState
    data object Ready : AppEntryState
}

@HiltViewModel
class RootViewModel @Inject constructor(
    onboardingRepository: OnboardingRepository,
    sessionManager: SessionManager,
) : ViewModel() {
    val state: StateFlow<AppEntryState> = combine(
        onboardingRepository.completed,       // Boolean? (null = 읽는 중)
        sessionManager.state,                 // AuthState
    ) { completed, auth ->
        when {
            completed == null || auth is AuthState.Unknown -> AppEntryState.Loading
            completed == false -> AppEntryState.NeedsOnboarding
            auth is AuthState.Unauthenticated -> AppEntryState.NeedsLogin
            else -> AppEntryState.Ready
        }
    }.stateIn(viewModelScope, SharingStarted.Eagerly, AppEntryState.Loading)
}

@Composable
fun AppRoot(viewModel: RootViewModel = hiltViewModel()) {
    val entry by viewModel.state.collectAsStateWithLifecycle()
    when (entry) {
        AppEntryState.Loading -> Unit                    // 스플래시가 가리는 구간
        AppEntryState.NeedsOnboarding -> OnboardingScreen()
        AppEntryState.NeedsLogin -> LoginNavGraph()
        AppEntryState.Ready -> AppScaffold()             // 바텀 탭 + AppNavHost
    }
}
```

- 로그인 성공, 세션 만료, 온보딩 완료가 모두 **상태 변화**로 처리된다.
- 모드가 바뀌면 그래프가 통째로 교체되므로 이전 모드의 백스택이 남지 않는다.
- 프로세스가 종료되어도 상태(저장된 토큰, 온보딩 여부)에서 올바른 화면이 복원된다.
- `AppEntryState`를 만드는 값(`SessionManager`, 온보딩 완료 여부)은 로그인/인증 문서와 온보딩 문서의 구성을 그대로 쓴다.

## 11-2. 로그인 후 원래 가려던 곳으로

딥링크나 알림으로 들어왔는데 로그인이 필요한 경우, 대상 URI를 저장했다가 로그인 후에 이동한다.

```kotlin
// 최초 진입 시 (Activity.onCreate / onNewIntent)
rootViewModel.rememberPendingLink(intent.data?.toString())   // SavedStateHandle에 보관

// AppScaffold 진입 직후
LaunchedEffect(pendingLink) {
    pendingLink?.let { uri ->
        navController.navigate(uri.toUri())                  // 등록된 딥링크로 이동
        rootViewModel.clearPendingLink()
    }
}
```

## 11-3. 딥링크 연결

```kotlin
composable<NoteDetail>(
    deepLinks = listOf(navDeepLink<NoteDetail>(basePath = "myapp://note")),
) { /* ... */ }
```

```xml
<activity android:name=".MainActivity" android:launchMode="singleTop" ...>
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="myapp" android:host="note" />
    </intent-filter>
</activity>
```

라우트의 필수 인자는 경로에, 선택 인자는 쿼리 파라미터에 매핑된다. 이미 실행 중인 앱에 새 딥링크가 들어오는 경우(`onNewIntent`)의 처리, 링크 검증, 앱 링크(`https`)와 공유는 별도 문서에서 자세히 다룬다.

<br>

# 12. Navigation 3에서는

## 12-1. 무엇이 달라졌는가

Navigation 3는 Compose를 위해 새로 만든 라이브러리로, 가장 큰 차이는 **백스택을 라이브러리가 아니라 앱이 소유한다**는 점이다. `NavDisplay`는 키 목록(스냅샷 상태로 지원되는 `List`)을 관찰해서 화면을 그린다. 2025년 11월에 1.0이 안정화되었고, 이 문서를 쓰는 시점(2026년 12월)에는 1.2 계열이 안정 버전이다. 버전별 API는 공식 문서에서 확인한다.

| 개념 | Navigation Compose (Nav2) | Navigation 3 |
| --- | --- | --- |
| 라우트 | `@Serializable` 클래스/객체 | `@Serializable` + `NavKey` 구현 |
| 백스택 | `NavController`가 내부에 보관 | 앱이 소유하는 `NavBackStack` (`rememberNavBackStack`) |
| 이동 | `navController.navigate(route)` | `backStack.add(key)` |
| 뒤로 | `popBackStack()` | `backStack.removeLastOrNull()` |
| 화면 정의 | `NavHost { composable<T> { } }` | `NavDisplay(entryProvider = entryProvider { entry<T> { } })` |
| 인자 | `toRoute<T>()` | 키 자체가 인자 (`entry<T> { key -> key.noteId }`) |
| ViewModel 범위 | `NavBackStackEntry` | `NavEntry` (전용 데코레이터와 `lifecycle-viewmodel-navigation3`) |
| 탭별 백스택 | `saveState` / `restoreState` | 앱이 탭별 백스택을 직접 관리 |
| 결과 반환 | 이전 entry의 `savedStateHandle` | 1.2에서 제공하는 Result API (또는 앱이 직접 상태로 관리) |
| 딥링크 | `navDeepLink<T>` | 1.2의 `DeepLinkRequest` / `DeepLinkMatcher` |

## 12-2. 기본 구조

```kotlin
@Serializable data object NoteList : NavKey
@Serializable data class NoteDetail(val noteId: String) : NavKey

@Composable
fun AppNav3() {
    // 화면 회전과 프로세스 종료에서 유지되는 백스택 (키는 직렬화 가능해야 한다)
    val backStack = rememberNavBackStack(NoteList)

    NavDisplay(
        backStack = backStack,
        onBack = { backStack.removeLastOrNull() },
        entryDecorators = listOf(
            rememberSaveableStateHolderNavEntryDecorator(),        // 화면별 rememberSaveable 상태
            rememberViewModelStoreNavEntryDecorator(),             // 화면(entry)별 ViewModel
        ),
        entryProvider = entryProvider {
            entry<NoteList> {
                NoteListScreen(
                    onOpenNote = { id -> backStack.add(NoteDetail(id)) },
                    onCreateNote = { /* backStack.add(NoteEdit()) */ },
                )
            }
            entry<NoteDetail> { key ->
                NoteDetailScreen(noteId = key.noteId, onClose = { backStack.removeLastOrNull() })
            }
        },
    )
}
```

`entryDecorators`의 기본값과 데코레이터 함수 이름은 버전에 따라 다를 수 있으니 사용하는 버전의 문서를 확인한다.

## 12-3. 이 문서의 원칙은 그대로 적용된다

| 원칙 | Nav3에서 |
| --- | --- |
| 라우트는 타입 | `NavKey` + `@Serializable` |
| 식별자만 넘긴다 | 키에 `noteId`만 담는다 |
| 화면은 이동 방법을 모른다 | 화면은 콜백만 받고, `entryProvider`에서 `backStack.add/remove`로 연결 |
| 결과는 한 번만 소비 | 결과 API 또는 앱이 만든 상태에서 소비 후 제거 |
| 더블 탭 방지 | 같은 키를 연속으로 추가하지 않도록 이동 함수에서 막거나 `dropUnlessResumed` 사용 |
| ViewModel은 entry 범위 | entry 데코레이터가 보장 |

## 12-4. 탭별 백스택은 앱이 직접 구성한다

Nav3에는 `saveState` / `restoreState` 같은 옵션이 없다. 대신 앱이 `탭 → 백스택` 목록을 들고, **현재 탭에 보여줄 키들을 합쳐서** 화면에 전달하는 구조를 직접 만든다. 이 방식은 공식 recipes 저장소의 **multiple back stacks** 예제를 기준으로 구현하는 것을 권장한다. (함수 이름과 시그니처가 버전마다 달라질 수 있어서 이 문서에는 옮기지 않는다.)

핵심 설계는 다음과 같다.

| 설계 | 내용 |
| --- | --- |
| 탭별 백스택 | `Map<탭 키, 백스택>` |
| 현재 탭 | 저장 가능한 상태 하나 (프로세스 종료에서 복원) |
| 시작 탭 | 항상 백스택 바닥에 둔다 (다른 탭 루트에서 뒤로 가기 → 시작 탭 → 종료) |
| 이동 / 뒤로 | 현재 탭의 백스택만 조작하는 작은 클래스(`Navigator`)로 감싼다 |

ViewModel이나 화면이 `backStack`을 직접 만지지 않고 이 `Navigator`를 통하게 하면 이동 규칙이 한 곳에 모인다.

## 12-5. 어떻게 옮길 것인가

| 상황 | 권장 |
| --- | --- |
| 이미 Navigation Compose 2.8+ type-safe로 잘 동작 | 당장 옮기지 않아도 된다. 이 문서의 원칙으로 정리 |
| 새 프로젝트 | Nav3를 우선 검토 |
| 목록-상세 같은 적응형 레이아웃이 핵심 | Nav3의 Scene 기능이 유리 |
| 옮기기로 결정 | 라우트에 `NavKey`를 구현 → `NavController`를 백스택 보관 클래스로 대체 → `NavHost`의 목적지를 `entryProvider`로 이동 → `NavHost`를 `NavDisplay`로 교체. 공식 마이그레이션 가이드를 따른다 |

**화면이 `NavController`를 모르고 콜백만 받는 구조**로 만들어 두면 Nav2에서 Nav3로 옮길 때 바뀌는 곳이 `NavHost` 한 파일로 한정된다.

<br>

# 13. MVI에서의 상태 관리

## 13-1. 네비게이션은 Effect로 보낸다

| 종류 | 위치 | 이유 |
| --- | --- | --- |
| 편집 중인 값, 저장 중 여부, 확인 다이얼로그 표시 | `UiState` | 화면이 다시 그려져도 유지 |
| "카테고리 선택 화면을 열고 싶다", "화면을 닫고 싶다" | `Effect` | 1회성 의도. 다시 그려질 때 반복되면 안 됨 |
| 카테고리 선택 결과 | `Intent` (`ResultEffect`가 변환) | 시스템/다른 화면이 발생시킨 입력 |
| 현재 화면, 선택된 탭 | 백스택에서 파생 | ViewModel이 따로 들지 않는다 |

**ViewModel은 `NavController`를 주입받지 않는다.** ViewModel은 "닫고 싶다"는 의도만 Effect로 내보내고, 실제 이동은 화면이 받은 콜백으로 일어난다.

## 13-2. 이동을 상태로 표현하는 방식과 비교

| 방식 | 설명 | 평가 |
| --- | --- | --- |
| **Effect → 콜백** (이 문서) | ViewModel이 Effect를 보내고 화면이 콜백을 호출 | 단순하다. 이벤트가 한 번만 처리되도록 수집 방식에 주의 |
| 이동을 `UiState`에 담기 | 상태에 `navigateTo`를 두고 화면이 이동한 뒤 "처리됨"을 알림 | 테스트하기 쉽지만 소비 확인(ack) 코드가 늘어난다 |

## 13-3. Effect 수집 시점

화면이 **보이지 않는 동안**(백그라운드, 다른 화면이 위에 있음) Effect를 처리해서 이동하면 상태 불일치나 예외의 원인이 된다. `STARTED`일 때만 수집한다. `Channel`은 수집이 없는 동안 Effect를 버퍼에 보관하므로 화면이 돌아오면 이어서 전달된다.

```kotlin
@Composable
fun <T> CollectEffects(effects: Flow<T>, onEffect: suspend (T) -> Unit) {
    val lifecycleOwner = LocalLifecycleOwner.current
    val currentOnEffect by rememberUpdatedState(onEffect)

    LaunchedEffect(effects, lifecycleOwner) {
        lifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
            effects.collect { currentOnEffect(it) }
        }
    }
}
```

## 13-4. 계약 (편집 화면)

```kotlin
data class NoteEditState(
    val title: String = "",
    val content: String = "",
    val categoryId: String? = null,
    val hasUnsavedChanges: Boolean = false,
    val showDiscardDialog: Boolean = false,
    val isSaving: Boolean = false,
)

sealed interface NoteEditIntent {
    data class TitleChanged(val title: String) : NoteEditIntent
    data class ContentChanged(val content: String) : NoteEditIntent
    data class CategorySelected(val categoryId: String) : NoteEditIntent      // ResultEffect에서 변환
    data object ClickPickCategory : NoteEditIntent
    data object ClickSave : NoteEditIntent
    data object ClickBack : NoteEditIntent                                     // 시스템/앱바 뒤로 가기
    data object ConfirmDiscard : NoteEditIntent
    data object DismissDiscard : NoteEditIntent
}

sealed interface NoteEditEffect {
    data class OpenCategoryPicker(val selectedId: String?) : NoteEditEffect
    data object Close : NoteEditEffect
}
```

## 13-5. ViewModel

```kotlin
@HiltViewModel
class NoteEditViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    private val repository: NoteRepository,
) : ViewModel() {

    private val route = savedStateHandle.toRoute<NoteEdit>()

    private val _state = MutableStateFlow(NoteEditState())
    val state = _state.asStateFlow()

    private val _effect = Channel<NoteEditEffect>(Channel.BUFFERED)
    val effect = _effect.receiveAsFlow()

    init {
        route.noteId?.let { id ->
            viewModelScope.launch {
                repository.observeNote(id).first()?.let { note ->          // 수정이면 현재 값을 한 번 읽어 입력 상태로 만든다
                    _state.update { it.copy(title = note.title, content = note.content) }
                }
            }
        }
    }

    fun onIntent(intent: NoteEditIntent) {
        when (intent) {
            is NoteEditIntent.TitleChanged -> _state.update { it.copy(title = intent.title, hasUnsavedChanges = true) }
            is NoteEditIntent.ContentChanged -> _state.update { it.copy(content = intent.content, hasUnsavedChanges = true) }

            is NoteEditIntent.CategorySelected ->
                _state.update { it.copy(categoryId = intent.categoryId, hasUnsavedChanges = true) }

            NoteEditIntent.ClickPickCategory ->
                send(NoteEditEffect.OpenCategoryPicker(_state.value.categoryId))

            NoteEditIntent.ClickSave -> save()

            NoteEditIntent.ClickBack ->
                if (_state.value.hasUnsavedChanges) _state.update { it.copy(showDiscardDialog = true) }
                else send(NoteEditEffect.Close)

            NoteEditIntent.ConfirmDiscard -> {
                _state.update { it.copy(showDiscardDialog = false) }
                send(NoteEditEffect.Close)
            }
            NoteEditIntent.DismissDiscard -> _state.update { it.copy(showDiscardDialog = false) }
        }
    }

    private fun save() {
        val s = _state.value
        if (s.isSaving) return
        _state.update { it.copy(isSaving = true) }
        viewModelScope.launch {
            repository.save(route.noteId ?: UUID.randomUUID().toString(), s.title, s.content)
            _state.update { it.copy(isSaving = false, hasUnsavedChanges = false) }
            send(NoteEditEffect.Close)
        }
    }

    private fun send(effect: NoteEditEffect) {
        viewModelScope.launch { _effect.send(effect) }
    }
}
```

## 13-6. 화면

```kotlin
@Composable
fun NoteEditScreen(
    viewModel: NoteEditViewModel,
    onPickCategory: (selectedId: String?) -> Unit,
    onClose: () -> Unit,
) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    CollectEffects(viewModel.effect) { effect ->
        when (effect) {
            is NoteEditEffect.OpenCategoryPicker -> onPickCategory(effect.selectedId)
            NoteEditEffect.Close -> onClose()
        }
    }

    // 변경사항이 있을 때만 뒤로 가기를 가로챈다 (예측 뒤로 가기를 불필요하게 막지 않는다)
    BackHandler(enabled = state.hasUnsavedChanges) {
        viewModel.onIntent(NoteEditIntent.ClickBack)
    }

    // 제목/본문 입력, 카테고리 선택 버튼, 저장 버튼 ...

    if (state.showDiscardDialog) {
        AlertDialog(
            onDismissRequest = { viewModel.onIntent(NoteEditIntent.DismissDiscard) },
            title = { Text(stringResource(R.string.discard_title)) },
            text = { Text(stringResource(R.string.discard_message)) },
            confirmButton = {
                TextButton(onClick = { viewModel.onIntent(NoteEditIntent.ConfirmDiscard) }) {
                    Text(stringResource(R.string.action_discard))
                }
            },
            dismissButton = {
                TextButton(onClick = { viewModel.onIntent(NoteEditIntent.DismissDiscard) }) {
                    Text(stringResource(R.string.action_cancel))
                }
            },
        )
    }
}
```

앱바의 뒤로 가기 버튼도 같은 `ClickBack` Intent를 보내서 시스템 뒤로 가기와 **같은 경로**를 타게 한다.

<br>

# 14. 테스트

## 14-1. 인자: ViewModel

```kotlin
@Test
fun 새_메모는_noteId가_null이다() = runTest {
    val vm = NoteEditViewModel(
        savedStateHandle = SavedStateHandle(),        // 인자 없음 = NoteEdit()의 기본값
        repository = FakeNoteRepository(),
    )
    // 새 메모: 불러오기를 시도하지 않고 빈 입력 상태로 시작
    assertEquals("", vm.state.value.title)
}
```

`SavedStateHandle.toRoute<T>()`는 Android 클래스(Bundle)를 사용할 수 있어서 단위 테스트에서 Robolectric이 필요할 수 있다. 계측 테스트나 Robolectric 중 프로젝트의 방식에 맞춰 실행한다.

## 14-2. MVI: Effect와 Intent

```kotlin
@Test
fun 변경사항이_있을_때_뒤로_가기는_확인_다이얼로그를_띄운다() = runTest {
    val vm = createViewModel()
    vm.onIntent(NoteEditIntent.TitleChanged("수정"))

    vm.onIntent(NoteEditIntent.ClickBack)

    assertTrue(vm.state.value.showDiscardDialog)
}

@Test
fun 변경사항이_없으면_바로_닫는다() = runTest {
    val vm = createViewModel()

    vm.onIntent(NoteEditIntent.ClickBack)

    assertEquals(NoteEditEffect.Close, vm.effect.first())
}

@Test
fun 카테고리_선택_화면을_열_때_현재_선택값을_전달한다() = runTest {
    val vm = createViewModel()
    vm.onIntent(NoteEditIntent.CategorySelected("work"))

    vm.onIntent(NoteEditIntent.ClickPickCategory)

    assertEquals(NoteEditEffect.OpenCategoryPicker("work"), vm.effect.first())
}
```

## 14-3. NavHost: `TestNavHostController`

```kotlin
class NavigationTest {

    @get:Rule val composeRule = createComposeRule()

    private lateinit var navController: TestNavHostController

    @Before
    fun setUp() {
        composeRule.setContent {
            navController = TestNavHostController(LocalContext.current).apply {
                navigatorProvider.addNavigator(ComposeNavigator())
            }
            AppNavHost(navController)
        }
    }

    @Test
    fun 시작_화면은_메모_목록이다() {
        assertTrue(navController.currentBackStackEntry?.destination?.hasRoute<NoteList>() == true)
    }

    @Test
    fun 상세로_이동하면_인자가_전달된다() {
        composeRule.runOnUiThread { navController.navigate(NoteDetail("n1")) }
        composeRule.waitForIdle()

        val route = navController.currentBackStackEntry?.toRoute<NoteDetail>()
        assertEquals("n1", route?.noteId)
    }

    @Test
    fun 탭을_옮겼다_돌아오면_설정_탭의_하위_화면이_복원된다() {
        composeRule.runOnUiThread { navController.navigateToTab(TopLevelTab.Settings) }
        composeRule.waitForIdle()
        composeRule.runOnUiThread { navController.navigate(LanguageSettings) }
        composeRule.waitForIdle()

        composeRule.runOnUiThread { navController.navigateToTab(TopLevelTab.Favorites) }
        composeRule.waitForIdle()
        composeRule.runOnUiThread { navController.navigateToTab(TopLevelTab.Settings) }
        composeRule.waitForIdle()

        assertTrue(navController.currentBackStackEntry?.destination?.hasRoute<LanguageSettings>() == true)
    }

    @Test
    fun 다른_탭_루트에서_뒤로_가면_시작_탭으로_간다() {
        composeRule.runOnUiThread { navController.navigateToTab(TopLevelTab.Favorites) }
        composeRule.waitForIdle()

        composeRule.runOnUiThread { navController.popBackStack() }
        composeRule.waitForIdle()

        assertTrue(navController.currentBackStackEntry?.destination?.hasRoute<NoteList>() == true)
    }
}
```

화면의 실제 구현(ViewModel, Hilt)을 거치지 않으려면 테스트용 `NavHost`에 빈 화면을 연결해서 **이동 규칙만** 검증한다.

## 14-4. 결과 반환

```kotlin
@Test
fun 결과를_반환하면_이전_화면이_한_번만_받는다() {
    val received = mutableListOf<String>()

    composeRule.setContent {
        val nav = rememberNavController()
        NavHost(nav, startDestination = NoteEdit()) {
            composable<NoteEdit> { entry ->
                entry.ResultEffect(NoteResults.Category) { received += it }
                Button(onClick = { nav.navigate(CategoryPicker()) }) { Text("pick") }
            }
            composable<CategoryPicker> { entry ->
                Button(onClick = { nav.popWithResult(entry, NoteResults.Category, "work") }) { Text("select") }
            }
        }
    }

    composeRule.onNodeWithText("pick").performClick()
    composeRule.waitForIdle()                                   // 전환이 끝나 RESUMED가 될 때까지
    composeRule.onNodeWithText("select").performClick()
    composeRule.waitForIdle()

    assertEquals(listOf("work"), received)                      // 한 번만 전달
}

@Test
fun 취소하면_결과가_전달되지_않는다() {
    val received = mutableListOf<String>()

    composeRule.setContent {
        val nav = rememberNavController()
        NavHost(nav, startDestination = NoteEdit()) {
            composable<NoteEdit> { entry ->
                entry.ResultEffect(NoteResults.Category) { received += it }
                Button(onClick = { nav.navigate(CategoryPicker()) }) { Text("pick") }
            }
            composable<CategoryPicker> { entry ->
                Button(onClick = { nav.popBackStackIfResumed(entry) }) { Text("cancel") }
            }
        }
    }

    composeRule.onNodeWithText("pick").performClick()
    composeRule.waitForIdle()
    composeRule.onNodeWithText("cancel").performClick()
    composeRule.waitForIdle()

    assertTrue(received.isEmpty())
}
```

## 14-5. 더블 탭

`composeRule.mainClock.autoAdvance = false`로 시계를 멈춘 뒤 같은 항목을 연속으로 클릭하고, 시계를 진행시켰을 때 **백스택에 상세 화면이 하나만** 있는지 확인한다.

## 14-6. 수동 확인 체크리스트

- 목록을 스크롤하고 상세에 들어갔다 나와도 스크롤 위치가 유지된다.
- 탭 A에서 깊이 들어간 뒤 탭 B로 갔다가 돌아오면 같은 깊이로 복원된다.
- 같은 탭을 다시 누르면 루트에서는 맨 위로 스크롤되고, 깊은 화면에서는 루트로 돌아간다.
- 다른 탭의 루트에서 뒤로 가기를 누르면 시작 탭으로 가고, 시작 탭에서 누르면 앱이 종료된다.
- 항목을 빠르게 두 번 눌러도 상세 화면이 한 번만 열린다.
- 카테고리를 고르고 돌아오면 입력 중이던 제목과 본문이 그대로이고 선택값이 반영된다. 화면을 회전해도 결과가 다시 처리되지 않는다.
- 선택 화면에서 뒤로 가기로 취소하면 이전 화면은 아무 변화가 없다.
- 개발자 옵션의 "활동 유지 안 함"(또는 `adb shell am kill <패키지>`)으로 프로세스를 종료한 뒤 복귀하면 같은 화면과 인자로 복원된다.
- 편집 중 뒤로 가기를 누르면 확인 다이얼로그가 뜨고, 변경사항이 없으면 바로 닫힌다.
- 로그아웃 또는 세션 만료 시 로그인 화면으로 바뀌고, 뒤로 가기로 이전 화면이 보이지 않는다.
- 로그인 필요한 딥링크로 진입하면 로그인 후 해당 화면으로 이동한다.
- Android 13 이상에서 예측 뒤로 가기 애니메이션이 동작한다.

<br>

# 15. 흔한 실수

## 15-1. 문자열 라우트와 수동 인코딩

오타는 런타임에 크래시하고, 인자에 `/`나 `?`가 들어가면 경로가 깨진다. `@Serializable` 라우트를 쓴다.

## 15-2. 객체를 통째로 인자로 전달

데이터가 사본이 되어 저장소와 어긋나고, 큰 값은 `TransactionTooLargeException`을 일으킨다. 식별자만 넘기고 목적지가 저장소에서 읽는다.

## 15-3. 화면에 `NavController`를 넘김

프리뷰와 테스트가 어렵고 라우트 변경이 화면 전체로 번진다. 화면은 콜백만 받고 이동은 `NavHost`에서 한다.

## 15-4. ViewModel이 `NavController`를 들고 있음

ViewModel이 화면보다 오래 살아서 누수가 생긴다. ViewModel은 Effect로 의도만 보낸다.

## 15-5. 더블 탭에 같은 화면이 두 번 쌓임

빠른 연속 탭이 같은 이동을 두 번 일으킨다. 현재 entry가 RESUMED일 때만 이동한다.

## 15-6. 전역 `SharedFlow`나 싱글톤으로 결과 전달

구독 시점에 따라 이벤트를 놓치고, 프로세스 종료에서 사라지며, 소비 주체가 불명확하다. `savedStateHandle` 결과, 공유 ViewModel, 저장소 중 상황에 맞는 방법을 쓴다.

## 15-7. 결과를 소비한 뒤 지우지 않음

화면이 다시 composition될 때마다 같은 결과가 또 처리된다. 처리한 뒤 `remove`한다.

## 15-8. 결과 키 충돌과 문자열 오타

다른 화면의 결과와 섞이거나 키가 서로 달라서 결과가 전달되지 않는다. `ResultKey<T>`로 타입과 이름을 한 곳에서 정의한다.

## 15-9. 결과에 Bundle에 담을 수 없는 객체

프로세스 종료에서 복원되지 않거나 크래시한다. 문자열, 숫자, Boolean, enum, 식별자만 넘긴다.

## 15-10. 취소를 `null` 결과로 표현

"선택 안 함"과 "취소"를 구분할 수 없다. 취소는 결과를 남기지 않는 것으로 표현한다.

## 15-11. 탭 이동에 `popUpTo` 없이 `navigate`

탭을 누를 때마다 백스택에 쌓여서 뒤로 가기가 탭 이동 기록을 되짚는다. `popUpTo(start) { saveState = true }`, `launchSingleTop`, `restoreState`를 함께 쓴다.

## 15-12. `saveState`와 `restoreState`를 한쪽만 설정

상태가 저장되지 않거나 복원되지 않아서 탭을 옮길 때마다 초기화된다. 둘은 항상 짝이다.

## 15-13. 선택된 탭을 `route` 문자열로 판정

탭 안의 하위 화면에서 선택 표시가 사라진다. `hierarchy`와 `hasRoute`로 판정한다.

## 15-14. 탭 재선택을 처리하지 않음

현재 탭을 다시 눌러도 아무 일이 일어나지 않아서 깊은 화면에서 루트로 돌아갈 방법이 없다. 루트에서는 맨 위로 스크롤, 깊은 화면에서는 루트로 이동한다.

## 15-15. 로그인/온보딩을 `navigate`로 처리

백스택과 인증 상태가 어긋나서 뒤로 가기로 로그인 화면이 돌아오거나 세션 만료 시 화면이 겹친다. 최상위 모드는 상태에서 파생해서 그래프를 교체한다.

## 15-16. `popUpTo`의 `inclusive`를 혼동

`inclusive = true`는 지정한 목적지까지 **함께** 제거한다. 지정한 화면이 남기를 기대했다면 `false`다.

## 15-17. 같은 라우트를 두 그래프에 등록

어느 목적지로 이동할지 모호해지고 백스택이 예측되지 않는다. 공유하는 화면은 루트 그래프에 한 번만 등록하거나 탭마다 별도의 라우트를 만든다.

## 15-18. `getBackStackEntry`를 `remember` 없이 호출

화면이 제거되는 순간에 호출되면 "백스택에 없다"는 예외가 난다. `remember(entry) { ... }`로 감싼다.

## 15-19. 인자 이름 변경으로 딥링크 깨짐

프로퍼티 이름이 URL 파라미터이므로 이미 배포한 링크가 동작하지 않는다. 새 인자는 기본값과 함께 추가하고 기존 이름은 유지한다.

## 15-20. 화면이 보이지 않을 때 Effect로 이동

백그라운드에서 이동하면 상태 불일치나 예외가 생긴다. `STARTED`일 때만 Effect를 수집한다.

## 15-21. `BackHandler`를 항상 켬

예측 뒤로 가기 애니메이션이 동작하지 않는다. 가로채야 할 때(`hasUnsavedChanges` 등)만 `enabled = true`로 둔다.

## 15-22. `remember`로 들고 있어서 탭 전환이나 프로세스 종료에서 상태가 사라짐

스크롤 위치, 입력 중인 텍스트는 `rememberSaveable`(또는 ViewModel)에 둔다.

## 15-23. Nav2와 Nav3를 한 앱에 섞음

백스택의 소유자가 둘이 되어 뒤로 가기와 상태 복원이 서로 충돌한다. 한 방식으로 통일하고, 옮길 때는 화면 단위가 아니라 `NavHost` 전체를 교체한다.

<br>

# 16. 전체 예제 (복붙용)

## 16-1. 라우트

```kotlin
// 탭 그래프 / 탭 루트
@Serializable data object NotesGraph
@Serializable data object NoteList
@Serializable data object FavoritesGraph
@Serializable data object FavoriteList
@Serializable data object SettingsGraph
@Serializable data object SettingsHome
@Serializable data object LanguageSettings

// 탭 위에 전체 화면으로 쌓이는 화면
@Serializable data class NoteDetail(val noteId: String)
@Serializable data class NoteEdit(val noteId: String? = null)
@Serializable data class CategoryPicker(val selectedId: String? = null)
@Serializable data class ConfirmDelete(val noteId: String)
```

## 16-2. 코드 위치

| 코드 | 위치 |
| --- | --- |
| 라우트 정의 | 5장 (위 16-1) |
| `navigateIfResumed`, `popBackStackIfResumed` | 6-2 |
| `AppNavHost`, `noteFlowDestinations` | 6-3 |
| `ResultKey`, `popWithResult`, `ResultEffect` | 8장 |
| `TopLevelTab`, `navigateToTab`, `TabReselectEffect` | 10장 |
| `AppRoot`, `RootViewModel`, `AppEntryState` | 11장 |
| Nav3 구조 | 12장 |
| `CollectEffects`, `NoteEditViewModel`, `NoteEditScreen` | 13장 |
| `TestNavHostController` 테스트 | 14장 |

위 코드를 그대로 사용한다.

## 16-3. AppScaffold와 바텀 바

```kotlin
@Composable
fun AppScaffold() {
    val navController = rememberNavController()
    val backStackEntry by navController.currentBackStackEntryAsState()
    val destination = backStackEntry?.destination
    val reselectEvents = remember { TabReselectEvents() }

    Scaffold(
        bottomBar = {
            if (destination.isTopLevelScreen()) {
                AppBottomBar(
                    destination = destination,
                    onTabClick = { tab, selected ->
                        when {
                            !selected -> navController.navigateToTab(tab)
                            destination.hasRoute(tab.startRoute::class) -> reselectEvents.emit(tab)
                            else -> navController.popBackStack(tab.startRoute, inclusive = false)
                        }
                    },
                )
            }
        },
    ) { padding ->
        CompositionLocalProvider(LocalTabReselectEvents provides reselectEvents) {
            AppNavHost(navController = navController, modifier = Modifier.padding(padding))
        }
    }
}

@Composable
private fun AppBottomBar(
    destination: NavDestination?,
    onTabClick: (tab: TopLevelTab, selected: Boolean) -> Unit,
) {
    NavigationBar {
        TopLevelTab.entries.forEach { tab ->
            val selected = destination?.hierarchy?.any { it.hasRoute(tab.graph::class) } == true
            NavigationBarItem(
                selected = selected,
                onClick = { onTabClick(tab, selected) },
                icon = { Icon(painterResource(tab.iconRes), contentDescription = null) },
                label = { Text(stringResource(tab.labelRes)) },
            )
        }
    }
}

private fun NavDestination?.isTopLevelScreen(): Boolean =
    this != null && TopLevelTab.entries.any { hasRoute(it.startRoute::class) }
```

## 16-4. MainActivity

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        val splash = installSplashScreen()
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()

        setContent {
            AppTheme {
                AppRoot()          // 11장: 상태에 따라 온보딩 / 로그인 / AppScaffold
            }
        }
    }
}
```

## 16-5. 문자열 리소스

```xml
<!-- res/values/strings.xml -->
<string name="tab_notes">메모</string>
<string name="tab_favorites">즐겨찾기</string>
<string name="tab_settings">설정</string>
<string name="discard_title">변경사항을 버릴까요?</string>
<string name="discard_message">저장하지 않은 내용은 사라져요</string>
<string name="action_discard">버리기</string>
<string name="action_cancel">취소</string>
```

## 16-6. 의존성

```kotlin
// build.gradle.kts (app)
plugins {
    kotlin("plugin.serialization")
}

dependencies {
    implementation("androidx.navigation:navigation-compose:<2.8 이상>")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:<최신 버전>")
    implementation("androidx.hilt:hilt-navigation-compose:<최신 버전>")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:<최신 버전>")

    // Navigation 3를 쓴다면 (위의 navigation-compose 대신)
    // implementation("androidx.navigation3:navigation3-runtime:<최신 버전>")
    // implementation("androidx.navigation3:navigation3-ui:<최신 버전>")
    // implementation("androidx.lifecycle:lifecycle-viewmodel-navigation3:<최신 버전>")

    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:<최신 버전>")
    testImplementation("org.robolectric:robolectric:<최신 버전>")
    androidTestImplementation("androidx.navigation:navigation-testing:<2.8 이상>")
    androidTestImplementation("androidx.compose.ui:ui-test-junit4:<최신 버전>")
}
```

<br>

# 정리

1. 네비게이션이 어려운 이유는 화면이 라우트 문자열과 `NavController`를 직접 알고, 인자와 결과가 타입 없이 오가며, 탭 상태가 보존되지 않기 때문이다. 해결은 **라우트를 타입으로**, **인자는 식별자만**, **화면은 콜백만**, **결과는 한 번만**, **탭별 백스택은 저장/복원**이라는 다섯 규칙이다.
2. 라우트는 `@Serializable` 클래스/객체로 정의한다. 이동은 `navigate(NoteDetail(id))`처럼 라우트 인스턴스로 하므로 오타, 인코딩, 타입 변환 문제가 사라진다. 인자는 식별자만 넘기고 목적지가 저장소에서 읽어야 데이터의 원천이 하나로 유지된다. 새 인자는 기본값과 함께 추가한다.
3. "지금 어느 화면인가"는 백스택에서 파생한다. 선택된 탭이나 열린 상세 화면을 ViewModel이 따로 들면 뒤로 가기와 딥링크로 어긋난다.
4. 화면은 `NavController`를 받지 않고 콜백만 받는다. 이동은 `NavHost`(그래프) 한 곳에서 연결하며, 현재 entry가 RESUMED일 때만 이동해서 더블 탭 중복을 막는다. 인자는 `toRoute<T>()`로 Composable과 ViewModel에서 타입 안전하게 받는다.
5. 결과 반환은 이전 entry의 `savedStateHandle`을 쓰되, `ResultKey<T>`로 타입과 이름을 고정하고 `ResultEffect`로 **한 번만 소비하고 지운다.** 취소는 결과를 남기지 않고, 값은 Bundle에 담을 수 있는 작은 타입만 쓰며, 받은 결과는 Intent로 변환해서 ViewModel에 전달한다. 여러 화면에 걸친 작업 데이터는 그래프 범위의 공유 ViewModel을 쓴다. 전역 이벤트 버스는 쓰지 않는다.
6. 바텀 탭은 `popUpTo(start) { saveState = true }` + `launchSingleTop` + `restoreState`를 **짝**으로 쓴다. 시작 탭 루트가 백스택 바닥에 남아서 다른 탭 루트에서 뒤로 가면 시작 탭으로 가고, 스크롤, 입력 텍스트, ViewModel이 함께 복원된다. 선택된 탭은 `hierarchy`와 `hasRoute`로 판정하고, 같은 탭을 다시 누르면 루트에서는 맨 위로 스크롤, 깊은 화면에서는 탭 루트로 이동한다.
7. 로그인, 온보딩 같은 **최상위 모드 전환은 `navigate`가 아니라 상태**로 처리한다. 상태에서 파생한 그래프를 교체하면 백스택과 인증 상태가 어긋나지 않는다. 로그인이 필요한 딥링크는 URI를 저장했다가 로그인 후에 이동한다.
8. MVI에서 ViewModel은 `NavController`를 모르고 "카테고리 선택을 열고 싶다", "닫고 싶다"를 Effect로 내보낸다. 화면은 `STARTED`일 때만 Effect를 수집해서 콜백을 호출하고, `BackHandler`는 가로채야 할 때만 켠다. 앱바와 시스템 뒤로 가기는 같은 Intent를 보내서 같은 경로를 탄다.
9. Navigation 3는 백스택을 앱이 소유하는 구조이고, 2025년 11월에 1.0이 안정화되었다. 이 문서의 원칙(타입 라우트, 식별자만 전달, 콜백 분리, 결과 한 번만, 탭별 백스택)은 그대로 적용되며, 화면이 콜백만 받는 구조로 만들어 두면 옮길 때 바뀌는 곳이 `NavHost` 한 파일로 한정된다. 탭별 백스택과 결과 반환은 버전별 API를 공식 문서와 recipes로 확인한다.
10. 흔한 실수는 문자열 라우트, 객체 통째 전달, 화면에 `NavController` 전달, ViewModel의 `NavController` 보관, 더블 탭 중복, 전역 이벤트로 결과 전달, 결과 미소비 삭제, 탭 이동 시 `popUpTo` 누락과 `saveState`/`restoreState` 불일치, 문자열로 탭 선택 판정, 로그인을 `navigate`로 처리, 같은 라우트의 이중 등록, `BackHandler` 상시 활성화, Nav2/Nav3 혼용이다.
