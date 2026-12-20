# Compose 성능 최적화: Recomposition, 안정성, LazyList, Baseline Profile

## 목차

1. 개요: 왜 Compose 성능이 어려운가
2. 전체 구조와 구성 요소
3. 가장 기본적인 구현
4. 상태 설계: 진실의 원천은 측정 결과
5. 세 단계와 상태 읽기 지연
6. Recomposition, Skipping, 안정성
7. remember와 계산 위치
8. LazyColumn / LazyGrid 최적화
9. 빈번하게 바뀌는 상태 다루기
10. 레이아웃, 텍스트, 이미지, 커스텀 Modifier 비용
11. MVI에서의 성능 설계
12. 로컬 진단: Layout Inspector, 컴파일러 리포트, 트레이스
13. Macrobenchmark와 회귀 방지
14. Baseline Profile, Startup Profile, R8
15. 흔한 실수
16. 전체 예제 (복붙용)

<br>

# 1. 개요: 왜 Compose 성능이 어려운가

Compose는 선언형이라서 코드만 보면 "상태가 바뀌면 화면이 알아서 바뀐다"로 끝난다. 그 편리함 뒤에서 **무엇이 다시 실행되는지**가 보이지 않기 때문에 성능 문제는 대개 이런 모습으로 나타난다.

1. **필요 이상의 재구성(recomposition).** 항목 하나를 선택했는데 화면의 모든 행이 다시 실행된다. 스크롤 중에 상위 컴포저블이 프레임마다 다시 구성된다.
2. **컴포저블 본문 안의 비싼 계산.** 매 재구성마다 정렬, 필터링, 날짜 포매터 생성, 문자열 가공이 다시 일어난다.
3. **느린 시작과 첫 스크롤.** 릴리스 앱도 처음 실행할 때는 JIT 컴파일 때문에 느리다. 코드가 한 번도 실행되지 않은 상태에서 첫 화면을 그리기 때문이다.
4. **디버그 빌드로 판단하는 오해.** 디버그 빌드는 최적화되지 않아서 실제보다 훨씬 느리다. 이 상태에서 "Compose는 느리다"고 결론짓거나, 문제가 없는 코드를 고치게 된다.
5. **추측 기반 최적화.** `@Stable`을 붙이고, `ImmutableList`로 바꾸고, `remember`를 늘렸는데 오히려 느려지거나 효과를 측정하지 못한다.

해결 원칙은 네 가지다.

- **측정이 먼저다.** 릴리스(R8) 빌드에서, 실제 사용 시나리오(CUJ)를, 반복해서 측정한다. 측정하지 않은 최적화는 하지 않는다.
- **상태를 읽는 위치를 가능한 한 늦춘다.** 자주 바뀌는 값은 컴포지션이 아니라 레이아웃/그리기 단계에서 읽는다.
- **재구성의 범위를 좁힌다.** 안정적인 모델, 올바른 `key`/`contentType`, 필요한 만큼만 전달하는 파라미터로 변경이 퍼지지 않게 한다.
- **시작 비용은 Baseline Profile로 줄인다.** 코드 실행 경로를 미리 컴파일해서 첫 실행과 첫 스크롤의 JIT 비용을 없앤다.

이 문서는 다음 버전을 기준으로 한다. 사용하는 버전에서 확인한다.

| 항목 | 기준 |
| --- | --- |
| Strong Skipping | Kotlin 2.0.20부터 기본 활성화 |
| `computedStateOf`, 안정화된 `LazyLayoutCacheWindow` | Compose 1.13 |
| Baseline Profile 모듈 템플릿 | Android Studio Iguana, AGP 8.2 이상 |

<br>

# 2. 전체 구조와 구성 요소

## 2-1. Compose의 세 단계

```text
Composition  ->  Layout  ->  Draw
(무엇을 보여줄지:     (크기와 위치:       (픽셀을 그린다)
 컴포저블 실행)       측정, 배치)
```

상태를 **읽은 단계부터** 다시 실행된다. 같은 값이 바뀌어도 어느 단계에서 읽느냐에 따라 비용이 크게 달라진다. (5장)

| 상태를 읽는 곳 | 값이 바뀌면 다시 실행되는 단계 |
| --- | --- |
| 컴포저블 본문 (`Text(state.value)`) | Composition → Layout → Draw |
| 레이아웃 람다 (`Modifier.offset { }`, `layout { }`) | Layout → Draw |
| 그리기 람다 (`Modifier.drawBehind { }`, `graphicsLayer { }`) | Draw만 |

## 2-2. 구성 요소

| 구성 요소 | 역할 |
| --- | --- |
| Skipping | 입력(파라미터)이 같으면 컴포저블 실행을 건너뛴다 |
| 안정성(Stability) | 파라미터를 `equals`로 비교할지 `===`로 비교할지 결정하는 컴파일러의 분류 |
| `remember`, `derivedStateOf` / `computedStateOf` | 계산 결과 캐시, 재구성 빈도 제한 |
| `key`, `contentType` | Lazy 레이아웃이 항목을 올바르게 재사용하게 하는 힌트 |
| 컴파일러 리포트 | 어떤 컴포저블과 클래스가 skippable/stable인지 보여주는 진단 파일 |
| Layout Inspector | 컴포저블별 재구성/skip 횟수 확인 |
| Macrobenchmark | 릴리스 유사 환경에서 프레임 시간과 시작 시간을 측정 |
| Baseline Profile / Startup Profile | 자주 쓰는 코드 경로를 설치 시점에 AOT 컴파일하고 DEX 배치를 최적화 |
| R8 | 코드 축소와 최적화. 릴리스 성능의 기본 전제 |

## 2-3. 성능 문제의 네 가지 원인

| 원인 | 증상 | 확인 도구 | 대응 |
| --- | --- | --- | --- |
| 불필요한 재구성 | 하나만 바뀌었는데 많은 항목이 실행됨 | Layout Inspector 재구성 횟수, 컴파일러 리포트 | 5, 6, 8, 9장 |
| 컴포지션 중 비싼 계산 | 컴포지션 구간이 길다 | 시스템 트레이스, 프로파일러 | 7, 10장 |
| 레이아웃/그리기 비용 | 측정, 그리기 구간이 길다 | 시스템 트레이스, 프레임 타이밍 | 10장 |
| 실행 초기 비용 (JIT, 클래스 로딩, 초기화) | 앱 시작과 첫 스크롤이 느림, 이후는 부드러움 | Macrobenchmark (`CompilationMode.None` vs `Partial`) | 13, 14장 |

<br>

# 3. 가장 기본적인 구현

메모 목록 화면을 흔히 이렇게 만든다. 동작은 정상이지만 성능 문제가 여러 곳에 숨어 있다.

```kotlin
@Composable
fun NoteListScreen(viewModel: NoteListViewModel = hiltViewModel()) {
    val state by viewModel.state.collectAsState()                    // 생명주기를 모른다
    val listState = rememberLazyListState()
    val showButton = listState.firstVisibleItemIndex > 0             // 스크롤마다 이 컴포저블 전체가 재구성된다

    Box {
        LazyColumn(state = listState) {
            items(state.notes.sortedByDescending { it.updatedAt }) { note ->     // 재구성마다 정렬, key 없음
                NoteRow(
                    note = note,
                    selected = note.id in state.selectedIds,                      // 하나 바뀌면 모든 행이 영향
                    dateText = SimpleDateFormat("yyyy.MM.dd", Locale.getDefault())   // 행마다 포매터 생성
                        .format(Date(note.updatedAt)),
                    onClick = { viewModel.onIntent(NoteListIntent.Toggle(note.id)) },
                    modifier = Modifier.background(if (note.selected) Color.Yellow else Color.White),
                )
            }
        }
        if (showButton) ScrollToTopButton()
    }
}
```

다음과 같은 증상이 나타난다.

- 스크롤하면 프레임이 떨어진다. `firstVisibleItemIndex`를 컴포지션에서 읽어서 스크롤 중 계속 재구성된다.
- 항목 하나를 선택하면 보이는 모든 행이 다시 실행된다. 선택 상태를 목록 전체의 상태에서 읽기 때문이다.
- 항목이 추가/삭제되면 `key`가 없어서 위치가 바뀐 모든 항목을 새로 구성한다.
- 재구성마다 목록을 다시 정렬하고, 행마다 `SimpleDateFormat`(생성 비용이 큰 객체)을 만든다.
- `collectAsState()`는 화면이 보이지 않아도 수집을 계속한다.
- 앱을 처음 실행하면 첫 화면과 첫 스크롤이 눈에 띄게 느리다. (JIT)
- 디버그 빌드에서 확인하면 이 모든 문제가 실제보다 크게 보이거나, 진짜 병목이 가려진다.

이후 챕터는 이 코드를 측정 → 원인 파악 → 수정 순서로 하나씩 고쳐 나간다. 최종 코드는 16장에 있다.

<br>

# 4. 상태 설계: 진실의 원천은 측정 결과

## 4-1. 최적화의 원천은 직관이 아니라 측정이다

```text
증상 정의(어느 시나리오가 느린가)
  -> 측정(릴리스 + R8, 반복 측정)
  -> 원인 분류(2-3의 네 가지)
  -> 수정(한 번에 하나)
  -> 재측정(효과 확인, 회귀 방지)
```

| 규칙 | 이유 |
| --- | --- |
| **릴리스(R8) 빌드에서 측정한다** | 디버그 빌드는 최적화가 없고 디버깅용 코드가 들어 있어서 실제보다 훨씬 느리다. Lazy 레이아웃의 스크롤 성능도 릴리스와 R8 상태에서만 신뢰할 수 있다 |
| **시나리오(CUJ)를 정해서 측정한다** | "목록 스크롤", "앱 콜드 스타트", "상세 진입"처럼 사용자가 겪는 흐름 단위로 |
| **반복 측정하고 분포를 본다** | 한 번의 측정은 노이즈다. P50만이 아니라 P90, P99(최악의 프레임)를 본다 |
| **한 번에 하나만 바꾼다** | 어떤 수정이 효과가 있었는지 알 수 있다 |
| **수정 후 같은 방법으로 재측정한다** | 효과가 없으면 되돌린다. 복잡도만 늘린 최적화를 남기지 않는다 |

## 4-2. 프레임 예산

| 주사율 | 한 프레임의 시간 |
| --- | --- |
| 60Hz | 약 16.6ms |
| 90Hz | 약 11.1ms |
| 120Hz | 약 8.3ms |

한 프레임 안에 컴포지션, 레이아웃, 그리기와 렌더링이 모두 끝나야 한다. 기준선(예: P99 프레임 시간)은 팀이 기기 사양과 서비스 특성에 맞춰 정하고, CI에서 회귀를 감시한다. (13장)

## 4-3. 데이터와 UI 모델의 구조도 성능의 일부다

| 설계 | 성능 영향 |
| --- | --- |
| 화면에 필요한 값만 가진 **UI 모델**(`NoteUi`)을 따로 둔다 | 도메인 모델의 불필요한 필드 변화가 재구성을 일으키지 않는다 |
| 선택 상태, 진행률 같은 **자주 바뀌는 값은 목록 모델 밖**에 둔다 | 하나가 바뀌어도 모든 항목 객체가 새로 만들어지지 않는다 (9, 11장) |
| 정렬과 필터링은 **DB 쿼리나 ViewModel**에서 한다 | 컴포지션이 가벼워진다 |
| 항목마다 **안정적인 고유 id**를 가진다 | `key`로 쓸 수 있다 |

<br>

# 5. 세 단계와 상태 읽기 지연

## 5-1. 원칙: 상태는 필요한 곳에서, 필요한 단계에서만 읽는다

자주 바뀌는 상태(스크롤 위치, 애니메이션 값)를 컴포지션에서 읽으면 **매 프레임 컴포저블이 다시 실행된다.** 값이 레이아웃이나 그리기에만 쓰인다면 그 단계에서 읽어서 컴포지션을 건너뛸 수 있다.

## 5-2. 상태를 람다로 넘기기

```kotlin
// Before: 스크롤 값을 파라미터로 받는다 -> 값이 바뀔 때마다 SnackDetail 전체가 재구성
@Composable
fun SnackDetail() {
    Box(Modifier.fillMaxSize()) {
        val scroll = rememberScrollState(0)
        Title(snack, scroll.value)             // 여기서 읽는다
    }
}

// After: 람다로 넘긴다 -> 값은 Title 안에서 읽힌다
@Composable
fun SnackDetail() {
    Box(Modifier.fillMaxSize()) {
        val scroll = rememberScrollState(0)
        Title(snack) { scroll.value }          // 읽기를 미룬다
    }
}
```

## 5-4. 레이아웃/그리기 단계로 더 미루기

값이 위치나 색 같은 **시각적 속성**에만 쓰인다면 컴포지션이 필요 없다. **람다를 받는 Modifier**를 쓴다.

```kotlin
// 위치: 컴포지션 대신 레이아웃 단계에서 읽는다
Column(
    modifier = Modifier.offset { IntOffset(x = 0, y = scrollProvider()) }
)

// 색: 컴포지션과 레이아웃을 건너뛰고 그리기 단계에서만 읽는다
val color by animateColorBetween(Color.Cyan, Color.Magenta)
Box(
    Modifier
        .fillMaxSize()
        .drawBehind { drawRect(color) }
)

// 변형(투명도, 이동, 회전, 크기): graphicsLayer 람다
Box(Modifier.graphicsLayer { alpha = fadeProgress(); translationY = scrollProvider() * 0.5f })
```

| 값 버전(비추천) | 람다 버전(권장) |
| --- | --- |
| `Modifier.offset(x, y)` | `Modifier.offset { IntOffset(...) }` |
| `Modifier.background(color)` | `Modifier.drawBehind { drawRect(color) }` |
| `Modifier.alpha(a)` / `rotate(r)` / `scale(s)` | `Modifier.graphicsLayer { alpha = a; rotationZ = r; scaleX = s }` |

**빈번하게 바뀌는 State를 Modifier에 넘길 때는 가능한 한 람다 버전을 쓴다.** 컴포지션만 일으키려고 레이아웃/그리기 값을 바꾸고 있다면 의심해 본다.

## 5-5. 파생 상태로 재구성 빈도 줄이기

```kotlin
val listState = rememberLazyListState()

// 문제: firstVisibleItemIndex는 스크롤하는 동안 계속 바뀌므로, 이 값을 읽는 컴포저블이 계속 재구성된다
val showButton = listState.firstVisibleItemIndex > 0

// 해결: "0보다 큰가"가 바뀔 때만 알린다
val showButton by remember { derivedStateOf { listState.firstVisibleItemIndex > 0 } }
```

Compose Runtime 1.13 이상에서는 `computedStateOf`도 쓸 수 있다.

| 방식 | 동작 | 쓸 때 |
| --- | --- | --- |
| `remember { computedStateOf { ... } }` (1.13+) | 읽을 때마다 계산하고 **결과가 바뀔 때만** 컴포지션을 무효화. 캐시 비용이 없다 | 스크롤 오프셋 같은 빠르게 바뀌는 값의 **가벼운 조건**(`> 0`) |
| `remember { derivedStateOf { ... } }` | 결과를 캐시하고, 여러 번 읽혀도 한 번만 계산 | 1.13 미만, 또는 **계산이 비싸고** 한 컴포지션 안에서 여러 번 읽을 때 |
| 일반 getter / 직접 읽기 | 그냥 읽는다 | 사소한 조건. `list.size`, `list.isEmpty()`는 `derivedStateOf`로 감싸지 않는다 |

**`derivedStateOf` 안에서 읽는 State의 값을 `remember`의 key로 넘기지 않는다.** 값이 바뀔 때마다 파생 상태가 새로 만들어져서 skip이 깨진다. (State 객체 자체를 key로 넘기는 것은 괜찮다.)

`produceState` + `snapshotFlow`로 동기적인 파생 값을 만들지 않는다. 코루틴 디스패치 비용이 불필요하게 든다.

## 5-6. Backwards write를 하지 않는다

```kotlin
@Composable
fun BadComposable() {
    var count by remember { mutableIntStateOf(0) }

    Button(onClick = { count++ }) { Text("Recompose") }
    Text("$count")
    count++        // 읽은 뒤에 쓴다 -> 무한 재구성 루프
}
```

**컴포지션 중에는 상태에 쓰지 않는다.** 상태 변경은 이벤트 핸들러(`onClick`)나 효과(`LaunchedEffect`)에서 한다. 이미 읽은 상태에 쓰면 Compose는 읽은 값이 낡았다고 보고 다시 재구성을 예약해서, 프레임마다 반복될 수 있다.

<br>

# 6. Recomposition, Skipping, 안정성

## 6-1. Skipping이란

컴포저블이 다시 호출될 때 **모든 파라미터가 이전과 같으면 본문을 실행하지 않고 건너뛴다.** 같은지 판단하는 방법은 파라미터의 **안정성**에 따라 다르다.

## 6-2. Strong Skipping (Kotlin 2.0.20부터 기본)

| 파라미터 | 비교 방식 |
| --- | --- |
| **안정(stable)** 타입 | `equals()`로 비교 |
| **불안정(unstable)** 타입 | 인스턴스 동일성(`===`)으로 비교 |

- 예전에는 불안정한 파라미터가 하나라도 있으면 그 컴포저블은 **skip 대상이 아니었다.** Strong Skipping에서는 재시작 가능한 거의 모든 컴포저블이 skip 대상이다.
- 컴포저블 안의 **람다는 자동으로 `remember`된다.** 캡처한 값이 같으면 같은 인스턴스를 재사용해서, 람다 파라미터 때문에 skip이 깨지는 일이 줄어든다.
- 예외적으로 skip하지 않게 하려면 `@NonSkippableComposable`, 람다를 기억하지 않으려면 `@DontMemoize`를 쓴다.

이 모드 덕분에 "모든 모델에 `@Stable`을 붙이는" 예전 방식의 필요가 크게 줄었다. **측정 전에는 안정성 어노테이션을 붙이지 않는다.**

## 6-3. 그래도 재구성이 많은 경우: "내용은 같은데 인스턴스가 다르다"

Room 같은 데이터 소스는 목록이 바뀔 때 **모든 항목을 새 객체로 만들어서** 내려준다. 항목 하나만 바뀌어도 나머지 항목의 인스턴스가 모두 달라진다.

| 항목 타입 | 비교 | 결과 |
| --- | --- | --- |
| **안정**한 타입 (equals로 비교) | 내용이 같으면 같다 | 바뀐 항목만 재구성 |
| **불안정**한 타입 (`===`로 비교) | 인스턴스가 다르면 다르다 | **모든 항목이 재구성** |

### 안정으로 분류되는 조건

- Compose 컴파일러를 적용한 모듈에 있는 클래스이고, 모든 프로퍼티가 `val`이며 그 타입이 모두 안정이면 자동으로 안정으로 추론된다. 어노테이션이 필요 없다.
- **Compose 컴파일러를 적용하지 않은 모듈**(data, domain 모듈)의 클래스는 안정으로 추론되지 않는다.
- `List`, `Set`, `Map` 같은 컬렉션 인터페이스는 불변임을 보장하지 않으므로 불안정으로 취급된다.

## 6-4. 해결 방법 (우선순위 순)

1. **UI 모델을 Compose 모듈에 두고 `val`만 쓴다.** 가장 단순하고 부작용이 없다. 도메인 모델을 UI 모델(`NoteUi`)로 변환해서 화면에 넘긴다.

```kotlin
// UI 모듈(Compose 컴파일러 적용). 모든 프로퍼티가 val + 안정 타입 -> 자동으로 안정
data class NoteUi(
    val id: String,
    val title: String,
    val preview: String,
    val updatedAt: Long,
    val syncStatus: NoteSyncStatus,
)
```

2. **다른 모듈의 클래스는 안정성 설정 파일로 선언한다.**

```text
// stability_config.conf
com.example.domain.model.*
com.example.core.Money
```

```kotlin
// build.gradle.kts (app)
composeCompiler {
    stabilityConfigurationFiles.add(rootProject.layout.projectDirectory.file("stability_config.conf"))
}
```

3. **`@Stable` / `@Immutable`은 마지막 수단이다.** 컴파일러가 추론하지 못하는 클래스(외부 라이브러리 등)이고, 새 인스턴스가 같은 값으로 자주 만들어지며, **`equals()`가 저렴할 때만** 붙인다. 어노테이션은 "이 클래스는 equals로 비교해도 안전하다"는 **약속**이다. 약속을 어기면(내부가 바뀌는데 불변이라고 선언) 화면이 갱신되지 않는 버그가 된다.

## 6-5. 컬렉션을 `ImmutableList`로 바꾸기 전에

`kotlinx.collections.immutable`의 `ImmutableList`로 바꾸거나 컬렉션을 가진 모델에 `@Stable`/`@Immutable`을 붙이면 컬렉션이 안정으로 취급된다. 하지만 이 경우 **재구성 때마다 컬렉션의 모든 요소를 `equals()`로 비교한다.** 큰 목록이나 Lazy 레이아웃에 쓰이는 모델에서는 `===` 비교나 바로 재구성하는 것보다 **오히려 느릴 수 있다.**

| 상황 | 권장 |
| --- | --- |
| 목록을 통째로 받는 컴포저블(`NoteList(notes: List<NoteUi>)`) | `List`를 그대로 쓴다. 새 목록 인스턴스가 오면 이 컴포저블은 다시 실행되지만, **각 행은 `NoteUi`가 같으면 skip된다** |
| 행 컴포저블 | 목록이 아니라 **항목 하나**(`NoteUi`)를 파라미터로 받는다. 항목은 작은 안정 클래스다 |
| 작은 컬렉션을 가진 모델 | 측정한 뒤에 필요하면 ImmutableList |

## 6-5-1. 항목 객체의 인스턴스를 최대한 보존한다

```kotlin
// 나쁨: 선택 여부를 항목에 담아서 매번 모든 항목을 새로 복사한다 -> 모든 행이 "바뀐 것"이 된다
notes.map { it.copy(selected = it.id in selectedIds) }

// 좋음: 선택은 목록 밖의 별도 상태로. 항목 객체는 그대로 유지된다 (9장)
notes   // 바뀐 항목만 새 인스턴스
```

## 6-6. 컴파일러 리포트로 확인하기

추측하지 말고 리포트로 확인한다. (12장) 리포트에서 `unstable`로 표시된 프로퍼티가 **실제로 재구성 비용을 만드는지**는 Layout Inspector의 재구성 횟수로 확인한다. Strong Skipping이 켜져 있으면 대부분의 컴포저블이 `skippable`로 표시되므로, 리포트는 "skippable 여부"보다 **"인스턴스가 자주 바뀌는 불안정 파라미터"** 를 찾는 데 쓴다.

<br>

# 7. remember와 계산 위치

## 7-1. 계산은 가능한 한 컴포지션 밖에서

컴포저블은 애니메이션 중에는 **프레임마다** 실행될 수 있다. 본문에서 하는 계산을 최소화한다.

| 계산 | 위치 |
| --- | --- |
| 정렬, 필터링, 그룹핑 | **DB 쿼리나 ViewModel**. `ORDER BY`, `combine(...)`으로 (`flowOn(Dispatchers.Default)`) |
| 문자열 가공, 변환 | UI 모델로 미리 변환 (11장) |
| 비싼 객체 생성(포매터, 정규식, 셰이더) | 한 번만 만들어서 `remember` 또는 hoist |
| 입력이 같으면 결과가 같은 UI 쪽 계산 | `remember(입력) { 계산 }` |

```kotlin
// Before: 재구성마다 정렬
LazyColumn { items(contacts.sortedWith(comparator)) { ... } }

// After: 입력이 바뀔 때만
val sorted = remember(contacts, comparator) { contacts.sortedWith(comparator) }
LazyColumn { items(sorted) { ... } }

// Best: 정렬은 ViewModel/DB에서 끝내고, 컴포저블은 받은 목록을 그린다
```

## 7-2. remember의 key 규칙

| 규칙 | 이유 |
| --- | --- |
| 계산에 쓰이는 입력은 **모두 key로** 넘긴다 | 입력이 바뀌면 결과도 다시 계산되어야 한다 |
| key는 `equals()`로 **매 재구성마다 비교**된다 | 큰 컬렉션이나 `equals()`가 비싼 객체를 key로 쓰면 비교 비용이 계산 비용보다 클 수 있다 |
| **비싼 계산이나 객체 생성**에만 `remember`를 쓴다 | 사소한 계산(`list.size`, `firstOrNull()?.name`)에 `remember(list)`를 쓰면 `list`를 비교하는 것이 더 비싸다 |

```kotlin
// 피하기: contacts 전체를 equals로 비교하는 비용이 firstOrNull()보다 크다
val firstName = remember(contacts) { contacts.firstOrNull()?.name.orEmpty() }

// 권장: 그냥 읽는다
val firstName = contacts.firstOrNull()?.name.orEmpty()
```

## 7-3. 날짜 포매터는 한 번만

```kotlin
// 목록 화면: 포매터는 한 번만 만들고 아래로 내려준다
val locale = rememberCurrentLocale()                       // 테마/언어 문서의 헬퍼
val dateFormatter = remember(locale) {
    DateTimeFormatter.ofLocalizedDate(FormatStyle.MEDIUM).withLocale(locale)
}

// 행: 입력이 같으면 결과도 같으므로 한 번만 계산
val dateText = remember(note.updatedAt, dateFormatter) {
    dateFormatter.format(Instant.ofEpochMilli(note.updatedAt).atZone(ZoneId.systemDefault()))
}
```

로케일에 의존하는 문자열은 ViewModel에서 미리 만들면 앱 언어를 바꿨을 때 이전 언어가 남는다. **로케일 의존 포맷은 UI에서 한 번 만든 포매터로 처리한다.** (언어 변경 문서)

## 7-4. 기타

| 항목 | 권장 |
| --- | --- |
| 정수/실수 상태 | `mutableIntStateOf`, `mutableFloatStateOf` (박싱 없음) |
| Flow 수집 | `collectAsStateWithLifecycle()` (화면이 보이지 않으면 수집을 멈춘다) |
| 장수명 효과 안의 콜백 | `rememberUpdatedState`로 최신 콜백을 참조 |
| 화면 회전과 프로세스 종료에서 유지될 값 | `remember`가 아니라 `rememberSaveable` 또는 ViewModel |

<br>

# 8. LazyColumn / LazyGrid 최적화

## 8-1. key: 항목의 정체성

```kotlin
// key가 없으면: 위치가 곧 정체성. 항목이 이동하면 이동한 모든 항목이 "삭제되고 새로 생긴 것"으로 취급되어 모두 재구성된다
items(notes) { NoteRow(it) }

// key가 있으면: 같은 항목이 위치만 옮겨간 것으로 인식되어 재구성이 필요 없다
items(notes, key = { it.id }) { NoteRow(it) }
```

| 규칙 | 이유 |
| --- | --- |
| **고유하고 결정적**이어야 한다 | 중복되면 크래시한다 |
| **Bundle에 저장 가능**한 타입 (`String`, `Int`, `Long`, enum, Parcelable) | Lazy 레이아웃이 내부에서 `rememberSaveable`을 쓰기 때문 |
| **인덱스나 `hashCode()`를 쓰지 않는다** | 항목이 이동, 삽입, 필터링되면 바뀐다 |
| `animateItem()`을 쓰려면 key가 **필수** | 이동한 항목의 새 위치를 찾으려면 key가 있어야 한다 |

key가 있으면 항목 안의 `remember`/`rememberSaveable` 상태(예: 가로 스크롤 위치)도 항목과 함께 이동한다.

## 8-2. contentType: 재사용 가능한 구조

```kotlin
LazyColumn {
    item(key = "sync_banner", contentType = "banner") { SyncBanner() }
    items(notes, key = { it.id }, contentType = { "note" }) { NoteRow(it) }
    item(key = "footer", contentType = "footer") { Footer() }
}
```

여러 종류의 항목(배너, 헤더, 일반 항목, 광고)이 섞인 목록에서 `contentType`을 주면 Compose는 **같은 종류끼리만** 구성(composition)을 재사용한다. 지정하지 않으면 서로 다른 구조의 항목 위에 구성을 덮어쓰려다 비용이 늘어난다. 한 종류뿐인 목록에서는 큰 차이가 없다.

## 8-3. 목록 사용 규칙

| 규칙 | 설명 |
| --- | --- |
| `itemsIndexed`를 쓴다 | `items` 안에서 `list.indexOf(item)`을 호출하면 O(N²)가 된다 |
| 공유 값은 **목록 위에서 한 번만** 읽는다 | `LocalContext.current`, `LocalDensity.current`, 공유 Flow 수집을 항목마다 하지 않고 부모에서 읽어 내려준다 |
| 작고 고정된 목록(1~10개)은 `Column` / `Row` | Lazy의 가상화와 프리페치 오버헤드를 피한다. 반대로 길이를 모르는 큰 목록에 `Column + forEach`를 쓰지 않는다 |
| 크기가 0인 항목을 만들지 않는다 | 이미지가 로드되기 전 높이가 0이면 Lazy가 모든 항목을 한 번에 구성한다. 기본 크기나 플레이스홀더로 높이를 고정한다 |
| 같은 방향 스크롤을 중첩하지 않는다 | 세로 스크롤 `Column` 안에 높이 제한 없는 `LazyColumn`을 넣으면 예외가 난다. 하나의 `LazyColumn`에 `item { }`과 `items { }`를 섞어 쓴다 |
| 한 `item`에 여러 요소를 넣지 않는다 | 한 요소만 보여도 `item`의 모든 요소를 구성하고 측정한다. 구분선처럼 작은 요소만 앞 항목에 포함한다 |
| 항목에서 `BoxWithConstraints`, `IntrinsicSize`, `SubcomposeLayout`을 피한다 | 항목마다 추가 구성/측정 비용이 든다 (10장) |

## 8-4. 프리페치: cacheWindow

Lazy 레이아웃은 보이기 전에 다음 항목을 미리 구성(prefetch)한다. 기본값은 뷰포트의 **10%~50%** 범위에서 앞쪽 거리를 정한다. 항목이 뷰포트의 절반보다 큰 목록(전체 폭 카드, 미디어 피드)에서는 다음 항목이 늦게 구성되어 스크롤 중 끊길 수 있다. 이때만 값을 조정한다.

```kotlin
LazyColumn(
    state = listState,
    cacheWindow = LazyLayoutCacheWindow(
        aheadFraction = 1f,          // 뷰포트 1개 분량을 앞서 구성
        behindFraction = 0.2f,       // 방금 지나간 항목을 잠시 보관 (되돌아갈 때 즉시 표시)
    ),
) { /* ... */ }
```

- `cacheWindow`는 Compose 1.13에서 `rememberLazyListState`가 아니라 **`LazyColumn` 등의 파라미터**로 옮겨졌다. 이전 버전의 상태 기반 설정은 deprecated다.
- 항목이 작으면 기본값이 여러 항목을 미리 구성하므로 조정하지 않는다.
- 값을 키우면 메모리와 구성 비용이 늘어난다. 벤치마크로 확인하고 정한다. (13장)

## 8-5. 항목 안의 변경 범위

한 항목이 바뀌었을 때 **그 항목만** 재구성되게 한다.

| 방법 | 설명 |
| --- | --- |
| 항목 모델의 `equals`가 정확 | 바뀌지 않은 항목은 skip |
| 인스턴스를 최대한 보존 | 바뀐 항목만 새 객체 (6-5-1) |
| 선택, 진행률 같은 자주 바뀌는 값은 항목 밖에 | 항목 모델에 섞지 않는다 (9장) |
| 이벤트 핸들러는 `(id) -> Unit`처럼 **항목 값에 의존하지 않는** 형태 | 항목마다 새 람다가 만들어지지 않는다 (Strong Skipping이 있어도 캡처가 다르면 다른 람다) |

```kotlin
// 항목마다 다른 람다를 캡처 (note가 달라서)
NoteRow(note = note, onClick = { viewModel.onIntent(NoteListIntent.Open(note.id)) })

// 항목 값에 의존하지 않는 하나의 핸들러 + 행이 id를 넘겨준다
NoteRow(note = note, onClick = onOpenNote)         // onOpenNote: (String) -> Unit  (한 번만 만든 람다)
// NoteRow 안: onClick(note.id)
```

<br>

# 9. 빈번하게 바뀌는 상태 다루기

스크롤 위치, 선택, 입력, 타이머, 다운로드 진행률처럼 **자주 바뀌는 값**은 일반 상태와 분리해서 다룬다.

## 9-1. 선택 상태

선택 모드에서 항목을 탭할 때마다 `selectedIds`가 바뀐다. 이 값을 목록 모델에 섞거나 목록 상위에서 읽으면 모든 항목이 영향을 받는다.

```kotlin
// ViewModel: 선택은 목록 상태와 별도의 StateFlow
private val _selectedIds = MutableStateFlow<Set<String>>(emptySet())
val selectedIds: StateFlow<Set<String>> = _selectedIds.asStateFlow()
```

```kotlin
// 화면: 값을 읽지 않고 State 객체만 들고 내려준다
val selectedIds = viewModel.selectedIds.collectAsStateWithLifecycle()   // State<Set<String>> (여기서 .value를 읽지 않는다)

items(notes, key = { it.id }, contentType = { "note" }) { note ->
    NoteRow(note = note, selectedIds = selectedIds, ...)
}
```

```kotlin
// 행: 자기 행의 선택 여부만 파생해서 읽는다
@Composable
fun NoteRow(
    note: NoteUi,
    selectedIds: State<Set<String>>,
    /* ... */
) {
    // selectedIds가 바뀌어도 "내 행의 결과(Boolean)"가 바뀔 때만 이 행이 재구성된다
    val selected by remember(note.id, selectedIds) { derivedStateOf { note.id in selectedIds.value } }
    /* ... */
}
```

| 방식 | 하나를 선택할 때 영향 |
| --- | --- |
| `note.copy(selected = ...)`로 모든 항목 복사 | 모든 항목이 새 객체 → **모든 행 재구성** |
| 부모에서 `selectedIds.value`를 읽어 `selected` 파라미터로 전달 | 부모가 재구성되고 각 행은 `selected`가 같으면 skip (보통 괜찮다) |
| **State를 내려주고 행에서 파생** (위 방식) | 바뀐 행만 재구성 |

항목 수가 수십 개이고 행이 가볍다면 두 번째 방식으로도 충분하다. **측정해서 병목일 때** 세 번째 방식을 쓴다. 단지 시각적 표시(배경색)라면 그리기 단계로 더 미룰 수 있다. (5-4)

## 9-2. 스크롤 기반 UI

| 효과 | 방법 |
| --- | --- |
| "맨 위로" 버튼 표시 | `computedStateOf` / `derivedStateOf` (5-5) |
| 스크롤에 따른 헤더 이동, 패럴랙스 | `Modifier.offset { }` / `graphicsLayer { translationY = ... }` (5-4) |
| 스크롤 위치에 따른 분석 이벤트 | `snapshotFlow { listState.firstVisibleItemIndex }` + `distinctUntilChanged()`를 `LaunchedEffect`에서 수집 (컴포지션을 거치지 않는다) |

## 9-3. 검색 입력

키 입력마다 화면 전체가 재구성되지 않게, **입력 중인 텍스트는 입력창에 두고 확정된 검색어만 ViewModel로 보낸다.**

```kotlin
// Material3 1.4 이상의 TextFieldState 기반 입력창
val searchState = rememberTextFieldState()

LaunchedEffect(searchState) {
    snapshotFlow { searchState.text.toString() }
        .debounce(300)
        .distinctUntilChanged()
        .collectLatest { query -> viewModel.onIntent(NoteListIntent.QueryChanged(query)) }
}

OutlinedTextField(state = searchState, lineLimits = TextFieldLineLimits.SingleLine)
```

`TextFieldState` 기반 입력창은 Material3 버전에 따라 제공 여부가 다르다. 사용 중인 버전이 지원하지 않으면 `value` / `onValueChange`와 화면 안의 `rememberSaveable` 상태를 쓰되, **그 상태를 읽는 범위를 입력창으로 한정**한다.

## 9-4. 진행률, 타이머, 애니메이션

| 값 | 문제 | 방법 |
| --- | --- | --- |
| 다운로드/업로드 진행률 (초당 수십 번) | 큰 `UiState`에 넣으면 화면 전체가 갱신 | 별도 `StateFlow<Float>` + `sample(100)`로 빈도를 제한하고, **진행률 바에만** 전달 |
| 카운트다운 타이머 | 매초 화면 전체 재구성 | 타이머 값을 읽는 컴포저블을 작게 분리 |
| 애니메이션 값 | 컴포지션에서 읽으면 프레임마다 재구성 | 람다 Modifier(`graphicsLayer { }`, `drawBehind { }`)에서 읽는다 |

```kotlin
@Composable
fun ProgressBar(progress: () -> Float, modifier: Modifier = Modifier) {
    // 람다를 받아서 그리기 단계에서 읽는다
    Box(
        modifier
            .fillMaxWidth()
            .height(4.dp)
            .drawBehind { drawRect(Color.Blue, size = size.copy(width = size.width * progress())) }
    )
}
```

<br>

# 10. 레이아웃, 텍스트, 이미지, 커스텀 Modifier 비용

## 10-1. 레이아웃

| 항목 | 비용 | 권장 |
| --- | --- | --- |
| `IntrinsicSize.Min/Max` | 자식을 추가로 측정 | 목록 항목에서는 피하고, 고정 크기나 `weight`로 해결 |
| `BoxWithConstraints`, `SubcomposeLayout`, `Scaffold` | 하위 구성을 레이아웃 단계에서 수행 | 화면 단위에서만 쓰고 **항목마다 쓰지 않는다** |
| 깊은 중첩 | Compose의 레이아웃은 깊은 중첩에 강하지만 측정이 여러 번 일어나는 구조(`IntrinsicSize`, `fillMaxSize` 반복)는 비용이 누적 | 중첩 깊이보다 **여러 번 측정되는 구조**를 찾는다 |
| 큰 `Canvas`와 그리기 | 그리기마다 객체 생성 | `drawWithCache`, `remember`한 `Path`/`Brush` |

## 10-2. 텍스트

```kotlin
// 검색어 강조: 재구성마다 AnnotatedString을 새로 만들지 않는다
val highlighted = remember(note.title, query) {
    buildAnnotatedString {
        append(note.title)
        val start = note.title.indexOf(query, ignoreCase = true)
        if (query.isNotEmpty() && start >= 0) {
            addStyle(SpanStyle(background = Color.Yellow), start, start + query.length)
        }
    }
}
Text(highlighted, maxLines = 1, overflow = TextOverflow.Ellipsis)
```

- 목록의 `Text`에는 `maxLines`와 `overflow`를 지정해서 측정할 텍스트의 양을 제한한다.
- 같은 입력에서 같은 결과를 내는 문자열 가공은 `remember(입력)`으로 감싸고, 정말 가볍다면 그냥 둔다. (7-2)

## 10-3. 이미지

- 이미지 로딩 라이브러리(Coil)에 **표시 크기를 알려서** 큰 원본을 디코딩하지 않게 한다. (이미지 로딩 문서)
- 로딩 전에도 항목의 **높이를 고정**한다. 높이가 0이면 Lazy가 모든 항목을 구성한다. (8-3)

## 10-4. 그래픽 효과

| 효과 | 비용 | 권장 |
| --- | --- | --- |
| `Modifier.alpha()`, `clip`, `shadow` | 오프스크린 레이어가 필요할 수 있다 | 큰 영역에 쓸 때는 `graphicsLayer { }`로 레이어를 명시하고 `compositingStrategy`를 확인 |
| `blur`, 복잡한 `RenderEffect` | GPU 비용이 크다 | 목록 항목마다 쓰지 않는다 |
| 중첩 그림자 | 그리기 비용이 누적 | 한 겹으로 |

## 10-5. 커스텀 Modifier

`Modifier.composed { }`는 사용하는 곳마다 **컴포지션을 실행**하고 `remember`를 위한 슬롯을 만든다. 목록 항목에 붙으면 비용이 곱해진다. 상태가 필요 없는 Modifier는 `Modifier.then(...)`으로 조합하는 일반 확장 함수로, 상태나 그리기 로직이 필요하면 `Modifier.Node` 기반(`ModifierNodeElement`)으로 만든다.

<br>

# 11. MVI에서의 성능 설계

## 11-1. UiState의 모양이 재구성 범위를 결정한다

| 설계 | 결과 |
| --- | --- |
| 모든 값을 한 `UiState`에 담고 **모든 하위 컴포저블에 `state` 통째로** 전달 | 어떤 값이 바뀌어도 모든 하위 컴포저블이 입력이 바뀐 것으로 판단 |
| 하위 컴포저블에 **필요한 값만** 파라미터로 전달 | 그 값이 바뀔 때만 재구성 |
| 빈번하게 바뀌는 값(선택, 진행률, 스크롤)은 **별도 Flow** | 일반 상태의 변경과 독립 |
| 목록은 항목 인스턴스를 보존하며 갱신 | 바뀐 항목만 재구성 |

```kotlin
// 안티패턴: state 전체를 행까지 내려보냄
NoteRow(state = state, note = note)       // state의 어떤 값이 바뀌어도 모든 행의 입력이 변경됨

// 권장: 행이 쓰는 값만
NoteRow(note = note, selectedIds = selectedIds, dateFormatter = dateFormatter, onClick = onOpenNote)
```

## 11-2. 무엇을 어디에 두는가

| 종류 | 위치 | 이유 |
| --- | --- | --- |
| 목록 데이터(UI 모델), 검색어, 로딩 | `UiState` | 화면 상태 |
| **선택 상태** | 별도 `StateFlow` | 빈번하게 바뀐다 |
| 진행률 등 고빈도 값 | 별도 `StateFlow` (+ `sample`) | 화면 전체 갱신 방지 |
| 입력 중인 텍스트 | 입력창의 `TextFieldState` | 키 입력마다 ViewModel 갱신 방지 |
| 스크롤 위치 | `LazyListState` (UI) | UI 상태 |
| 표시용 변환(정렬, 필터링, UI 모델 매핑) | ViewModel (`flowOn(Dispatchers.Default)`) | 메인 스레드와 컴포지션을 가볍게 |

## 11-3. 계약

```kotlin
data class NoteListState(
    val notes: List<NoteUi> = emptyList(),
    val query: String = "",
    val isLoading: Boolean = true,
)

sealed interface NoteListIntent {
    data class QueryChanged(val query: String) : NoteListIntent
    data class ToggleSelect(val id: String) : NoteListIntent
    data object ClearSelection : NoteListIntent
}
```

## 11-4. ViewModel

```kotlin
@HiltViewModel
class NoteListViewModel @Inject constructor(
    repository: NoteRepository,                                      // 오프라인 우선 문서의 저장소 (정렬은 DB에서 끝난다)
) : ViewModel() {

    private val query = MutableStateFlow("")

    private val _selectedIds = MutableStateFlow<Set<String>>(emptySet())
    val selectedIds: StateFlow<Set<String>> = _selectedIds.asStateFlow()     // 목록과 분리

    val state: StateFlow<NoteListState> = combine(repository.observeNotes(), query) { notes, q ->
        val filtered = if (q.isBlank()) notes else notes.filter { it.title.contains(q, ignoreCase = true) }
        NoteListState(notes = filtered.map { it.toUi() }, query = q, isLoading = false)
    }
        .flowOn(Dispatchers.Default)                                         // 필터링과 매핑은 메인 스레드 밖에서
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), NoteListState())

    fun onIntent(intent: NoteListIntent) {
        when (intent) {
            is NoteListIntent.QueryChanged -> query.value = intent.query
            is NoteListIntent.ToggleSelect ->
                _selectedIds.update { if (intent.id in it) it - intent.id else it + intent.id }
            NoteListIntent.ClearSelection -> _selectedIds.value = emptySet()
        }
    }
}

private fun Note.toUi() = NoteUi(
    id = id,
    title = title,
    preview = content.take(120),
    updatedAt = updatedAt,
    syncStatus = syncStatus,
)
```

- 목록과 선택 상태가 **서로 다른 Flow**라서 선택이 바뀌어도 목록 상태는 다시 만들어지지 않는다.
- `combine` 안의 매핑은 `flowOn(Dispatchers.Default)`에서 실행된다. 항목이 수천 개여도 메인 스레드는 영향을 받지 않는다.
- 새 목록이 방출되면 `NoteUi` 인스턴스가 모두 새로 만들어지지만, `NoteUi`가 **안정**(`val`만 가진 data class)이라서 내용이 같은 행은 `equals()`로 skip된다. (6장)

<br>

# 12. 로컬 진단: Layout Inspector, 컴파일러 리포트, 트레이스

## 12-1. 증상별 도구

| 증상 | 도구 |
| --- | --- |
| 어떤 컴포저블이 얼마나 재구성/skip되는가 | **Layout Inspector**의 재구성 횟수 |
| 왜 skip되지 않는가 (불안정 타입) | **컴파일러 리포트** |
| 한 프레임이 어디서 오래 걸리는가 (컴포지션/레이아웃/그리기) | **시스템 트레이스**(Perfetto, Android Studio Profiler) |
| 어떤 컴포저블 함수가 실행되는가 | **Compose 트레이싱**(`runtime-tracing`)을 켠 트레이스 |
| 프레임이 끊긴 순간 | **JankStats**, `adb shell dumpsys gfxinfo <패키지> framestats` |
| 실제 사용자 기기의 지표 | **Play Console의 Android vitals** (느린 렌더링, 멈춘 프레임, 시작 시간) |

## 12-2. Layout Inspector

Android Studio의 Layout Inspector에서 컴포넌트 트리의 **재구성 횟수와 skip 횟수** 열을 켠다.

1. 앱을 실행하고 문제가 되는 동작(선택, 스크롤)을 한다.
2. 재구성 횟수가 비정상적으로 큰 컴포저블을 찾는다.
3. 한 동작에 **관련 없는 컴포저블**의 횟수가 올라가면 재구성 범위가 넓다는 뜻이다. (예: 항목 하나를 선택했는데 모든 행의 횟수가 증가)
4. skip 횟수가 많으면 skipping이 잘 동작하는 것이다.

이 도구는 **디버그 빌드에서도** 횟수 비교에 쓸 수 있다. 시간 측정에는 쓰지 않는다.

## 12-3. 간단한 재구성 로그

```kotlin
@Composable
fun RecompositionLogger(tag: String) {
    val count = remember { intArrayOf(0) }
    SideEffect {
        count[0]++
        Log.d("Recomposition", "$tag: ${count[0]}")
    }
}
// 의심되는 컴포저블 안에 임시로 호출하고, 확인한 뒤 제거한다
```

## 12-4. 컴파일러 리포트

```kotlin
// build.gradle.kts (app)
composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    metricsDestination = layout.buildDirectory.dir("compose_compiler")
}
```

```bash
./gradlew :app:assembleRelease
# build/compose_compiler/ 아래의 *-composables.txt, *-classes.txt, *-module.json
```

```text
// *-classes.txt: 클래스 안정성
unstable class NoteDto {
  stable val id: String
  unstable val tags: List<String>          <- 불안정한 프로퍼티
}
stable class NoteUi { ... }

// *-composables.txt: 컴포저블
restartable skippable scheme("[androidx.compose.ui.UiComposable]") fun NoteRow(
  stable note: NoteUi
  stable selectedIds: State<Set<String>>
  stable onClick: Function1<String, Unit>
)
```

| 확인할 것 | 의미 |
| --- | --- |
| 화면에 직접 전달되는 모델이 `unstable`인가 | 인스턴스가 자주 바뀌면 모든 행이 재구성될 수 있다 (6-3) |
| 불안정한 프로퍼티가 `List` 같은 컬렉션인가 | 6-5 참고. 필요할 때만 조치 |
| 큰 목록 행 컴포저블이 `skippable`인가 | Strong Skipping에서는 대부분 `skippable` |

## 12-5. 시스템 트레이스와 Compose 트레이싱

시스템 트레이스는 프레임별로 **컴포지션, 레이아웃, 그리기, 렌더링 스레드**의 소요 시간을 보여준다. `androidx.compose.runtime:runtime-tracing` 의존성을 디버그 계열에 추가하면 트레이스에 컴포저블 함수 이름이 표시되어, 컴포지션 구간에서 어떤 함수가 오래 걸리는지 알 수 있다. 코드의 특정 구간은 `androidx.tracing.trace("라벨") { ... }`로 직접 표시할 수 있다. 트레이스 해석에는 릴리스에 가까운 빌드(`benchmark` 변형)를 쓴다.

## 12-6. JankStats

```kotlin
class MainActivity : ComponentActivity() {
    private lateinit var jankStats: JankStats

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        jankStats = JankStats.createAndTrack(
            window,
            Dispatchers.Default.asExecutor(),
        ) { frameData ->
            if (frameData.isJank) Log.w("Jank", "$frameData")
        }
        /* setContent ... */
    }

    override fun onResume() { super.onResume(); jankStats.isTrackingEnabled = true }
    override fun onPause() { super.onPause(); jankStats.isTrackingEnabled = false }
}
```

현재 화면 이름을 `PerformanceMetricsState`에 기록하면 어느 화면에서 프레임이 끊겼는지 분석에 포함시킬 수 있다. 수집한 값은 분석 도구로 보내서 **실제 기기에서의 분포**를 본다. 버전별 API는 확인한다.

<br>

# 13. Macrobenchmark와 회귀 방지

## 13-1. Macrobenchmark란

앱을 **별도 프로세스**에서 실행하면서 UI 자동화로 시나리오를 수행하고, 프레임 타이밍과 시작 시간 같은 지표를 측정하는 도구다. 앱 코드가 최적화된 릴리스 유사 환경(`benchmark` 변형)에서 측정하므로 디버그 측정의 왜곡이 없다.

## 13-2. 모듈 구성

```kotlin
// :benchmark/build.gradle.kts
plugins {
    id("com.android.test")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.benchmark"
    targetProjectPath = ":app"
    defaultConfig { minSdk = 28 }
    buildTypes { create("benchmark") { isDebuggable = true; signingConfig = signingConfigs.getByName("debug") } }
}

dependencies {
    implementation("androidx.benchmark:benchmark-macro-junit4:<최신 버전>")
    implementation("androidx.test.ext:junit:<최신 버전>")
    implementation("androidx.test.uiautomator:uiautomator:<최신 버전>")
}
```

Baseline Profile 플러그인을 쓰면(14장) 앱 모듈에 `benchmark` 계열 변형이 자동으로 만들어진다. 새 프로젝트에서는 Android Studio의 **Baseline Profile Generator / Macrobenchmark 모듈 템플릿**으로 시작하는 것이 가장 쉽다.

## 13-3. UI 자동화가 목록을 찾을 수 있게

```kotlin
// 앱의 최상위 컴포저블: testTag를 리소스 ID로 노출 (UI Automator가 By.res로 찾을 수 있다)
Box(Modifier.semantics { testTagsAsResourceId = true }) {
    AppRoot()
}

// 목록
LazyColumn(modifier = Modifier.testTag("note_list")) { /* ... */ }
```

## 13-4. 스크롤 벤치마크

```kotlin
@RunWith(AndroidJUnit4::class)
class NoteListScrollBenchmark {

    @get:Rule
    val rule = MacrobenchmarkRule()

    @Test fun scroll_컴파일없음() = scroll(CompilationMode.None())          // 최악: JIT만
    @Test fun scroll_베이스라인프로파일() = scroll(CompilationMode.Partial())   // 프로파일이 있으면 적용

    private fun scroll(compilationMode: CompilationMode) = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(FrameTimingMetric()),
        compilationMode = compilationMode,
        startupMode = StartupMode.WARM,
        iterations = 10,
        setupBlock = {
            pressHome()
            startActivityAndWait()
        },
    ) {
        val list = device.findObject(By.res("note_list"))
        list.setGestureMargin(device.displayWidth / 5)      // 시스템 제스처 영역을 피한다
        repeat(3) { list.fling(Direction.DOWN); device.waitForIdle() }
        repeat(3) { list.fling(Direction.UP); device.waitForIdle() }
    }
}
```

## 13-5. 시작 벤치마크

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {

    @get:Rule
    val rule = MacrobenchmarkRule()

    @Test fun 콜드스타트_컴파일없음() = startup(CompilationMode.None())
    @Test fun 콜드스타트_베이스라인프로파일() = startup(CompilationMode.Partial())

    private fun startup(compilationMode: CompilationMode) = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(StartupTimingMetric()),
        compilationMode = compilationMode,
        startupMode = StartupMode.COLD,
        iterations = 10,
        setupBlock = { pressHome() },
    ) {
        startActivityAndWait()
    }
}
```

## 13-6. 지표 읽기

| 지표 | 의미 |
| --- | --- |
| `frameDurationCpuMs` (P50, P90, P95, P99) | 프레임 하나를 만드는 데 걸린 CPU 시간 분포. **P99가 최악의 끊김**을 보여준다 |
| `frameOverrunMs` | 프레임 예산을 넘긴 시간. 0 이하면 예산 안 |
| `timeToInitialDisplayMs` | 시작부터 첫 프레임이 표시되기까지 |
| `timeToFullDisplayMs` | `reportFullyDrawn()` 호출까지 (직접 호출해야 측정된다) |

| `CompilationMode` | 의미 | 쓰는 곳 |
| --- | --- | --- |
| `None()` | 설치 직후와 같은 상태 (AOT 없음) | **최악의 경우** 기준선. 프로파일 효과 비교 |
| `Partial()` | Baseline Profile이 있으면 그 경로만 컴파일 | 실제 사용자(Play 설치) 환경에 가장 가까움 |
| `Full()` | 앱 전체 AOT 컴파일 | 이론상 상한. 참고용 |

**`None()`과 `Partial()` 결과를 비교하면 Baseline Profile의 효과**를 수치로 확인할 수 있다.

## 13-7. 측정 환경

- **실제 기기**에서 측정한다. 에뮬레이터는 CPU/GPU 특성이 달라서 신뢰하기 어렵다.
- 배터리 절약 모드, 발열, 백그라운드 작업이 결과를 흔든다. 같은 상태로 반복한다.
- `iterations`를 충분히 주고 **분포**를 본다. 한 번의 평균은 의미가 작다.
- 앱의 `release`와 가까운 `benchmark` 변형(R8 적용, 디버그 서명)에서 측정한다.

## 13-8. 회귀 방지

| 방법 | 설명 |
| --- | --- |
| CI에서 벤치마크 실행 | 물리 기기 팜, Firebase Test Lab 등에서 주기적으로(예: 야간) |
| 결과를 JSON으로 저장하고 기준과 비교 | P50/P99, 시작 시간의 추세를 기록 |
| 기준 초과 시 알림 | PR마다 돌리기 부담스러우면 야간/릴리스 전에 |
| 수정 전/후를 같은 기기에서 비교 | 효과를 숫자로 남긴다 |

<br>

# 14. Baseline Profile, Startup Profile, R8

## 14-1. 왜 필요한가

앱은 설치 직후 대부분의 코드가 **컴파일되지 않은 상태**라서 처음 실행할 때 인터프리터와 JIT가 동작한다. 그래서 설치 직후의 첫 실행, 첫 스크롤이 느리다. **Baseline Profile**은 "자주 쓰는 코드 경로"의 목록으로, 설치 시점에 그 경로를 미리 AOT 컴파일하게 한다.

| 구분 | 역할 |
| --- | --- |
| **Baseline Profile** | 시작, 스크롤, 화면 전환 같은 핵심 사용자 여정(CUJ)의 코드를 미리 컴파일 |
| **Startup Profile** | 빌드 시점에 **시작에 쓰이는 클래스/메서드를 DEX 파일의 앞쪽에 모아서** 시작 속도를 추가로 개선 (R8 최적화와 난독화가 켜진 릴리스에서 동작) |
| Compose와 AndroidX 라이브러리의 프로파일 | 라이브러리가 자체 프로파일을 제공한다. **앱 자신의 코드**(화면, ViewModel, 내비게이션)는 앱이 만들어야 한다 |

## 14-2. 모듈 만들기

가장 쉬운 방법은 Android Studio의 **Baseline Profile Generator 모듈 템플릿**(Iguana, AGP 8.2 이상)이다. 템플릿이 모듈과 빌드 설정, 생성/벤치마크 테스트, 실행 구성을 만들어 준다. 템플릿을 쓸 수 없다면 Macrobenchmark 모듈에 Baseline Profile Gradle 플러그인을 직접 적용한다.

```kotlin
// :baselineprofile/build.gradle.kts  (com.android.test 모듈)
plugins {
    id("com.android.test")
    id("androidx.baselineprofile")
}

android {
    targetProjectPath = ":app"
}

baselineProfile {
    // 프로파일을 생성할 기기. Gradle Managed Device 또는 연결된 기기
    managedDevices += "pixel6Api31"
    useConnectedDevices = false
}
```

```kotlin
// :app/build.gradle.kts
plugins {
    id("com.android.application")
    id("androidx.baselineprofile")
}

dependencies {
    implementation("androidx.profileinstaller:profileinstaller:<최신 버전>")
    baselineProfile(project(":baselineprofile"))
}

baselineProfile {
    dexLayoutOptimization = true       // Startup Profile로 DEX 배치 최적화
}
```

## 14-3. 프로파일 생성 테스트

핵심 사용자 여정(CUJ)을 그대로 실행한다. **시작 경로는 `includeInStartupProfile = true`로 따로** 만든다. 시작과 무관한 여정을 Startup Profile에 포함하면 DEX 배치의 효과가 떨어진다.

```kotlin
@RunWith(AndroidJUnit4::class)
class BaselineProfileGenerator {

    @get:Rule
    val rule = BaselineProfileRule()

    /** 앱 시작 경로: Baseline Profile + Startup Profile 모두에 포함 */
    @Test
    fun startup() = rule.collect(
        packageName = "com.example.app",
        includeInStartupProfile = true,
    ) {
        pressHome()
        startActivityAndWait()
    }

    /** 일반 사용자 여정: Baseline Profile에만 포함 */
    @Test
    fun noteListJourney() = rule.collect(
        packageName = "com.example.app",
        includeInStartupProfile = false,
    ) {
        pressHome()
        startActivityAndWait()

        // 1. 목록 스크롤
        val list = device.findObject(By.res("note_list"))
        list.setGestureMargin(device.displayWidth / 5)
        repeat(3) { list.fling(Direction.DOWN); device.waitForIdle() }

        // 2. 상세 진입과 복귀
        device.findObject(By.res("note_row_0")).click()
        device.waitForIdle()
        device.pressBack()

        // 3. 탭 전환
        device.findObject(By.text("설정")).click()
        device.waitForIdle()
    }
}
```

## 14-4. 생성, 포함, 확인

```bash
./gradlew :app:generateBaselineProfile              # 프로파일 생성
# 결과: app/src/<variant>/generated/baselineProfiles/baseline-prof.txt
```

1. 생성된 `baseline-prof.txt`를 **버전 관리에 포함**한다.
2. 빌드할 때 AGP가 프로파일을 앱에 포함시킨다. (`profileinstaller`가 Play 외 설치에서도 프로파일을 적용한다.)
3. **13장의 벤치마크로 `None()`과 `Partial()`을 비교**해서 효과를 확인한다.
4. 화면이 크게 바뀌거나 CUJ가 늘면 **다시 생성**한다. 릴리스마다 자동 생성하도록 CI에 넣는 것이 이상적이다.

| 배포 경로 | 프로파일 적용 |
| --- | --- |
| Google Play 설치 | Play가 클라우드 프로파일과 함께 설치 시점에 적용 |
| 직접 설치(APK, 내부 배포) | `profileinstaller`가 첫 실행 이후 적용 |

## 14-5. R8과 릴리스 설정

Baseline Profile과 Startup Profile의 효과는 **R8로 최적화/난독화한 릴리스 빌드**를 전제로 한다.

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro",
            )
        }
    }
}
```

| 항목 | 주의 |
| --- | --- |
| Baseline Profile 플러그인 | 프로파일 **생성용 변형**에서 난독화와 최적화를 알아서 조정한다. 플러그인을 쓰지 않으면 생성 시 `-dontobfuscate`, `-dontoptimize`를 직접 적용해야 한다 |
| Startup Profile (DEX 배치 최적화) | 릴리스가 **난독화되고 R8 전체 최적화**가 켜져 있어야 동작 |
| keep 규칙 | 리플렉션/직렬화에 쓰는 클래스(Retrofit 모델, Gson 등)는 keep 규칙이 필요하다. **성능 측정을 위해 minify를 끄고 측정하지 않는다.** 릴리스와 다른 코드가 측정되고, R8이 깨뜨리는 문제도 놓친다 |
| 릴리스 검증 | R8을 켠 릴리스 빌드로 주요 화면을 실행해서 크래시가 없는지 확인 |

## 14-6. 시작 시간에 영향을 주는 앱 코드

Baseline Profile은 "코드를 빨리 실행"하게 해 줄 뿐, **시작할 때 하는 일 자체**를 줄이지는 않는다.

| 항목 | 점검 |
| --- | --- |
| `Application.onCreate` | 무거운 초기화(SDK, DB, 로깅)를 첫 화면 이후로 미룬다. 필수 초기화만 남긴다 |
| 라이브러리 초기화 | App Startup 라이브러리로 **지연 초기화**를 설정 |
| `runBlocking` | 메인 스레드에서 DataStore를 동기 읽기하면 시작이 지연된다. (앞선 문서의 일부 예제가 이 방식을 쓴다. 시작 시간을 **측정해서** 문제가 되면 비동기 + 스플래시 대기 또는 SharedPreferences 사본을 쓴다) |
| 첫 화면 | 네트워크 응답을 기다리지 않고 로컬 데이터로 먼저 그린다 (오프라인 우선) |
| `reportFullyDrawn()` | 첫 화면이 실제로 사용 가능해진 시점에 호출해서 `timeToFullDisplay`를 측정 |
| 스플래시 | 저장소를 읽는 동안만 유지하고, 네트워크를 기다리지 않는다 |

<br>

# 15. 흔한 실수

## 15-1. 디버그 빌드로 성능을 판단

디버그는 R8도 JIT 안정화도 없어서 실제보다 훨씬 느리다. 릴리스(R8) 계열 빌드에서 측정한다.

## 15-2. 측정 없이 `@Stable`을 붙이거나 컬렉션을 `ImmutableList`로 일괄 변경

Strong Skipping이 기본인 환경에서 불필요한 경우가 많고, 큰 목록에서는 요소 비교 때문에 오히려 느려질 수 있다. 리포트와 Layout Inspector로 문제를 확인한 뒤에 한다.

## 15-3. 어노테이션으로 거짓 약속

내부가 바뀌는 클래스를 `@Immutable`로 선언하면 화면이 갱신되지 않는다. 안정성 어노테이션은 equals 기반 비교가 안전하다는 약속이다.

## 15-4. Lazy 목록에 `key`와 `contentType`을 주지 않음

항목이 이동하면 모든 항목이 재구성되고, 항목 안의 상태가 엉킨다. 고유하고 Bundle에 저장 가능한 `key`를 주고, 여러 종류가 섞이면 `contentType`도 준다.

## 15-5. key로 인덱스나 `hashCode()`를 사용

항목의 이동, 삽입, 필터링에서 바뀐다. 도메인의 고유 id를 쓴다.

## 15-6. 컴포저블 본문에서 정렬, 필터링, 포매터 생성

재구성마다 반복된다. DB/ViewModel로 옮기거나 `remember(입력)`으로 감싼다.

## 15-7. 상위에서 상태를 읽어 값으로 내려보냄

스크롤 오프셋을 값으로 넘기면 그 값이 바뀔 때마다 상위 전체가 재구성된다. 람다로 넘겨서 필요한 곳에서 읽는다.

## 15-8. 고빈도 State를 값 버전 Modifier에 전달

`Modifier.offset(dp)`, `background(color)`는 컴포지션에서 값을 읽는다. 람다 버전(`offset { }`, `drawBehind { }`, `graphicsLayer { }`)을 쓴다.

## 15-9. `derivedStateOf` 오용

안에서 읽는 State의 값을 `remember`의 key로 넘기거나, `list.size` 같은 사소한 조건을 감싼다. 둘 다 이득이 없거나 오히려 손해다.

## 15-10. Backwards write

컴포지션 중에 이미 읽은 상태에 쓰면 무한 재구성이 일어난다. 상태 변경은 이벤트나 효과에서 한다.

## 15-11. 선택 여부를 항목 모델에 복사

`notes.map { it.copy(selected = ...) }`는 선택이 바뀔 때마다 모든 항목을 새 객체로 만든다. 선택은 목록 밖의 별도 상태로 둔다.

## 15-12. `state` 전체를 하위 컴포저블까지 전달

어떤 값이 바뀌어도 모든 하위 컴포저블의 입력이 바뀐다. 필요한 값만 파라미터로 전달한다.

## 15-13. `collectAsState()` 사용

화면이 보이지 않아도 수집을 계속한다. `collectAsStateWithLifecycle()`을 쓴다.

## 15-14. 항목마다 `LocalContext.current`, Flow 수집, `BoxWithConstraints`

항목 수만큼 반복된다. 목록 위에서 한 번만 읽거나 만들어서 내려준다.

## 15-15. 작은 목록에 LazyColumn, 큰 목록에 Column + forEach

작은 고정 목록은 `Column`이 가볍고, 큰 목록은 Lazy여야 한다.

## 15-16. 0 크기 항목, 같은 방향의 스크롤 중첩

0 크기 항목은 Lazy가 모든 항목을 한꺼번에 구성하게 하고, 같은 방향 스크롤 중첩은 예외를 일으킨다. 높이를 고정하고 하나의 Lazy 목록으로 합친다.

## 15-17. `Modifier.composed` 남용

항목마다 컴포지션을 실행한다. `Modifier.then`과 `Modifier.Node`로 만든다.

## 15-18. Baseline Profile 생성 후 검증하지 않음

`None()`과 `Partial()` 벤치마크 비교 없이 효과를 가정한다. 비교해서 수치로 확인하고, CUJ가 바뀌면 다시 생성한다.

## 15-19. 시작 경로와 일반 여정을 섞어서 Startup Profile에 포함

DEX 배치 효과가 떨어진다. 시작 경로만 `includeInStartupProfile = true`로 따로 만든다.

## 15-20. 성능 측정을 위해 minify를 끄고 측정

릴리스와 다른 코드를 측정하고, R8이 일으키는 문제를 놓친다. R8을 켠 상태로 측정하고 keep 규칙을 정리한다.

## 15-21. 에뮬레이터, 배터리 절약 모드, 한 번의 측정으로 결론

노이즈가 크다. 실제 기기에서 같은 조건으로 반복 측정하고 분포(P50, P99)를 본다.

## 15-22. `Application.onCreate`에서 무거운 초기화와 `runBlocking`

Baseline Profile로도 줄지 않는 시작 비용이다. 필수만 남기고 지연 초기화한다.

## 15-23. 최적화 후 회귀 방지가 없음

몇 달 뒤 같은 문제가 돌아온다. 벤치마크를 CI에 넣고 기준과 비교한다.

<br>

# 16. 전체 예제 (복붙용)

## 16-1. 모델 / 계약

```kotlin
// UI 모듈(Compose 컴파일러 적용): 모든 프로퍼티가 val + 안정 타입 -> 자동으로 안정
data class NoteUi(
    val id: String,
    val title: String,
    val preview: String,
    val updatedAt: Long,
    val syncStatus: NoteSyncStatus,
)

// NoteListState, NoteListIntent, NoteListViewModel -> 11장
```

## 16-2. 코드 위치

| 코드 | 위치 |
| --- | --- |
| 람다 Modifier, `drawBehind`, `graphicsLayer` | 5-4 |
| `derivedStateOf` / `computedStateOf` | 5-5 |
| 안정 UI 모델, 안정성 설정 파일 | 6-4 |
| `remember`와 포매터 | 7장 |
| `key`, `contentType`, `cacheWindow` | 8장 |
| 선택 상태 분리, 검색 입력 | 9장 |
| `NoteListViewModel` | 11-4 |
| Macrobenchmark | 13장 |
| Baseline Profile 생성기, R8 | 14장 |

## 16-3. 최적화된 목록 화면

```kotlin
@Composable
fun NoteListScreen(
    onOpenNote: (String) -> Unit,
    viewModel: NoteListViewModel = hiltViewModel(),
) {
    val state by viewModel.state.collectAsStateWithLifecycle()                 // 생명주기 인식
    val selectedIds = viewModel.selectedIds.collectAsStateWithLifecycle()      // State 객체만 들고, 값은 행에서 읽는다

    val listState = rememberLazyListState()
    val scope = rememberCoroutineScope()

    // 스크롤마다 재구성되지 않고, 불리언이 바뀔 때만 (Compose 1.13 미만이면 derivedStateOf)
    val showScrollToTop by remember { computedStateOf { listState.firstVisibleItemIndex > 0 } }

    // 목록 위에서 한 번만 만들어 내려준다
    val locale = rememberCurrentLocale()
    val dateFormatter = remember(locale) {
        DateTimeFormatter.ofLocalizedDate(FormatStyle.MEDIUM).withLocale(locale)
    }

    // 항목 값에 의존하지 않는 핸들러를 한 번만 만든다
    val onToggleSelect = remember(viewModel) {
        { id: String -> viewModel.onIntent(NoteListIntent.ToggleSelect(id)) }
    }

    Box(Modifier.fillMaxSize()) {
        Column(Modifier.fillMaxSize()) {
            NoteSearchBar(onQueryChange = { viewModel.onIntent(NoteListIntent.QueryChanged(it)) })

            LazyColumn(
                state = listState,
                contentPadding = PaddingValues(vertical = 8.dp),
                modifier = Modifier.fillMaxSize().testTag("note_list"),          // 벤치마크용
            ) {
                item(key = "sync_banner", contentType = "banner") { SyncBanner() }

                items(
                    items = state.notes,
                    key = { it.id },
                    contentType = { "note" },
                ) { note ->
                    NoteRow(
                        note = note,
                        dateFormatter = dateFormatter,
                        selectedIds = selectedIds,
                        onClick = onOpenNote,
                        onLongClick = onToggleSelect,
                        modifier = Modifier.animateItem(),
                    )
                }
            }
        }

        AnimatedVisibility(
            visible = showScrollToTop,
            modifier = Modifier.align(Alignment.BottomEnd).padding(16.dp),
        ) {
            ScrollToTopButton(onClick = { scope.launch { listState.animateScrollToItem(0) } })
        }
    }
}
```

## 16-4. 행

```kotlin
@OptIn(ExperimentalFoundationApi::class)
@Composable
fun NoteRow(
    note: NoteUi,
    dateFormatter: DateTimeFormatter,
    selectedIds: State<Set<String>>,
    onClick: (String) -> Unit,
    onLongClick: (String) -> Unit,
    modifier: Modifier = Modifier,
) {
    // 이 행의 선택 여부(Boolean)가 바뀔 때만 이 행이 다시 구성된다
    val selected by remember(note.id, selectedIds) { derivedStateOf { note.id in selectedIds.value } }

    // 입력이 같으면 결과도 같다
    val dateText = remember(note.updatedAt, dateFormatter) {
        dateFormatter.format(Instant.ofEpochMilli(note.updatedAt).atZone(ZoneId.systemDefault()))
    }

    ListItem(
        headlineContent = { Text(note.title, maxLines = 1, overflow = TextOverflow.Ellipsis) },
        supportingContent = { Text(note.preview, maxLines = 2, overflow = TextOverflow.Ellipsis) },
        trailingContent = { Text(dateText, style = MaterialTheme.typography.labelSmall) },
        colors = ListItemDefaults.colors(
            containerColor = if (selected) MaterialTheme.colorScheme.secondaryContainer else Color.Transparent,
        ),
        modifier = modifier.combinedClickable(
            onClick = { onClick(note.id) },
            onLongClick = { onLongClick(note.id) },
        ),
    )
}
```

## 16-5. 최상위: 벤치마크가 찾을 수 있게

```kotlin
setContent {
    AppTheme {
        Box(Modifier.semantics { testTagsAsResourceId = true }) {   // testTag를 리소스 ID로 노출
            AppRoot(spec = rememberAdaptiveSpec())
        }
    }
}
```

## 16-6. Gradle 설정 (요약)

```kotlin
// build.gradle.kts (app)
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.plugin.compose")
    id("androidx.baselineprofile")
}

android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
        }
    }
}

composeCompiler {
    // 필요할 때만: 리포트 생성, 다른 모듈 모델의 안정성 선언
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    metricsDestination = layout.buildDirectory.dir("compose_compiler")
    // stabilityConfigurationFiles.add(rootProject.layout.projectDirectory.file("stability_config.conf"))
}

baselineProfile {
    dexLayoutOptimization = true
}

dependencies {
    implementation("androidx.profileinstaller:profileinstaller:<최신 버전>")
    baselineProfile(project(":baselineprofile"))

    implementation("androidx.lifecycle:lifecycle-runtime-compose:<최신 버전>")
    implementation("androidx.hilt:hilt-navigation-compose:<최신 버전>")

    // 디버그에서 컴포저블 이름을 트레이스에 표시
    debugImplementation("androidx.compose.runtime:runtime-tracing:<최신 버전>")

    // 현장 지표(선택)
    implementation("androidx.metrics:metrics-performance:<최신 버전>")
}
```

## 16-7. 수정 전후 체크리스트

| 증상 | 확인 | 수정 |
| --- | --- | --- |
| 스크롤이 끊긴다 | 컴포지션이 매 프레임 일어나는가 | 상태 읽기를 늦춘다 (5장), `derivedStateOf`/`computedStateOf` |
| 항목 하나를 바꿨는데 전체가 갱신된다 | Layout Inspector 재구성 횟수 | 안정 UI 모델, `key`, 선택 상태 분리 (6, 8, 9장) |
| 목록이 이동할 때 깜빡이거나 느리다 | `key` 유무 | 고유 `key`, `animateItem()` |
| 키 입력이 느리다 | 입력이 화면 전체를 재구성하는가 | 입력 상태를 입력창에 한정, `debounce` (9-3) |
| 처음 실행과 첫 스크롤만 느리다 | `None()` vs `Partial()` 벤치마크 | Baseline Profile 생성 (14장) |
| 앱 시작이 느리다 | 콜드 스타트 벤치마크, `Application.onCreate` | 지연 초기화, Startup Profile, `runBlocking` 제거 |
| 디버그에서만 느리다 | 릴리스(R8)에서 재측정 | 수정하지 않는다 |

<br>

# 정리

1. Compose 성능은 직관이 아니라 **측정**으로 다룬다. 릴리스(R8) 계열 빌드에서 사용자 시나리오(CUJ)를 반복 측정하고, 프레임 시간의 분포(P50, P99)를 본다. 디버그 빌드의 느림은 실제가 아니다. 원인은 불필요한 재구성, 컴포지션 중의 비싼 계산, 레이아웃/그리기 비용, 실행 초기 비용(JIT)의 네 가지로 나눠서 각각 알맞은 도구와 수정을 적용한다.
2. 상태는 **필요한 곳에서, 필요한 단계에서만 읽는다.** 자주 바뀌는 값(스크롤 오프셋, 애니메이션)은 람다로 넘기고, 위치와 색 같은 시각 속성은 `offset { }`, `graphicsLayer { }`, `drawBehind { }`처럼 레이아웃/그리기 단계에서 읽어서 컴포지션을 건너뛴다. 조건만 필요하면 `derivedStateOf`(Compose 1.13 이상은 가벼운 조건에 `computedStateOf`)를 쓰고, 컴포지션 중에 상태에 쓰는 backwards write를 하지 않는다.
3. Kotlin 2.0.20부터 기본인 **Strong Skipping**에서는 불안정한 파라미터도 `===`로 비교해서 skip하고 람다도 자동으로 기억한다. 그래도 Room처럼 **새 인스턴스를 매번 만드는 데이터**는 불안정한 타입이면 모든 항목이 재구성된다. UI 모델을 Compose 모듈에 `val`만 가진 data class로 두면 `equals`로 비교되어 바뀐 항목만 재구성된다. 안정성 어노테이션과 `ImmutableList`는 측정 뒤에 필요할 때만 쓰고, 큰 목록에서는 요소 비교 비용에 주의한다.
4. 컴포지션 안에서 하는 계산을 줄인다. 정렬, 필터링, 매핑은 DB와 ViewModel(`flowOn(Dispatchers.Default)`)에서 하고, 비싼 객체(포매터)는 한 번만 만들어 `remember`한다. `remember`의 key는 매번 비교되므로 큰 컬렉션을 key로 쓰는 사소한 계산은 오히려 손해다.
5. LazyColumn에는 **고유하고 Bundle에 저장 가능한 `key`**와, 여러 종류가 섞일 때 **`contentType`**을 준다. `itemsIndexed`, 목록 위에서의 공유 값 hoist, 작은 목록의 `Column`, 높이가 고정된 항목, 단일 Lazy 목록, 항목에서 `BoxWithConstraints`와 `IntrinsicSize` 회피를 지킨다. 항목이 뷰포트의 절반보다 큰 목록에서만 `cacheWindow`의 앞쪽 범위를 키운다.
6. 선택, 진행률, 검색 입력 같은 **빈번하게 바뀌는 값은 일반 UiState와 분리**한다. 선택은 별도 `StateFlow`로 두고 행에서 자기 행의 결과만 `derivedStateOf`로 읽으며, 진행률은 `sample`로 빈도를 줄여 그리기 단계에서 읽고, 입력 중인 텍스트는 입력창에 두고 확정된 검색어만 ViewModel로 보낸다. 항목 인스턴스를 `copy`로 모두 새로 만들지 않는다.
7. 진단은 Layout Inspector의 재구성 횟수, 컴파일러 리포트(불안정 타입), 시스템 트레이스와 Compose 트레이싱, JankStats, Play Console의 Android vitals를 증상에 맞게 쓴다. 회귀 방지는 Macrobenchmark(`FrameTimingMetric`, `StartupTimingMetric`)로 하고, 실제 기기에서 `CompilationMode.None()`과 `Partial()`을 비교해서 Baseline Profile의 효과를 숫자로 확인한다.
8. 처음 실행과 첫 스크롤의 느림은 **Baseline Profile**로 줄인다. 모듈 템플릿으로 시작해서 시작 경로(`includeInStartupProfile = true`)와 일반 여정을 나눠 생성하고, 생성한 `baseline-prof.txt`를 버전 관리에 포함하며 CUJ가 바뀌면 다시 만든다. 효과는 R8로 최적화·난독화한 릴리스를 전제로 하고, `Application.onCreate`의 무거운 초기화와 `runBlocking` 같은 시작 비용은 프로파일로 사라지지 않으므로 따로 줄인다.
9. 흔한 실수는 디버그 빌드로 판단, 측정 없는 `@Stable`과 `ImmutableList` 일괄 변경, `key`와 `contentType` 누락, 본문에서의 정렬과 포매터 생성, 상위에서 상태를 읽어 값으로 전달, 값 버전 Modifier, 선택 상태를 항목에 복사, `state` 전체 전달, `collectAsState`, 항목마다 `BoxWithConstraints`, Baseline Profile 검증 누락, minify를 끄고 측정, 회귀 방지 부재다.
