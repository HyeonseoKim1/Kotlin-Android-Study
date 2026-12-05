# 스와이프 삭제 / 드래그 정렬 리스트

## 목차

1. 개요: 왜 "스와이프 / 드래그 리스트"가 복잡한가
2. 구성 요소
3. 가장 기본적인 구현
4. 상태 설계: 진실의 원천은 정렬된 리스트 하나
5. 스와이프 삭제: SwipeToDismissBox
6. 삭제 취소(Undo)와 삭제 확인
7. 드래그 정렬: 핸들과 라이브러리
8. 정렬 순서 저장: position 설계
9. 드래그 중 상태와 저장 시점
10. 스와이프 + 드래그 함께 쓰기
11. 애니메이션과 햅틱
12. 접근성: 제스처의 대안
13. MVI에서의 상태 관리
14. 테스트
15. 흔한 실수
16. 전체 예제 (복붙용)

<br>

# 1. 개요: 왜 "스와이프 / 드래그 리스트"가 복잡한가

스와이프 삭제와 드래그 정렬은 제스처 하나로 끝나는 기능처럼 보이지만, 리스트의 **데이터와 화면이 서로 어긋나기 쉬운** 기능이다.

1. 스와이프로 밀어낸 행은 화면에서 사라졌는데, 데이터에서는 아직 지워지지 않은 상태가 생긴다.
2. 드래그하는 동안 행이 계속 자리를 바꾸는데, 이때마다 DB에 쓰면 느리고 화면이 튄다. 반대로 저장하지 않으면 앱을 껐다 켜면 순서가 사라진다.
3. 스와이프(가로)와 드래그(세로), 리스트 스크롤(세로)이 같은 행 위에서 서로 제스처를 뺏는다.
4. 실수로 삭제한 항목을 되돌릴 방법이 없다.
5. 제스처는 스크린 리더 사용자에게 보이지 않아서 대안이 없으면 기능을 쓸 수 없다.

해결 원칙은 세 가지다.

- 항목은 **id로 식별**하고 **position으로 정렬**하며, 화면이 읽는 리스트는 **하나**만 둔다.
- 드래그 중에는 **메모리의 로컬 리스트**를 원천으로 쓰고, 드래그가 **끝났을 때 한 번만** 저장한다.
- 스와이프와 드래그는 시작하는 **영역(행 전체 / 핸들)을 분리**하고, 제스처마다 접근성 대안을 함께 제공한다.

데이터 흐름은 다음과 같다.

```text
[삭제]  스와이프 -> Intent(Delete id) -> DB 삭제 -> Flow 갱신 -> 행이 사라짐 -> 스낵바(실행 취소) -> 복원
[정렬]  핸들 드래그 -> Intent(Move) x N (메모리만) -> 드래그 종료 -> Intent(DragFinished) -> DB에 순서 저장
```

<br>

# 2. 구성 요소

| 구성 요소 | 역할 |
| --- | --- |
| `SwipeToDismissBox` | Material3의 스와이프 컨테이너. 임계점을 넘으면 삭제 동작을 확정 |
| `SwipeToDeleteBox` | `SwipeToDismissBox`를 앱 규칙(방향, 임계점, 배경, 햅틱)에 맞게 감싼 Composable |
| Reorderable 라이브러리 | `LazyColumn`에서 드래그로 순서를 바꾸는 기능 (`sh.calvin.reorderable`) |
| `Todo` | 리스트 항목 (`id`, `title`, `position`) |
| `TodoRepository` | 목록 관찰, 삭제, 복원, 순서 저장 |
| `TodoListViewModel` | 정렬된 리스트 상태, 삭제/취소/이동/드래그 종료 처리 |
| `moved()` | 리스트에서 항목 하나를 옮기는 순수 함수 |
| `SnackbarHost` | 삭제 후 "실행 취소" 안내 |

Compose Foundation에는 `LazyColumn`을 드래그로 정렬하는 기능이 기본 제공되지 않는다. 직접 구현하면 자동 스크롤, 자리 바꿈 판정, 드래그 중 항목의 z-order까지 다뤄야 해서, 이 문서는 유지보수되는 라이브러리를 사용한다. (7장)

<br>

# 3. 가장 기본적인 구현

스와이프로 지우는 가장 단순한 형태다.

```kotlin
@Composable
fun SimpleSwipeList(items: List<String>, onRemove: (String) -> Unit) {
    LazyColumn {
        items(items) { item ->                       // key 없음
            val dismissState = rememberSwipeToDismissBoxState(
                confirmValueChange = { value ->
                    if (value == SwipeToDismissBoxValue.EndToStart) {
                        onRemove(item)
                        true
                    } else false
                }
            )
            SwipeToDismissBox(
                state = dismissState,
                backgroundContent = {},
            ) {
                ListItem(headlineContent = { Text(item) })
            }
        }
    }
}
```

동작은 하지만 곧 문제가 보인다.

- `items`에 `key`가 없어서 항목을 지우면 **아래 행이 지워진 행의 스와이프 상태를 물려받는다.** 행이 반쯤 밀려난 채로 올라오는 현상이 생긴다.
- 스와이프 중 배경이 비어 있어서 무엇을 하는 동작인지 알 수 없다.
- 실수로 지워도 되돌릴 방법이 없다.
- 순서를 바꿀 수 없고, 삭제가 화면에서만 일어나는지 저장소에서도 일어나는지 불분명하다.
- 제스처 외에는 지울 방법이 없다.

이후 챕터는 이 기본형을 보완해 나간다.

<br>

# 4. 상태 설계: 진실의 원천은 정렬된 리스트 하나

## 4-1. 두 개의 리스트를 두면 안 되는 이유

```kotlin
// 안티패턴
data class State(
    val allItems: List<Todo>,          // 원본
    val visibleItems: List<Todo>,      // 삭제된 것을 걸러낸 표시용
    val deletedIds: Set<Long>,         // 삭제 대기 중
    val orderedIds: List<Long>,        // 정렬 순서는 따로
)
```

- 원본, 표시용, 삭제 집합, 순서가 서로 어긋난다. (삭제했는데 순서 목록에는 남아 있는 식)
- 인덱스로 항목을 가리키면 삭제/이동이 일어나는 순간 다른 항목을 가리키게 된다.

## 4-2. 규칙

| 규칙 | 이유 |
| --- | --- |
| 항목은 **id**로 식별한다 (인덱스로 식별하지 않는다) | 삭제/이동 후에도 같은 항목을 가리킨다 |
| 순서는 항목 안의 **`position`** 으로 표현한다 | 순서를 별도 리스트로 들면 동기화가 깨진다 |
| 화면이 읽는 리스트는 `state.items` **하나** | 표시용 사본을 만들지 않는다 |
| `LazyColumn`의 `key`는 항상 `id` | 제스처 상태가 항목을 따라다닌다 |

## 4-3. 원천은 일시적으로 바뀐다

| 시점 | 리스트의 원천 |
| --- | --- |
| 평상시 | DB (`Flow`가 정렬된 리스트를 내려줌) |
| **드래그 중** | ViewModel의 로컬 리스트 (DB 갱신은 무시) |
| 드래그 종료 후 | 다시 DB. 저장이 끝나면 다시 동기화 |

드래그 중에도 DB `Flow`를 그대로 반영하면 다른 쓰기가 끼어들 때 리스트가 순간적으로 원래 순서로 튀어 보인다. 9장에서 자세히 다룬다.

## 4-4. 모델

```kotlin
data class Todo(
    val id: Long,
    val title: String,
    val position: Int,
)

fun <T> List<T>.moved(from: Int, to: Int): List<T> =
    toMutableList().apply { add(to, removeAt(from)) }
```

`moved()`는 외부 의존이 없는 순수 함수라서 단위 테스트가 쉽다. (14장)

<br>

# 5. 스와이프 삭제: SwipeToDismissBox

## 5-1. 기본 컴포넌트

```kotlin
@Composable
fun SwipeToDeleteBox(
    onDelete: () -> Unit,
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    content: @Composable () -> Unit,
) {
    val haptic = LocalHapticFeedback.current

    val dismissState = rememberSwipeToDismissBoxState(
        positionalThreshold = { totalDistance -> totalDistance * 0.4f },   // 폭의 40%를 넘기면 삭제
        confirmValueChange = { value ->
            if (value == SwipeToDismissBoxValue.EndToStart) {
                onDelete()
                true
            } else {
                false
            }
        },
    )

    // 임계점을 넘는 순간 햅틱
    LaunchedEffect(dismissState.targetValue) {
        if (dismissState.targetValue == SwipeToDismissBoxValue.EndToStart) {
            haptic.performHapticFeedback(HapticFeedbackType.LongPress)
        }
    }

    SwipeToDismissBox(
        state = dismissState,
        modifier = modifier,
        enableDismissFromStartToEnd = false,       // 오른쪽으로 밀기는 사용하지 않음
        enableDismissFromEndToStart = enabled,     // 왼쪽으로 밀기 = 삭제
        backgroundContent = { DeleteBackground(dismissState) },
        content = { content() },
    )
}
```

`SwipeToDismissBox`의 매개변수와 `rememberSwipeToDismissBoxState`의 시그니처는 Material3 버전에 따라 조금씩 다르다. (`SwipeToDismiss`는 deprecated 되었다.) 사용 중인 버전의 문서를 확인한다.

## 5-2. 스와이프 배경

```kotlin
@Composable
private fun DeleteBackground(state: SwipeToDismissBoxState) {
    val direction = state.dismissDirection
    val armed = state.targetValue == SwipeToDismissBoxValue.EndToStart   // 임계점을 넘음

    val color by animateColorAsState(
        targetValue = when {
            direction != SwipeToDismissBoxValue.EndToStart -> Color.Transparent
            armed -> MaterialTheme.colorScheme.errorContainer
            else -> MaterialTheme.colorScheme.surfaceVariant
        },
        label = "swipeBackground",
    )

    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(color)
            .padding(horizontal = 20.dp),
        contentAlignment = Alignment.CenterEnd,
    ) {
        if (direction == SwipeToDismissBoxValue.EndToStart) {
            Icon(
                imageVector = Icons.Default.Delete,
                contentDescription = null,   // 접근성 설명은 행의 customActions로 제공 (12장)
                tint = MaterialTheme.colorScheme.onErrorContainer,
            )
        }
    }
}
```

임계점을 넘기 전에는 중립색, 넘으면 위험색으로 바뀌어서 "여기서 손을 떼면 삭제된다"는 신호를 준다.

## 5-3. content는 불투명해야 한다

`SwipeToDismissBox`의 배경은 content **뒤에** 깔린다. content의 배경이 투명하면 밀기 전부터 빨간 배경이 비쳐 보인다. 행은 `Surface`나 배경색이 있는 컨테이너로 감싼다.

## 5-4. confirmValueChange의 반환값

| 반환값 | 의미 | 용도 |
| --- | --- | --- |
| `true` | 삭제 방향으로 밀려난 상태를 확정 | 곧바로 삭제 (Undo 방식) |
| `false` | 원위치로 되돌림 | 삭제 확인 다이얼로그를 띄우고 사용자가 확정하면 삭제 (6장) |

`true`를 반환했다면 **데이터에서 반드시 항목을 지워야 한다.** 지우지 않으면 행이 밀려난 채 빈 공간으로 남는다.

## 5-5. 삭제 처리는 id 기준으로 멱등하게

`confirmValueChange`는 제스처 상태에 따라 호출 시점이 달라질 수 있고 사이드 이펙트를 넣기에 이상적인 위치는 아니다. 삭제를 요청하는 Intent는 **id로 항목을 찾고, 이미 없으면 무시**하게 만들어 중복 호출이 와도 한 번만 처리되도록 한다. (13장)

## 5-6. 방향별 동작

| 방향 | 일반적인 용도 |
| --- | --- |
| `EndToStart` (LTR에서 왼쪽으로 밀기) | 삭제 |
| `StartToEnd` (LTR에서 오른쪽으로 밀기) | 보관/완료 등 보조 동작 |

방향은 `Start`/`End` 기준이라 RTL 로캘에서는 자동으로 반대가 된다. 좌우를 직접 가정하지 않는다.

<br>

# 6. 삭제 취소(Undo)와 삭제 확인

## 6-1. 어느 쪽을 쓸 것인가

| 방식 | 동작 | 적합한 경우 |
| --- | --- | --- |
| **Undo** (즉시 삭제 + 스낵바) | 바로 지우고 "실행 취소"를 몇 초 제공 | 되살릴 수 있는 삭제 (로컬 DB, 휴지통 개념) |
| **확인 다이얼로그** | 삭제 전에 한 번 더 묻기 | 되돌릴 수 없는 삭제 (서버 영구 삭제, 결제 관련) |

둘 다 쓰면 번거로우므로 하나만 고른다. 일반적으로 Undo가 사용자 경험이 더 좋다.

## 6-2. Undo의 구조

```text
스와이프 -> Delete(id) -> DB에서 삭제 -> Effect(ShowUndo(todo))
   -> 스낵바 "실행 취소" 클릭 -> Intent(UndoDelete(todo)) -> 같은 id, 같은 position으로 다시 저장
```

복원은 **삭제한 항목 전체(`Todo`)** 를 Effect에 담아 전달하고, 그 값을 그대로 다시 저장한다. `position`을 보존하면 목록의 **원래 자리**로 돌아간다.

## 6-3. Undo는 항목을 직접 들고 있어야 한다

```kotlin
// 안티패턴: ViewModel에 "마지막으로 삭제한 항목" 하나만 저장
private var lastDeleted: Todo? = null
```

연속으로 두 개를 지우면 첫 번째 스낵바의 "실행 취소"가 두 번째 항목을 복원한다. Effect와 Intent에 **그 삭제에 해당하는 항목**을 직접 담아서(`ShowUndo(todo)` → `UndoDelete(todo)`) 상태를 갖지 않게 한다.

## 6-4. 스낵바 처리

```kotlin
LaunchedEffect(Unit) {
    viewModel.effect.collect { effect ->
        when (effect) {
            is TodoEffect.ShowUndo -> launch {
                // 이전 스낵바가 떠 있으면 교체. 각 스낵바는 자기 항목만 복원한다
                snackbarHostState.currentSnackbarData?.dismiss()
                val result = snackbarHostState.showSnackbar(
                    message = context.getString(R.string.todo_deleted, effect.todo.title),
                    actionLabel = context.getString(R.string.action_undo),
                    duration = SnackbarDuration.Short,
                )
                if (result == SnackbarResult.ActionPerformed) {
                    viewModel.onIntent(TodoIntent.UndoDelete(effect.todo))
                }
            }
            is TodoEffect.ShowError ->
                snackbarHostState.showSnackbar(context.getString(effect.messageRes))
        }
    }
}
```

`collect` 안에서 `showSnackbar`를 직접 호출하면 스낵바가 닫힐 때까지 다음 Effect를 받지 못한다. `launch`로 분리해서 새 삭제가 오면 이전 스낵바를 닫고 새로 띄운다.

## 6-5. 확인 다이얼로그 방식

`confirmValueChange`에서 `false`를 반환하면 행이 원위치로 돌아온다. 그 사이 삭제를 요청하는 Intent만 보내고, 다이얼로그에서 확정하면 실제로 삭제한다.

```kotlin
confirmValueChange = { value ->
    if (value == SwipeToDismissBoxValue.EndToStart) onRequestDelete()   // 다이얼로그 표시
    false                                                                // 행은 항상 원위치
}
```

## 6-6. Undo로 복원된 행이 밀려난 상태로 보일 때

항목이 삭제된 뒤 같은 `key`로 다시 나타날 때 스와이프 상태가 남아 있으면 복원된 행이 밀려난 채 보일 수 있다. 이 경우 행이 나타날 때 상태를 초기화한다.

```kotlin
LaunchedEffect(Unit) { dismissState.snapTo(SwipeToDismissBoxValue.Settled) }
```

버전에 따라 `reset()`이 제공되기도 한다.

<br>

# 7. 드래그 정렬: 핸들과 라이브러리

## 7-1. 라이브러리

```kotlin
implementation("sh.calvin.reorderable:reorderable:<최신 버전>")
```

예전의 `org.burnoutcrew.composereorderable`은 더 이상 활발히 유지보수되지 않아서, 이 문서는 `sh.calvin.reorderable`을 기준으로 한다. API가 버전마다 달라질 수 있으니 사용하는 버전의 README를 확인한다.

## 7-2. 기본 사용법

```kotlin
val lazyListState = rememberLazyListState()

val reorderableState = rememberReorderableLazyListState(lazyListState) { from, to ->
    // 항목의 key(=id)로 위치를 찾는다. 인덱스를 그대로 쓰지 않는다
    viewModel.onIntent(TodoIntent.Move(fromId = from.key as Long, toId = to.key as Long))
}

LazyColumn(state = lazyListState) {
    items(state.items, key = { it.id }) { todo ->
        ReorderableItem(reorderableState, key = todo.id) { isDragging ->
            TodoRow(
                todo = todo,
                isDragging = isDragging,
                dragHandle = Modifier.draggableHandle(
                    onDragStopped = { viewModel.onIntent(TodoIntent.DragFinished) },
                ),
            )
        }
    }
}
```

세 가지가 핵심이다.

1. **`onMove` 콜백은 "이동했다"만 알린다.** 리스트를 어떻게 바꿀지는 ViewModel이 결정한다.
2. **`draggableHandle()`** 은 `ReorderableItem` 안에서만 쓸 수 있고, 이 modifier가 붙은 요소에서만 드래그가 시작된다.
3. **`onDragStopped`** 에서 저장을 트리거한다. 드래그 중 이동마다 저장하지 않는다. (9장)

## 7-3. 인덱스가 아니라 key로 위치를 찾는다

`from.index`, `to.index`는 **`LazyColumn` 전체의 인덱스**다. 리스트 앞에 헤더 `item { }`이 있으면 데이터 리스트의 인덱스와 어긋난다. 항목의 `key`(id)로 데이터 리스트에서 위치를 찾으면 헤더, 구분선, 광고 같은 다른 아이템이 섞여 있어도 안전하다.

## 7-4. 핸들 vs 롱프레스

| 방식 | modifier | 특징 |
| --- | --- | --- |
| 핸들 (권장) | `Modifier.draggableHandle()` | 핸들 아이콘에서만 드래그 시작. 스와이프/스크롤과 충돌하지 않고 발견하기 쉬움 |
| 롱프레스 | `Modifier.longPressDraggableHandle()` | 행 어디든 길게 눌러 드래그. 깔끔하지만 발견하기 어렵고 스와이프와 헷갈림 |

스와이프 삭제를 함께 쓴다면 핸들 방식을 쓴다. (10장)

## 7-5. 라이브러리를 쓰지 않고 직접 구현하려면

직접 구현은 대략 이런 요소를 모두 만들어야 한다.

```text
1. 롱프레스/드래그 제스처 감지 (detectDragGesturesAfterLongPress)
2. 드래그 중인 항목의 오프셋 추적 (손가락 이동량 누적)
3. LazyListState.layoutInfo로 이웃 항목의 위치를 읽고, 중심이 겹치면 자리 바꿈
4. 화면 가장자리에서 자동 스크롤 (animateScrollBy)
5. 드래그 중 항목을 위에 그리기 (zIndex, graphicsLayer)
6. 자리 바꿈 시 나머지 항목의 이동 애니메이션
```

자동 스크롤과 자리 바꿈 판정이 특히 까다롭기 때문에 정렬이 핵심 기능이 아니라면 라이브러리를 쓰는 편이 안전하다.

<br>

# 8. 정렬 순서 저장: position 설계

## 8-1. 순서를 어떻게 저장할 것인가

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| **정수 인덱스** (0, 1, 2, ...) | 단순하고 정렬 쿼리가 쉽다 | 이동할 때 영향받는 행을 모두 갱신해야 한다 |
| 간격 있는 정수 (1000, 2000, ...) | 이동 시 대부분 1행만 갱신 | 간격이 소진되면 재정렬이 필요 |
| 소수(Double) / LexoRank 문자열 | 이동 시 1행 갱신, 서버 동기화에 유리 | 정밀도 한계, 주기적 재균형이 필요 |

수백 건 이하의 목록이라면 **정수 인덱스를 쓰고 드래그가 끝날 때 전체를 한 트랜잭션으로 재할당**하는 방식이 가장 단순하고 안전하다. 수천 건 이상이거나 서버와 순서를 동기화해야 한다면 간격 방식이나 LexoRank를 고려한다.

## 8-2. Room 모델

```kotlin
@Entity(tableName = "todos")
data class TodoEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val title: String,
    val position: Int,
)

@Dao
abstract class TodoDao {

    // position이 같은 행이 생겨도 항상 같은 순서가 되도록 id를 보조 정렬 키로 둔다
    @Query("SELECT * FROM todos ORDER BY position ASC, id ASC")
    abstract fun observeAll(): Flow<List<TodoEntity>>

    @Query("SELECT * FROM todos ORDER BY position ASC, id ASC")
    abstract suspend fun getAll(): List<TodoEntity>

    @Query("SELECT MAX(position) FROM todos")
    abstract suspend fun maxPosition(): Int?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    abstract suspend fun insert(entity: TodoEntity): Long

    @Query("DELETE FROM todos WHERE id = :id")
    abstract suspend fun deleteById(id: Long)

    @Query("UPDATE todos SET position = :position WHERE id = :id")
    abstract suspend fun updatePosition(id: Long, position: Int)

    /** 드래그가 끝난 순서대로 0..n-1을 다시 부여. 한 트랜잭션이라 중간 상태가 보이지 않는다 */
    @Transaction
    open suspend fun saveOrder(orderedIds: List<Long>) {
        orderedIds.forEachIndexed { index, id -> updatePosition(id, index) }
    }
}
```

`@Transaction`을 쓰는 메서드는 본문이 있어야 하므로 DAO를 `interface`가 아니라 `abstract class`로 둔다.

## 8-3. Repository

```kotlin
interface TodoRepository {
    fun observe(): Flow<List<Todo>>
    suspend fun snapshot(): List<Todo>
    suspend fun add(title: String)
    suspend fun delete(todo: Todo)
    suspend fun restore(todo: Todo)              // Undo: 같은 id, 같은 position으로 복원
    suspend fun saveOrder(orderedIds: List<Long>)
}

@Singleton
class RoomTodoRepository @Inject constructor(
    private val dao: TodoDao,
) : TodoRepository {

    override fun observe(): Flow<List<Todo>> =
        dao.observeAll().map { list -> list.map { it.toDomain() } }

    override suspend fun snapshot(): List<Todo> = dao.getAll().map { it.toDomain() }

    override suspend fun add(title: String) {
        val next = (dao.maxPosition() ?: -1) + 1
        dao.insert(TodoEntity(title = title, position = next))
    }

    override suspend fun delete(todo: Todo) = dao.deleteById(todo.id)

    override suspend fun restore(todo: Todo) {
        dao.insert(todo.toEntity())   // REPLACE: 삭제 전과 같은 id와 position으로 되돌아간다
    }

    override suspend fun saveOrder(orderedIds: List<Long>) = dao.saveOrder(orderedIds)
}

private fun TodoEntity.toDomain() = Todo(id = id, title = title, position = position)
private fun Todo.toEntity() = TodoEntity(id = id, title = title, position = position)
```

삭제하면 `position`에 빈 구멍이 생기지만 정렬에는 문제가 없고, 다음 드래그 저장 때 0..n-1로 다시 정리된다. Undo는 `position`을 보존한 채 복원하므로 원래 자리로 돌아간다.

## 8-4. 서버와 순서를 동기화한다면

| 항목 | 처리 |
| --- | --- |
| 낙관적 업데이트 | 화면과 로컬 DB에 먼저 반영하고 서버에 전송 |
| 전송 단위 | 이동한 항목 하나가 아니라 **최종 id 순서 목록** 전체를 보내면 서버가 판단하기 쉽다 |
| 실패 | 로컬 순서를 서버의 마지막 확정 순서로 되돌리고 사용자에게 알림 |
| 충돌 | 여러 기기에서 동시에 바꾸면 마지막 쓰기 우선 또는 서버의 순서 키(LexoRank)로 해결 |

## 8-5. Paging과는 함께 쓰기 어렵다

Paging 3로 불러온 목록은 전체 순서를 클라이언트가 알지 못하므로 드래그 정렬과 맞지 않는다. 정렬이 필요한 목록은 전체를 로드할 수 있는 규모로 두거나, 정렬 전용 화면(전체 로드)을 따로 둔다.

<br>

# 9. 드래그 중 상태와 저장 시점

## 9-1. 세 단계

| 단계 | 일어나는 일 | 규칙 |
| --- | --- | --- |
| 시작 | 핸들을 잡고 움직이기 시작 | 드래그 중임을 표시하고, 시작 직전 순서를 기억한다 |
| 이동 | 이웃과 자리가 바뀔 때마다 `Move` | **메모리의 리스트만** 바꾼다. DB에 쓰지 않는다 |
| 종료 | 손을 뗀다 (`onDragStopped`) | 순서가 **바뀌었을 때만** 한 번 저장한다 |

## 9-2. 왜 이동마다 저장하지 않는가

- 한 번 드래그에 자리 바꿈이 수십 번 일어날 수 있고, 그때마다 트랜잭션을 돌리면 느리다.
- 저장이 끝나 `Flow`가 다시 방출되면 그 시점의 DB 순서로 화면이 덮여서 드래그 중인 항목이 튄다.

## 9-3. 드래그 중에는 DB 갱신을 무시한다

```kotlin
repository.observe().collect { items ->
    if (!isDragging) _state.update { it.copy(items = items, isLoading = false) }
}
```

드래그 중에 다른 곳에서 데이터가 바뀌어 `Flow`가 방출되더라도 화면은 로컬 순서를 유지한다. 드래그가 끝나면 저장소의 최신 상태로 한 번 다시 맞춘다.

## 9-4. 종료 시 동기화

```kotlin
val result = runCatching { repository.saveOrder(ids) }
isDragging = false
_state.update { it.copy(items = repository.snapshot()) }   // 성공: 같은 순서 / 실패: 원래 순서로 복구
```

저장이 성공해도 실패해도 마지막에 저장소에서 다시 읽는다. 성공하면 로컬과 같은 순서라 화면이 변하지 않고, 실패하면 저장소의 원래 순서로 돌아간다. 드래그 중에 무시했던 다른 변경도 이 시점에 반영된다.

## 9-5. 순서가 바뀌지 않았다면 저장하지 않는다

핸들을 눌렀다가 떼기만 했거나, 항목을 옮겼다가 원래 자리로 돌려놓은 경우에는 저장할 필요가 없다. 드래그를 시작할 때의 id 순서를 기억해 두고 종료 시점과 같으면 저장을 건너뛴다.

<br>

# 10. 스와이프 + 드래그 함께 쓰기

## 10-1. 제스처 충돌

| 제스처 | 방향 | 시작 영역 |
| --- | --- | --- |
| 스와이프 삭제 | 가로 | 행 전체 |
| 드래그 정렬 | 세로 | **핸들(아이콘)만** |
| 리스트 스크롤 | 세로 | 핸들 이외의 영역 |

드래그를 핸들로만 시작하게 하면 행 전체의 가로 스와이프, 세로 스크롤과 영역이 겹치지 않는다. 행 전체를 롱프레스로 드래그하게 하면 "길게 누르고 밀기"와 "스와이프"를 사용자가 구분하기 어렵다.

## 10-2. 규칙

- **드래그 중에는 스와이프를 끈다.** 드래그하다가 가로로 조금만 흔들려도 삭제되는 사고를 막는다.
- 스와이프 중인 행의 핸들은 그대로 두되, 핸들 영역에서 드래그가 시작되면 드래그가 우선한다.
- 행 안의 다른 클릭 가능한 요소(체크박스 등)는 스와이프 영역과 겹치지 않게 한다.

## 10-3. 화면 전체

```kotlin
@Composable
fun TodoListScreen(viewModel: TodoListViewModel = hiltViewModel()) {
    val context = LocalContext.current
    val state by viewModel.state.collectAsStateWithLifecycle()
    val snackbarHostState = remember { SnackbarHostState() }
    val haptic = LocalHapticFeedback.current

    val lazyListState = rememberLazyListState()
    val reorderableState = rememberReorderableLazyListState(lazyListState) { from, to ->
        viewModel.onIntent(TodoIntent.Move(fromId = from.key as Long, toId = to.key as Long))
    }

    LaunchedEffect(Unit) {
        viewModel.effect.collect { effect ->
            when (effect) {
                is TodoEffect.ShowUndo -> launch {
                    snackbarHostState.currentSnackbarData?.dismiss()
                    val result = snackbarHostState.showSnackbar(
                        message = context.getString(R.string.todo_deleted, effect.todo.title),
                        actionLabel = context.getString(R.string.action_undo),
                        duration = SnackbarDuration.Short,
                    )
                    if (result == SnackbarResult.ActionPerformed) {
                        viewModel.onIntent(TodoIntent.UndoDelete(effect.todo))
                    }
                }
                is TodoEffect.ShowError ->
                    snackbarHostState.showSnackbar(context.getString(effect.messageRes))
            }
        }
    }

    Scaffold(snackbarHost = { SnackbarHost(snackbarHostState) }) { padding ->
        when {
            state.isLoading -> Unit
            state.items.isEmpty() -> EmptyTodoMessage(Modifier.padding(padding))
            else -> LazyColumn(
                state = lazyListState,
                modifier = Modifier.padding(padding).fillMaxSize(),
            ) {
                items(state.items, key = { it.id }) { todo ->
                    ReorderableItem(reorderableState, key = todo.id) { isDragging ->
                        TodoItem(
                            todo = todo,
                            isDragging = isDragging,
                            onDelete = { viewModel.onIntent(TodoIntent.Delete(todo.id)) },
                            onMoveUp = { viewModel.onIntent(TodoIntent.MoveBy(todo.id, -1)) },
                            onMoveDown = { viewModel.onIntent(TodoIntent.MoveBy(todo.id, +1)) },
                            dragHandle = Modifier.draggableHandle(
                                onDragStarted = { haptic.performHapticFeedback(HapticFeedbackType.LongPress) },
                                onDragStopped = { viewModel.onIntent(TodoIntent.DragFinished) },
                            ),
                        )
                    }
                }
            }
        }
    }
}
```

## 10-4. 항목 행

```kotlin
@Composable
private fun TodoItem(
    todo: Todo,
    isDragging: Boolean,
    onDelete: () -> Unit,
    onMoveUp: () -> Unit,
    onMoveDown: () -> Unit,
    dragHandle: Modifier,
) {
    val deleteLabel = stringResource(R.string.action_delete)
    val upLabel = stringResource(R.string.action_move_up)
    val downLabel = stringResource(R.string.action_move_down)

    val elevation by animateDpAsState(if (isDragging) 8.dp else 0.dp, label = "dragElevation")

    SwipeToDeleteBox(
        onDelete = onDelete,
        enabled = !isDragging,   // 드래그 중에는 스와이프 비활성
    ) {
        Surface(                  // 불투명한 배경: 스와이프 배경이 비쳐 보이지 않게
            shadowElevation = elevation,
            modifier = Modifier.semantics {
                customActions = listOf(
                    CustomAccessibilityAction(deleteLabel) { onDelete(); true },
                    CustomAccessibilityAction(upLabel) { onMoveUp(); true },
                    CustomAccessibilityAction(downLabel) { onMoveDown(); true },
                )
            },
        ) {
            Row(
                modifier = Modifier.fillMaxWidth().padding(start = 16.dp),
                verticalAlignment = Alignment.CenterVertically,
            ) {
                Text(todo.title, modifier = Modifier.weight(1f))
                Icon(
                    painter = painterResource(R.drawable.ic_drag_handle),
                    contentDescription = stringResource(R.string.drag_to_reorder),
                    modifier = dragHandle.size(48.dp).padding(12.dp),   // 터치 영역 48dp
                )
            }
        }
    }
}
```

드래그 핸들 아이콘은 `material-icons-extended`의 `DragHandle`을 쓸 수도 있지만 의존성이 크므로 벡터 리소스(`ic_drag_handle`)를 직접 추가하는 방법이 가볍다.

## 10-5. 편집 모드로 분리하는 방법

제스처 충돌이 신경 쓰이면 "편집" 버튼을 눌러야 핸들이 나타나고 그동안은 스와이프를 끄는 방식도 있다. 이 경우 `state.isEditMode`를 두고 `SwipeToDeleteBox(enabled = !isEditMode && !isDragging)`, 핸들은 `isEditMode`일 때만 표시한다. 정렬을 자주 쓰지 않는 목록이라면 평소 화면이 단순해지는 장점이 있다.

<br>

# 11. 애니메이션과 햅틱

## 11-1. 항목 추가/삭제/이동 애니메이션

`LazyColumn`에서 항목이 사라지거나 자리가 바뀔 때 다른 항목이 부드럽게 이동하게 하려면 `Modifier.animateItem()`을 쓴다. Reorderable 라이브러리의 `ReorderableItem`은 이를 기본으로 적용하는 옵션을 제공하는 경우가 많으므로, 중복 적용하지 않고 사용 중인 버전에서 어떻게 처리하는지 확인한다.

`animateItem()`은 Compose Foundation 1.7 이상에서 제공되고, 이전에는 `animateItemPlacement()`(실험적)였다. 이 modifier가 동작하려면 반드시 `LazyColumn`의 `key`가 있어야 한다.

## 11-2. 드래그 중인 항목 강조

| 효과 | 구현 |
| --- | --- |
| 그림자 | `animateDpAsState`로 `shadowElevation` 상승 (10-4) |
| 살짝 확대 | `graphicsLayer { scaleX = 1.02f; scaleY = 1.02f }` (드래그 중일 때) |
| 반투명 | 배경색의 알파를 조정 |

## 11-3. 햅틱

| 시점 | 피드백 |
| --- | --- |
| 스와이프가 삭제 임계점을 넘을 때 | `HapticFeedbackType.LongPress` (5-1) |
| 드래그를 시작할 때 | `HapticFeedbackType.LongPress` (10-3) |

`HapticFeedbackType`의 종류는 Compose 버전에 따라 추가되므로 더 세밀한 타입(`GestureThresholdActivate` 등)은 사용 중인 버전에서 지원하는지 확인한다.

## 11-4. 스와이프 후 사라지는 속도

삭제 후 `LazyColumn`의 이동 애니메이션이 너무 길면 연속 삭제할 때 답답하게 느껴진다. 기본 애니메이션 스펙을 그대로 두는 것을 권장하고, 바꿔야 한다면 짧은 `tween`을 쓴다.

<br>

# 12. 접근성: 제스처의 대안

스와이프와 드래그는 TalkBack 같은 스크린 리더 사용자, 스위치 접근 사용자에게 사실상 사용할 수 없는 제스처다. 같은 기능을 **제스처 없이도** 쓸 수 있어야 한다.

| 제스처 | 대안 |
| --- | --- |
| 스와이프로 삭제 | `customActions`의 "삭제" 동작, 또는 행의 더보기 메뉴/롱프레스 메뉴 |
| 드래그로 순서 변경 | `customActions`의 "위로 이동" / "아래로 이동", 또는 정렬 화면의 위/아래 버튼 |

```kotlin
Modifier.semantics {
    customActions = listOf(
        CustomAccessibilityAction(deleteLabel) { onDelete(); true },
        CustomAccessibilityAction(upLabel) { onMoveUp(); true },
        CustomAccessibilityAction(downLabel) { onMoveDown(); true },
    )
}
```

접근성 레이블은 `stringResource`로 가져와서 언어를 바꿔도 따라오게 한다.

## 12-1. 확인할 항목

- TalkBack을 켜고 행에 포커스하면 "동작 사용 가능"이 안내되고, 동작 목록에 삭제/위로/아래로가 나온다.
- 드래그 핸들의 터치 영역이 48dp 이상이고 `contentDescription`이 있다.
- 첫 번째 항목의 "위로 이동", 마지막 항목의 "아래로 이동"은 동작해도 아무 일이 일어나지 않거나 표시하지 않는다. (13장 `MoveBy`는 범위를 벗어나면 무시한다.)
- 삭제 직후 스낵바의 "실행 취소"도 스크린 리더로 접근 가능하다.

<br>

# 13. MVI에서의 상태 관리

## 13-1. 무엇을 어디에 두는가

| 종류 | 위치 | 이유 |
| --- | --- | --- |
| 정렬된 항목 리스트 | `UiState.items` | 화면이 읽는 유일한 리스트 |
| 드래그 중 여부, 드래그 시작 전 순서 | ViewModel 내부 필드 | 화면이 알 필요 없는 제어용 값 |
| 삭제 취소 스낵바 표시 | `Effect` (`ShowUndo(todo)`) | 1회성 이벤트 |
| 삭제 / 복원 / 이동 / 드래그 종료 | `Intent` | 사용자 입력 |
| 각 행의 스와이프 위치, 드래그 오프셋 | Compose 내부 상태 | 제스처 중의 일시적 값. ViewModel에 올리지 않는다 |

## 13-2. 계약

```kotlin
data class TodoState(
    val items: List<Todo> = emptyList(),
    val isLoading: Boolean = true,
)

sealed interface TodoIntent {
    data class Delete(val id: Long) : TodoIntent
    data class UndoDelete(val todo: Todo) : TodoIntent
    data class Move(val fromId: Long, val toId: Long) : TodoIntent   // 드래그 중 자리 바꿈 (메모리만)
    data object DragFinished : TodoIntent                            // 드래그 종료 (저장)
    data class MoveBy(val id: Long, val offset: Int) : TodoIntent    // 접근성: 위/아래로 한 칸
}

sealed interface TodoEffect {
    data class ShowUndo(val todo: Todo) : TodoEffect
    data class ShowError(@StringRes val messageRes: Int) : TodoEffect
}
```

## 13-3. ViewModel

```kotlin
@HiltViewModel
class TodoListViewModel @Inject constructor(
    private val repository: TodoRepository,
) : ViewModel() {

    private val _state = MutableStateFlow(TodoState())
    val state = _state.asStateFlow()

    private val _effect = Channel<TodoEffect>(Channel.BUFFERED)
    val effect = _effect.receiveAsFlow()

    private var isDragging = false
    private var orderBeforeDrag: List<Long>? = null

    init {
        viewModelScope.launch {
            repository.observe().collect { items ->
                // 드래그 중에는 로컬 순서를 유지한다
                if (!isDragging) _state.update { it.copy(items = items, isLoading = false) }
            }
        }
    }

    fun onIntent(intent: TodoIntent) {
        when (intent) {
            is TodoIntent.Delete -> delete(intent.id)
            is TodoIntent.UndoDelete -> viewModelScope.launch { repository.restore(intent.todo) }
            is TodoIntent.Move -> move(intent.fromId, intent.toId)
            TodoIntent.DragFinished -> finishDrag()
            is TodoIntent.MoveBy -> moveBy(intent.id, intent.offset)
        }
    }

    private fun delete(id: Long) {
        // 이미 지워졌다면(중복 호출) 무시한다
        val todo = _state.value.items.firstOrNull { it.id == id } ?: return
        viewModelScope.launch {
            try {
                repository.delete(todo)
                _effect.send(TodoEffect.ShowUndo(todo))
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                _effect.send(TodoEffect.ShowError(R.string.error_delete_failed))
            }
        }
    }

    private fun move(fromId: Long, toId: Long) {
        if (!isDragging) {
            isDragging = true
            orderBeforeDrag = _state.value.items.map { it.id }
        }
        _state.update { state ->
            val from = state.items.indexOfFirst { it.id == fromId }
            val to = state.items.indexOfFirst { it.id == toId }
            if (from < 0 || to < 0 || from == to) state
            else state.copy(items = state.items.moved(from, to))
        }
    }

    private fun finishDrag() {
        val ids = _state.value.items.map { it.id }
        val before = orderBeforeDrag

        viewModelScope.launch {
            // 순서가 바뀌지 않았다면 저장하지 않는다
            val result = if (before == null || before == ids) {
                Result.success(Unit)
            } else {
                runCatching { repository.saveOrder(ids) }
            }

            isDragging = false
            orderBeforeDrag = null
            // 성공: 같은 순서 / 실패: 원래 순서로 복구 / 드래그 중 무시했던 변경도 반영
            _state.update { it.copy(items = repository.snapshot()) }

            result.exceptionOrNull()?.let { error ->
                if (error is CancellationException) throw error
                _effect.send(TodoEffect.ShowError(R.string.error_reorder_failed))
            }
        }
    }

    /** 접근성 동작(위/아래로 이동). 한 칸 옮기고 바로 저장한다 */
    private fun moveBy(id: Long, offset: Int) {
        val items = _state.value.items
        val from = items.indexOfFirst { it.id == id }
        val to = from + offset
        if (from < 0 || to !in items.indices) return

        move(items[from].id, items[to].id)
        finishDrag()
    }
}
```

`finishDrag()`가 `isDragging`을 끄는 시점이 **저장이 끝난 뒤**라는 점이 중요하다. 저장 도중에 방출되는 `Flow`가 로컬 순서를 덮어쓰지 못하게 하기 위해서다.

<br>

# 14. 테스트

## 14-1. 순수 함수 테스트

```kotlin
class MovedTest {
    @Test fun 앞에서_뒤로_이동() =
        assertEquals(listOf("b", "c", "a"), listOf("a", "b", "c").moved(0, 2))

    @Test fun 뒤에서_앞으로_이동() =
        assertEquals(listOf("c", "a", "b"), listOf("a", "b", "c").moved(2, 0))

    @Test fun 같은_위치면_그대로() =
        assertEquals(listOf("a", "b", "c"), listOf("a", "b", "c").moved(1, 1))

    @Test fun 인접한_두_항목_교환() =
        assertEquals(listOf("b", "a", "c"), listOf("a", "b", "c").moved(0, 1))
}
```

## 14-2. ViewModel: Fake로 시나리오 검증

```kotlin
class FakeTodoRepository(initial: List<Todo>) : TodoRepository {

    private val items = MutableStateFlow(initial.sortedBy { it.position })
    var saveOrderCalls = 0
    var failSaveOrder = false

    /** 저장소 외부에서 데이터가 바뀌는 상황을 흉내 */
    fun emit(list: List<Todo>) { items.value = list }

    override fun observe(): Flow<List<Todo>> = items
    override suspend fun snapshot(): List<Todo> = items.value

    override suspend fun add(title: String) {
        val next = (items.value.maxOfOrNull { it.position } ?: -1) + 1
        items.value = items.value + Todo(id = next + 100L, title = title, position = next)
    }

    override suspend fun delete(todo: Todo) {
        items.value = items.value.filterNot { it.id == todo.id }
    }

    override suspend fun restore(todo: Todo) {
        items.value = (items.value + todo).sortedWith(compareBy({ it.position }, { it.id }))
    }

    override suspend fun saveOrder(orderedIds: List<Long>) {
        saveOrderCalls++
        if (failSaveOrder) error("저장 실패")
        val byId = items.value.associateBy { it.id }
        items.value = orderedIds.mapIndexed { index, id -> byId.getValue(id).copy(position = index) }
    }
}

private val sample = listOf(
    Todo(1, "A", 0), Todo(2, "B", 1), Todo(3, "C", 2),
)
```

```kotlin
@Test
fun 삭제하면_목록에서_사라지고_Undo_Effect가_나간다() = runTest {
    val vm = TodoListViewModel(FakeTodoRepository(sample))

    vm.onIntent(TodoIntent.Delete(2))

    assertEquals(listOf(1L, 3L), vm.state.value.items.map { it.id })
    assertEquals(TodoEffect.ShowUndo(sample[1]), vm.effect.first())
}

@Test
fun Undo하면_원래_위치로_복원된다() = runTest {
    val vm = TodoListViewModel(FakeTodoRepository(sample))
    vm.onIntent(TodoIntent.Delete(2))

    vm.onIntent(TodoIntent.UndoDelete(sample[1]))

    assertEquals(listOf(1L, 2L, 3L), vm.state.value.items.map { it.id })
}

@Test
fun 같은_삭제가_두_번_들어와도_한_번만_처리된다() = runTest {
    val vm = TodoListViewModel(FakeTodoRepository(sample))

    vm.onIntent(TodoIntent.Delete(2))
    vm.onIntent(TodoIntent.Delete(2))

    assertEquals(TodoEffect.ShowUndo(sample[1]), vm.effect.first())
    assertEquals(2, vm.state.value.items.size)
}

@Test
fun 드래그_중_이동은_저장하지_않고_종료할_때_한_번_저장한다() = runTest {
    val repo = FakeTodoRepository(sample)
    val vm = TodoListViewModel(repo)

    vm.onIntent(TodoIntent.Move(fromId = 1, toId = 3))
    assertEquals(listOf(2L, 3L, 1L), vm.state.value.items.map { it.id })
    assertEquals(0, repo.saveOrderCalls)                 // 아직 저장되지 않음

    vm.onIntent(TodoIntent.DragFinished)

    assertEquals(1, repo.saveOrderCalls)
    assertEquals(listOf(2L, 3L, 1L), repo.snapshot().map { it.id })
}

@Test
fun 드래그_중_저장소가_갱신되어도_화면_순서는_유지된다() = runTest {
    val repo = FakeTodoRepository(sample)
    val vm = TodoListViewModel(repo)
    vm.onIntent(TodoIntent.Move(fromId = 1, toId = 3))

    repo.emit(sample)                                    // 다른 곳에서 원래 순서로 방출

    assertEquals(listOf(2L, 3L, 1L), vm.state.value.items.map { it.id })
}

@Test
fun 순서가_바뀌지_않은_드래그는_저장하지_않는다() = runTest {
    val repo = FakeTodoRepository(sample)
    val vm = TodoListViewModel(repo)

    vm.onIntent(TodoIntent.Move(fromId = 1, toId = 2))   // A와 B 교환
    vm.onIntent(TodoIntent.Move(fromId = 1, toId = 2))   // 다시 원위치
    vm.onIntent(TodoIntent.DragFinished)

    assertEquals(0, repo.saveOrderCalls)
}

@Test
fun 저장에_실패하면_원래_순서로_복구하고_에러를_알린다() = runTest {
    val repo = FakeTodoRepository(sample).apply { failSaveOrder = true }
    val vm = TodoListViewModel(repo)
    vm.onIntent(TodoIntent.Move(fromId = 1, toId = 3))

    vm.onIntent(TodoIntent.DragFinished)

    assertEquals(listOf(1L, 2L, 3L), vm.state.value.items.map { it.id })
    assertEquals(TodoEffect.ShowError(R.string.error_reorder_failed), vm.effect.first())
}

@Test
fun 접근성_위로_이동은_한_칸_옮기고_바로_저장한다() = runTest {
    val repo = FakeTodoRepository(sample)
    val vm = TodoListViewModel(repo)

    vm.onIntent(TodoIntent.MoveBy(id = 2, offset = -1))

    assertEquals(listOf(2L, 1L, 3L), vm.state.value.items.map { it.id })
    assertEquals(1, repo.saveOrderCalls)
}

@Test
fun 첫_항목을_위로_이동해도_아무_일도_일어나지_않는다() = runTest {
    val repo = FakeTodoRepository(sample)
    val vm = TodoListViewModel(repo)

    vm.onIntent(TodoIntent.MoveBy(id = 1, offset = -1))

    assertEquals(listOf(1L, 2L, 3L), vm.state.value.items.map { it.id })
    assertEquals(0, repo.saveOrderCalls)
}
```

`viewModelScope`를 쓰므로 `Dispatchers.setMain(UnconfinedTestDispatcher())`를 테스트 규칙으로 설정한다.

## 14-3. DAO 테스트 (계측 / Robolectric)

인메모리 Room DB로 다음을 확인한다.

- `saveOrder` 후 `observeAll()`이 새 순서로 방출된다.
- 중간 항목을 삭제한 뒤 `restore`하면 원래 자리로 돌아간다.
- `position`이 같은 행이 있어도 `id`로 항상 같은 순서가 나온다.

## 14-4. UI 테스트

```kotlin
@get:Rule val composeRule = createComposeRule()

@Test
fun 왼쪽으로_충분히_밀면_삭제가_호출된다() {
    var deleted = false
    composeRule.setContent {
        SwipeToDeleteBox(onDelete = { deleted = true }, modifier = Modifier.testTag("row")) {
            Surface { Text("항목") }
        }
    }

    composeRule.onNodeWithTag("row").performTouchInput { swipeLeft() }
    composeRule.waitForIdle()

    assertTrue(deleted)
}

@Test
fun 임계점을_넘지_못하면_삭제되지_않는다() {
    var deleted = false
    composeRule.setContent {
        SwipeToDeleteBox(onDelete = { deleted = true }, modifier = Modifier.testTag("row")) {
            Surface { Text("항목") }
        }
    }

    composeRule.onNodeWithTag("row").performTouchInput {
        swipeLeft(startX = right, endX = right - width * 0.1f)   // 폭의 10%만 이동
    }
    composeRule.waitForIdle()

    assertFalse(deleted)
}

@Test
fun 행에_삭제_접근성_동작이_있다() {
    composeRule.setContent { /* TodoItem(...) */ }

    val actions = composeRule.onNodeWithTag("todo_1")
        .fetchSemanticsNode().config[SemanticsActions.CustomActions]

    assertTrue(actions.any { it.label == "삭제" })
}
```

드래그 제스처(`down` → `moveBy` → `up`)도 시뮬레이션할 수 있지만 타이밍에 민감해서 불안정할 수 있다. 순서 변경과 저장의 핵심 로직은 14-2의 ViewModel 테스트로 검증하고, UI 테스트는 핸들이 존재하는지, 스와이프가 삭제를 호출하는지까지만 확인하는 편이 안정적이다.

## 14-5. 수동 확인 체크리스트

- 임계점을 넘기기 전에 손을 떼면 행이 원위치로 돌아온다.
- 삭제하면 스낵바가 뜨고 "실행 취소"를 누르면 **원래 자리**로 복원된다.
- 연속으로 두 개를 삭제했을 때 첫 스낵바는 교체되고, "실행 취소"는 해당 항목만 복원한다.
- 드래그로 목록 맨 위/아래 끝까지 옮길 때 자동 스크롤이 되고, 놓으면 순서가 유지된다.
- 앱을 완전히 종료했다 켜도 순서가 유지된다.
- 삭제 후 재정렬해도 순서가 일관된다.
- 드래그 중에는 스와이프로 삭제되지 않는다.
- 빈 목록 화면이 표시된다.
- TalkBack에서 삭제/위로 이동/아래로 이동 동작을 쓸 수 있다.
- RTL 로캘에서 스와이프 방향이 반대로 동작하고 배경 아이콘 위치도 맞는다.
- 항목이 수백 개일 때 스크롤과 드래그가 부드럽다.

<br>

# 15. 흔한 실수

## 15-1. `LazyColumn`에 `key`를 주지 않음

스와이프/드래그 상태가 인덱스에 묶여서 항목을 지우면 아래 행이 지워진 행의 상태를 물려받는다. `items(list, key = { it.id })`는 필수다.

## 15-2. 인덱스로 항목을 식별

삭제나 이동이 일어나는 순간 인덱스가 다른 항목을 가리킨다. Intent에는 id를 담고 ViewModel이 id로 위치를 찾는다.

## 15-3. 스와이프 후 데이터를 지우지 않음

`confirmValueChange`에서 `true`를 반환하고 데이터에서 항목을 지우지 않으면 행이 밀려난 채 빈 공간으로 남는다.

## 15-4. `confirmValueChange`에서 직접 DB 작업

콜백은 제스처 시스템이 호출하는 곳이다. 코루틴이나 DB 호출을 직접 넣지 말고 Intent만 보낸다. 삭제 Intent는 id 기준으로 멱등하게 처리한다.

## 15-5. 삭제 취소(Undo) 없이 즉시 삭제

스와이프는 의도치 않게 일어나기 쉽다. Undo를 제공하거나 되돌릴 수 없는 삭제라면 확인 다이얼로그를 쓴다.

## 15-6. "마지막으로 삭제한 항목"만 저장해서 Undo

연속 삭제하면 첫 스낵바의 실행 취소가 두 번째 항목을 복원한다. 삭제 항목을 Effect와 Intent에 직접 담는다.

## 15-7. Undo 복원 시 맨 아래에 추가

복원할 때 `position`을 새로 부여하면 원래 자리로 돌아가지 않는다. 삭제한 `Todo`를 그대로 저장한다.

## 15-8. 드래그 중에도 DB `Flow`를 그대로 반영

다른 쓰기가 끼어들면 드래그 중인 항목이 원래 순서로 튄다. 드래그 중에는 로컬 리스트가 원천이고 DB 방출은 무시한다.

## 15-9. 이동할 때마다 DB에 저장

한 번 드래그에 수십 번 쓰기가 일어나 느려지고 중간 상태가 화면을 덮는다. 드래그가 끝났을 때 한 번만 저장한다.

## 15-10. 순서 저장 실패를 화면에 방치

저장이 실패했는데 화면은 새 순서로 남아 있으면 다음 실행 때 순서가 되돌아가서 혼란스럽다. 종료 시 저장소에서 다시 읽어 실제 상태에 맞추고 오류를 알린다.

## 15-11. 헤더가 있는 목록에서 `from.index`를 그대로 사용

`LazyColumn` 인덱스는 데이터 리스트의 인덱스와 다르다. 항목의 `key`로 위치를 찾는다.

## 15-12. 행 전체에 드래그와 스와이프를 동시에 연결

가로 스와이프, 세로 스크롤, 롱프레스 드래그가 서로 제스처를 뺏는다. 드래그는 핸들로만 시작하고 드래그 중에는 스와이프를 끈다.

## 15-13. 행의 content가 투명

스와이프 배경이 밀기 전부터 비쳐 보인다. 행을 `Surface`나 배경색이 있는 컨테이너로 감싼다.

## 15-14. 접근성 대안이 없음

스와이프와 드래그만 제공하면 스크린 리더 사용자는 삭제와 정렬을 할 수 없다. `customActions`로 삭제와 위/아래 이동을 제공한다.

## 15-15. 좌우를 직접 가정

RTL 로캘에서 스와이프 방향과 배경 아이콘 위치가 어긋난다. `StartToEnd` / `EndToStart`처럼 `Start`/`End` 기준을 쓰고 배경 정렬도 `CenterEnd`를 쓴다.

## 15-16. 정렬 순서를 별도 리스트로 관리

항목 리스트와 순서 리스트가 어긋난다. 순서는 항목 안의 `position`으로 표현하고 리스트는 하나만 둔다.

## 15-17. `position`이 같은 행의 순서가 불안정

정렬 쿼리에 보조 키가 없으면 같은 `position`의 행이 매번 다른 순서로 나올 수 있다. `ORDER BY position ASC, id ASC`로 고정한다.

## 15-18. Paging 목록에 드래그 정렬을 붙임

전체 순서를 알 수 없어서 맞지 않는다. 정렬이 필요한 목록은 전체 로드가 가능한 규모로 두거나 별도의 정렬 화면을 만든다.

<br>

# 16. 전체 예제 (복붙용)

## 16-1. 모델 / 계약

```kotlin
data class Todo(
    val id: Long,
    val title: String,
    val position: Int,
)

fun <T> List<T>.moved(from: Int, to: Int): List<T> =
    toMutableList().apply { add(to, removeAt(from)) }

// TodoState, TodoIntent, TodoEffect -> 13-2
```

## 16-2. 코드 위치

| 코드 | 위치 |
| --- | --- |
| `SwipeToDeleteBox`, `DeleteBackground` | 5장 |
| 스낵바(실행 취소) 처리 | 6-4 (전체 화면은 10-3) |
| 드래그 정렬 기본 사용법 | 7-2 |
| `TodoEntity`, `TodoDao` | 8-2 |
| `TodoRepository`, `RoomTodoRepository` | 8-3 |
| `TodoListScreen`, `TodoItem` | 10-3, 10-4 |
| `TodoListViewModel` | 13-3 |
| `FakeTodoRepository` 및 테스트 | 14장 |

위 코드를 그대로 사용한다.

## 16-3. Room 데이터베이스와 Hilt 모듈

```kotlin
@Database(entities = [TodoEntity::class], version = 1, exportSchema = true)
abstract class AppDatabase : RoomDatabase() {
    abstract fun todoDao(): TodoDao
}

@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {

    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase =
        Room.databaseBuilder(context, AppDatabase::class.java, "app.db").build()

    @Provides
    fun provideTodoDao(db: AppDatabase): TodoDao = db.todoDao()
}

@Module
@InstallIn(SingletonComponent::class)
abstract class TodoBindsModule {
    @Binds
    abstract fun bindTodoRepository(impl: RoomTodoRepository): TodoRepository
}
```

## 16-4. 문자열 리소스

```xml
<!-- res/values/strings.xml -->
<string name="todo_deleted">‘%1$s’을(를) 삭제했어요</string>
<string name="action_undo">실행 취소</string>
<string name="action_delete">삭제</string>
<string name="action_move_up">위로 이동</string>
<string name="action_move_down">아래로 이동</string>
<string name="drag_to_reorder">끌어서 순서 변경</string>
<string name="error_delete_failed">삭제하지 못했어요</string>
<string name="error_reorder_failed">순서를 저장하지 못했어요</string>
```

## 16-5. 의존성

```kotlin
// build.gradle.kts (app)
implementation("androidx.compose.material3:material3:<최신 버전>")      // SwipeToDismissBox
implementation("sh.calvin.reorderable:reorderable:<최신 버전>")

implementation("androidx.room:room-runtime:<최신 버전>")
implementation("androidx.room:room-ktx:<최신 버전>")
ksp("androidx.room:room-compiler:<최신 버전>")

implementation("androidx.hilt:hilt-navigation-compose:<최신 버전>")
implementation("androidx.lifecycle:lifecycle-runtime-compose:<최신 버전>")

testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:<최신 버전>")
androidTestImplementation("androidx.compose.ui:ui-test-junit4:<최신 버전>")
androidTestImplementation("androidx.room:room-testing:<최신 버전>")
```

<br>

# 정리

1. 스와이프 삭제와 드래그 정렬은 리스트의 **데이터와 화면이 어긋나기 쉬운** 기능이다. 항목은 **id로 식별**하고 **`position`으로 정렬**하며, 화면이 읽는 리스트는 `state.items` 하나만 둔다. `LazyColumn`의 `key`는 항상 id다.
2. 스와이프 삭제는 `SwipeToDismissBox`를 앱 규칙(방향, 폭 40% 임계점, 임계점에서 색이 바뀌는 배경, 햅틱)에 맞게 감싸서 쓴다. `confirmValueChange`가 `true`를 반환하면 반드시 데이터에서 지워야 하고, 삭제 Intent는 id 기준으로 멱등하게 처리한다. 행의 content는 불투명해야 한다.
3. 삭제는 **Undo**(즉시 삭제 + 스낵바) 또는 **확인 다이얼로그** 중 하나로 보호한다. Undo는 삭제한 항목 전체를 Effect와 Intent에 직접 담아서 연속 삭제에도 각 스낵바가 자기 항목만 복원하게 하고, `position`을 보존해서 원래 자리로 돌려놓는다.
4. 드래그 정렬은 `sh.calvin.reorderable` 라이브러리를 쓰고, **핸들**에서만 드래그가 시작되게 한다. 이동 콜백은 인덱스가 아니라 항목의 `key`로 위치를 찾아서 헤더가 섞인 목록에서도 안전하다.
5. 순서는 `position`으로 저장한다. 수백 건 이하라면 정수 인덱스를 쓰고 드래그가 끝날 때 한 트랜잭션으로 0..n-1을 재할당한다. 정렬 쿼리에는 `id`를 보조 키로 두어 순서를 고정하고, 서버와 동기화한다면 최종 id 순서 목록을 보낸다.
6. 드래그 중에는 **로컬 리스트가 원천**이다. 이동은 메모리에서만 처리하고 DB `Flow`의 방출은 무시하며, 드래그가 끝날 때 **순서가 바뀐 경우에만 한 번** 저장한다. 저장 후에는 성공이든 실패든 저장소에서 다시 읽어 화면을 실제 상태에 맞춘다.
7. 스와이프(가로)와 드래그(세로), 스크롤이 충돌하지 않게 드래그는 핸들로만 시작하고, 드래그 중에는 스와이프를 끈다. 정렬이 잦지 않다면 "편집 모드"로 핸들과 스와이프를 분리하는 방법도 있다.
8. 제스처에는 대안이 있어야 한다. 행에 `customActions`로 삭제, 위로 이동, 아래로 이동을 제공하고, 핸들의 터치 영역을 48dp 이상으로 하며, 레이블은 `stringResource`로 지역화한다. 위/아래 이동은 `MoveBy` Intent로 드래그와 같은 경로(이동 + 저장)를 재사용한다.
9. MVI에서 정렬된 리스트는 `UiState`, 스낵바는 `Effect`, 삭제/복원/이동/드래그 종료는 `Intent`에 둔다. 각 행의 스와이프 위치와 드래그 오프셋은 제스처 중의 일시적 값이므로 Compose 내부에 두고 ViewModel에 올리지 않는다.
10. 흔한 실수는 `key` 누락, 인덱스로 식별, 스와이프 후 데이터 미삭제, 콜백에서 직접 DB 작업, Undo 없는 삭제, 마지막 삭제 항목 하나만 저장하는 Undo, 드래그 중 `Flow` 그대로 반영, 이동마다 저장, 저장 실패 방치, 헤더가 있는데 `index` 직접 사용, 행 전체에 드래그와 스와이프 동시 연결, 투명한 content, 접근성 대안 누락, RTL에서 좌우 가정이다.
