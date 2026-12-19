# 적응형 레이아웃: WindowSizeClass, 폴더블 / 태블릿, 목록-상세

## 목차

1. 개요: 왜 적응형 레이아웃이 필요한가
2. 전체 구조와 구성 요소
3. 가장 기본적인 구현
4. 상태 설계: 진실의 원천은 창 크기 정보 하나
5. Window Size Class와 Posture
6. 매니페스트와 Android 16 대응
7. 적응형 내비게이션: NavigationSuiteScaffold
8. 목록-상세 레이아웃
9. 목록-상세와 Navigation, 딥링크, 보조 패널
10. 한 화면 안의 적응: 폭 제한, 그리드, 폼, 시트
11. 상태 보존: 창 크기 변경과 Activity 재생성
12. 입력 방식과 접근성: 키보드, 마우스, 폰트 스케일
13. MVI에서의 상태 관리
14. 테스트
15. 흔한 실수
16. 전체 예제 (복붙용)

<br>

# 1. 개요: 왜 적응형 레이아웃이 필요한가

"폰 화면을 키운 것"을 태블릿 지원이라고 부르던 시기는 지났다. 앱이 실행되는 창의 크기는 기기의 종류가 아니라 **그 순간 사용자가 쓰는 방식**에 따라 정해지고, 앱의 수명 동안 계속 바뀐다.

1. 같은 기기에서도 창 크기가 바뀐다. 폴더블을 펴고 접을 때, 태블릿에서 분할 화면이나 자유 창으로 쓸 때, 폰을 회전할 때 창의 폭과 높이가 달라진다.
2. 방향과 크기 제한이 사라지고 있다. Android 16부터는 큰 화면에서 `screenOrientation`, `resizeableActivity`, 종횡비 제한을 플랫폼이 무시한다. 세로 고정에 의존하던 앱은 가로 화면에서 늘어나거나 깨진다.
3. 큰 화면에서 폰 UI를 그대로 늘리면 **한 줄이 1000dp 가까이 되는 텍스트, 화면 가장자리까지 늘어난 버튼, 텅 빈 여백**이 생긴다.
4. 크기가 바뀔 때 상태가 사라진다. 방향 전환이나 리사이즈에서 Activity가 재생성되면 선택 항목, 스크롤 위치, 입력 중인 텍스트가 초기화된다.

해결 원칙은 네 가지다.

- **기기가 아니라 창 크기로 판단한다.** `isTablet` 같은 분기를 쓰지 않고 Window Size Class(compact / medium / expanded / large)를 쓴다.
- **레이아웃 결정은 한 곳에서 한다.** 창 정보를 `AdaptiveSpec` 하나로 정리해서 화면에 내려주고, 화면마다 breakpoint를 따로 계산하지 않는다.
- **같은 상태를 다른 배치로 보여준다.** 창 크기는 데이터가 아니라 표현이다. ViewModel의 상태를 바꾸지 않고, UI가 같은 상태를 한 패널로 또는 두 패널로 그린다.
- **상태는 크기 변화를 견디게 둔다.** 선택 항목, 스크롤, 입력 값은 ViewModel 또는 `rememberSaveable`에 있어야 한다.

데이터 흐름은 다음과 같다.

```text
창 크기 / 자세(posture)  ->  AdaptiveSpec (한 곳에서 계산)  ->  화면은 spec만 읽는다
                                                                |
   NavigationSuiteScaffold: 하단 바 / 레일 / 드로어  <------------+
   ListDetailPaneScaffold : 한 패널 / 두 패널 / 세 패널  <---------+

ViewModel(비즈니스 상태)는 창 크기를 모른다. 같은 상태를 UI가 배치만 바꿔서 보여준다.
```

이 문서는 **Compose Material 3 Adaptive 라이브러리**를 기준으로 한다. 이 라이브러리의 일부 API는 아직 `@ExperimentalMaterial3AdaptiveApi`이므로 버전에 따라 시그니처가 달라질 수 있다. 사용하는 버전의 문서를 확인한다.

<br>

# 2. 전체 구조와 구성 요소

## 2-1. 라이브러리 계층

| 아티팩트 | 제공하는 것 |
| --- | --- |
| `androidx.compose.material3.adaptive:adaptive` | `currentWindowAdaptiveInfo()`, 창 크기 클래스, `Posture`, 힌지 정보 같은 기본 블록 |
| `androidx.compose.material3.adaptive:adaptive-layout` | `ListDetailPaneScaffold`, `SupportingPaneScaffold` 같은 멀티 패널 레이아웃 |
| `androidx.compose.material3.adaptive:adaptive-navigation` | 패널 사이를 이동하는 navigator, `NavigableListDetailPaneScaffold` (뒤로 가기, 예측 뒤로 가기 포함) |
| `androidx.compose.material3:material3-adaptive-navigation-suite` | `NavigationSuiteScaffold` (하단 바 / 레일 / 드로어 자동 전환) |

가장 많은 기능을 가진 상위 계층(`Navigable...`)에서 시작하고, 동작을 바꿔야 할 때만 한 단계씩 내려간다.

## 2-2. 구성 요소

| 구성 요소 | 역할 |
| --- | --- |
| `AdaptiveSpec` | 창 크기, 높이, 자세를 앱 규칙(여백, 최대 폭, 격자 크기)으로 정리한 값 |
| `rememberAdaptiveSpec()` | 라이브러리의 창 정보를 `AdaptiveSpec`으로 변환 |
| `NavigationSuiteScaffold` | 창 크기에 따라 내비게이션 UI(바 / 레일 / 드로어)를 자동으로 바꾸는 스캐폴드 |
| `NavigableListDetailPaneScaffold` | 한 패널 ↔ 두 패널을 자동 전환하는 목록-상세 |
| navigator | 어떤 패널에 어떤 항목이 보이는지(선택 상태)와 뒤로 가기를 관리 |
| ViewModel | 비즈니스 상태 (창 크기를 모른다) |

## 2-3. 예시 앱

이전 문서의 메모 앱을 이어서 쓴다. 바텀 탭(메모 / 즐겨찾기 / 설정)과 메모 목록-상세가 있다.

```text
Compact   (폰 세로)       : 하단 바 + 목록만 -> 항목을 누르면 상세로 이동
Medium    (폴더블/소형 태블릿): 레일 + (기본 한 패널)
Expanded  (태블릿 가로)    : 레일 + 목록 | 상세 (두 패널)
Large     (큰 태블릿/데스크톱): 레일/드로어 + 목록 | 상세 (+ 보조 패널)
```

<br>

# 3. 가장 기본적인 구현

화면 폭을 보고 태블릿이면 두 패널로 나누는 가장 흔한 형태다.

```kotlin
@Composable
fun NotesScreen() {
    val isTablet = LocalConfiguration.current.screenWidthDp >= 600

    if (isTablet) {
        Row(Modifier.fillMaxSize()) {
            NoteList(Modifier.width(360.dp))
            NoteDetail(Modifier.weight(1f))
        }
    } else {
        NoteList(Modifier.fillMaxSize())
    }
}
```

```xml
<activity android:name=".MainActivity"
    android:screenOrientation="portrait" ... />
```

동작은 하지만 곧 문제가 보인다.

- `isTablet`은 **기기 종류가 아니라 창 폭**이다. 태블릿을 분할 화면(절반 폭)으로 쓰면 폰 레이아웃이 되고, 큰 폰의 가로 모드나 폴더블의 펼친 화면은 기준선 근처에서 애매해진다. 600dp 한 줄로는 medium, expanded, large를 구분할 수 없다.
- `screenWidthDp`는 앱 창이 아니라 설정 값이라서 일부 멀티 윈도우 상황에서 실제 창 크기와 다를 수 있다.
- 세로 고정(`screenOrientation`)은 Android 16 대상 앱의 큰 화면에서 **무시된다.** 가로 화면에서 UI가 늘어나고, 스크롤이 없는 레이아웃은 버튼이 화면 밖으로 밀려난다.
- 360dp 같은 **고정 폭**은 창이 커지거나 작아지면 어색하다.
- 두 패널에서 어떤 항목이 선택되었는지 저장하는 곳이 없다. 회전하거나 폴더블을 접으면 선택이 사라지고, 접은 상태에서 상세로 가는 뒤로 가기 동작도 직접 만들어야 한다.
- 목록-상세 분기를 화면마다 이런 식으로 직접 쓰면 기준선이 제각각이 된다.

이후 챕터는 이 구조를 하나씩 바꿔 나간다.

<br>

# 4. 상태 설계: 진실의 원천은 창 크기 정보 하나

## 4-1. 창 크기 판단을 흩뿌리면 안 되는 이유

```kotlin
// 안티패턴: 화면마다 따로 계산
@Composable fun NoteListScreen() { val wide = LocalConfiguration.current.screenWidthDp > 600 ... }
@Composable fun SettingsScreen() { val wide = LocalConfiguration.current.screenWidthDp >= 720 ... }
@Composable fun ProfileScreen() { val tablet = LocalConfiguration.current.smallestScreenWidthDp >= 600 ... }
```

- 같은 창에서 화면마다 다르게 판단한다. (한 화면은 두 패널인데 다른 화면은 한 패널)
- breakpoint를 바꾸려면 모든 화면을 고쳐야 한다.
- 단위 테스트가 어렵다.

## 4-2. 규칙

| 규칙 | 이유 |
| --- | --- |
| 창 정보는 **최상위에서 한 번** 읽는다 | `currentWindowAdaptiveInfo()`를 화면마다 호출하지 않는다 |
| 읽은 값은 **`AdaptiveSpec`** 으로 정리해서 내려준다 | breakpoint와 앱 규칙(여백, 최대 폭, 열 수)을 한 곳에서 관리 |
| 화면은 spec을 **파라미터로 받는다** | 프리뷰와 테스트에서 값만 바꿔 넣을 수 있다 |
| 레이아웃 정보는 **ViewModel 상태에 넣지 않는다** | ViewModel은 창 크기를 모르고, 같은 상태를 다른 배치로 보여줄 뿐이다 (13장) |

## 4-3. 무엇이 어디에 있는가

| 정보 | 위치 | 이유 |
| --- | --- | --- |
| 창 폭/높이 클래스, 자세 | UI에서 파생 (`AdaptiveSpec`) | 플랫폼이 알려주는 값. 저장하거나 복사하지 않는다 |
| 선택된 항목(`noteId`) | navigator (`rememberSaveable` 기반) | 두 패널을 오가는 UI 상태. 크기가 바뀌어도 유지 |
| 목록 데이터 | ViewModel / 저장소 | 비즈니스 상태 |
| 스크롤 위치 | scaffold **바깥**에서 `rememberLazyListState()` | 패널 구성이 바뀌어도 유지 (11장) |

<br>

# 5. Window Size Class와 Posture

## 5-1. Window Size Class

창의 폭과 높이를 각각 분류한다. 폭이 높이보다 중요한 경우가 대부분이다.

| 폭 클래스 | 범위 | 대표 상황 |
| --- | --- | --- |
| Compact | 600dp 미만 | 세로 폰 |
| Medium | 600dp 이상 840dp 미만 | 세로 태블릿, 세로로 펼친 폴더블 |
| Expanded | 840dp 이상 1200dp 미만 | 가로 태블릿, 가로로 펼친 폴더블 |
| Large | 1200dp 이상 1600dp 미만 | 큰 태블릿 |
| Extra-large | 1600dp 이상 | 데스크톱 디스플레이, 연결된 외부 모니터 |

| 높이 클래스 | 범위 | 대표 상황 |
| --- | --- | --- |
| Compact | 480dp 미만 | 가로 폰 |
| Medium | 480dp 이상 900dp 미만 | 대부분의 폰 세로, 태블릿 가로 |
| Expanded | 900dp 이상 | 세로 태블릿 |

**Window Size Class는 기기의 종류가 아니라 앱이 쓸 수 있는 창의 크기다.** 같은 태블릿도 분할 화면에서는 compact가 될 수 있고, 폴더블은 접고 펼 때마다 달라진다. `isTablet` 같은 로직에 쓰지 않는다.

Large와 Extra-large는 WindowManager 1.5와 Compose adaptive 라이브러리에서 추가된 구간이고, `currentWindowAdaptiveInfo(supportLargeAndXLargeWidth = true)`로 켠다.

## 5-2. 창 정보 읽기

```kotlin
val adaptiveInfo = currentWindowAdaptiveInfo(supportLargeAndXLargeWidth = true)
val windowSizeClass = adaptiveInfo.windowSizeClass
val posture = adaptiveInfo.windowPosture

if (windowSizeClass.isWidthAtLeastBreakpoint(WindowSizeClass.WIDTH_DP_EXPANDED_LOWER_BOUND)) {
    // 창 폭이 840dp 이상
}
```

`isWidthAtLeastBreakpoint`로 "이 폭 **이상**인가"를 묻는 방식이 `when` 분기에서 가장 읽기 쉽다. 사용하는 라이브러리 버전의 상수 이름(`WIDTH_DP_MEDIUM_LOWER_BOUND`, `WIDTH_DP_EXPANDED_LOWER_BOUND`, `WIDTH_DP_LARGE_LOWER_BOUND`, `HEIGHT_DP_MEDIUM_LOWER_BOUND`)을 확인한다.

## 5-3. AdaptiveSpec

```kotlin
enum class WidthTier { Compact, Medium, Expanded, Large }    // Large에는 Extra-large를 포함

@Immutable
data class AdaptiveSpec(
    val width: WidthTier,
    val isHeightCompact: Boolean,     // 가로로 눕힌 폰
    val isTabletop: Boolean,          // 폴더블이 반쯤 접힌 탁상 자세
) {
    val isAtLeastMedium: Boolean get() = width >= WidthTier.Medium
    val isAtLeastExpanded: Boolean get() = width >= WidthTier.Expanded

    /** 화면 좌우 여백 */
    val horizontalPadding: Dp
        get() = when (width) {
            WidthTier.Compact -> 16.dp
            WidthTier.Medium -> 24.dp
            WidthTier.Expanded, WidthTier.Large -> 32.dp
        }

    /** 텍스트 중심 콘텐츠가 이보다 넓어지지 않게 한다. Compact는 제한하지 않는다 */
    val contentMaxWidth: Dp
        get() = if (width == WidthTier.Compact) Dp.Unspecified else 840.dp

    /** 카드/썸네일 격자에서 한 칸의 최소 폭 */
    val gridMinCellWidth: Dp
        get() = if (width == WidthTier.Compact) 160.dp else 200.dp

    companion object {
        fun from(windowSizeClass: WindowSizeClass, isTabletop: Boolean): AdaptiveSpec = AdaptiveSpec(
            width = windowSizeClass.toWidthTier(),
            isHeightCompact = !windowSizeClass.isHeightAtLeastBreakpoint(WindowSizeClass.HEIGHT_DP_MEDIUM_LOWER_BOUND),
            isTabletop = isTabletop,
        )
    }
}

fun WindowSizeClass.toWidthTier(): WidthTier = when {
    isWidthAtLeastBreakpoint(WindowSizeClass.WIDTH_DP_LARGE_LOWER_BOUND) -> WidthTier.Large
    isWidthAtLeastBreakpoint(WindowSizeClass.WIDTH_DP_EXPANDED_LOWER_BOUND) -> WidthTier.Expanded
    isWidthAtLeastBreakpoint(WindowSizeClass.WIDTH_DP_MEDIUM_LOWER_BOUND) -> WidthTier.Medium
    else -> WidthTier.Compact
}

@Composable
fun rememberAdaptiveSpec(): AdaptiveSpec {
    val info = currentWindowAdaptiveInfo(supportLargeAndXLargeWidth = true)
    val sizeClass = info.windowSizeClass
    val isTabletop = info.windowPosture.isTabletop
    return remember(sizeClass, isTabletop) { AdaptiveSpec.from(sizeClass, isTabletop) }
}
```

- `AdaptiveSpec`이 `data class`이고 `remember`로 감싸져 있어서, 창이 연속으로 리사이즈되어도 **티어가 바뀔 때만** 하위 화면이 다시 구성된다.
- 앱의 여백, 최대 폭, 격자 크기 같은 규칙이 이 한 클래스에 모이므로 디자인이 바뀌어도 여기만 고친다.

## 5-4. 폴더블과 자세(Posture)

| 자세 | 설명 | UI 대응 |
| --- | --- | --- |
| 펼침(flat) | 평평하게 펼친 상태 | 창 크기 클래스를 따른다 |
| 접힘 | 겉 화면 | 보통 compact |
| 탁상(tabletop) | 가로 힌지가 있는 상태로 세워 둠 | 위쪽은 콘텐츠(영상, 미리보기), 아래쪽은 컨트롤 |
| 북(book) | 세로 힌지가 있는 상태로 펼침 | 힌지를 피해서 패널 배치 (목록-상세가 자동 처리) |

```kotlin
if (spec.isTabletop) {
    Column(Modifier.fillMaxSize()) {
        Box(Modifier.weight(1f)) { VideoPreview() }      // 위쪽 절반: 콘텐츠
        Box(Modifier.weight(1f)) { Controls() }          // 아래쪽 절반: 컨트롤
    }
} else {
    DefaultLayout()
}
```

`ListDetailPaneScaffold`는 힌지 위치를 알고 패널이 힌지를 가로지르지 않게 배치한다. 직접 만든 레이아웃에서는 `windowPosture.hingeList`로 힌지 영역을 확인해서 중요한 콘텐츠를 피한다.

## 5-5. 창 크기는 계속 바뀐다

| 상황 | 변화 |
| --- | --- |
| 폰 회전 | 폭/높이가 서로 바뀜 |
| 폴더블 펼침/접힘 | compact ↔ medium/expanded |
| 분할 화면 | 폭이 절반으로 |
| 자유 창(데스크톱/태블릿) | **연속적으로** 크기가 바뀜 |

창 크기에 따른 분기는 **티어 단위**로 하고, 연속 리사이즈 중에 매 프레임 무거운 작업을 하지 않는다.

<br>

# 6. 매니페스트와 Android 16 대응

## 6-1. 무엇이 바뀌었는가

Android 16(API 36)을 대상으로 하는 앱은 **큰 화면**(가장 짧은 변이 600dp 이상: 태블릿, 폴더블의 안쪽 화면, 데스크톱 창)에서 다음 설정을 플랫폼이 무시한다.

| 속성 / API | 무시되는 값 |
| --- | --- |
| `screenOrientation` | `portrait`, `landscape`, `reversePortrait`, `reverseLandscape`, `sensorPortrait`, `sensorLandscape`, `userPortrait`, `userLandscape` |
| `resizeableActivity` | 모든 값 (큰 화면에서는 항상 크기 조절 가능) |
| `minAspectRatio`, `maxAspectRatio` | 모든 값 |

| 대상 API | 적용 기기 | 앱이 선택적으로 거부 가능한가 |
| --- | --- | --- |
| 36 (Android 16) | 큰 화면 (가장 짧은 변 600dp 이상) | 가능 (임시) |
| 37 | 큰 화면 | **불가** (공식 예고) |

- 폰이나 접은 겉 화면(가장 짧은 변 600dp 미만)에는 적용되지 않는다.
- 게임(`appCategory="game"`)이나 사용자가 설정에서 직접 앱의 기본 동작을 선택한 경우처럼 예외가 있다. 정확한 예외는 공식 문서를 확인한다.
- Google Play는 2026년 8월부터 API 36 이상을 대상으로 하도록 요구하고, API 37은 2027년 8월로 예고되어 있다.

## 6-2. 해야 할 일

```xml
<!-- 세로 고정, 크기 조절 불가 같은 제한을 제거한다 -->
<activity android:name=".MainActivity"
    android:exported="true" />
<!-- screenOrientation, resizeableActivity=false, minAspectRatio/maxAspectRatio 제거 -->
```

| 항목 | 대응 |
| --- | --- |
| 가로 화면 | 가로에서도 UI가 깨지지 않게 한다. **방향별 레이아웃을 따로 만들 필요는 없다.** 같은 UI가 어떤 창 크기에서도 다시 배치되게 한다 |
| 스크롤 | 세로로 긴 콘텐츠는 스크롤 가능하게 한다. 가로가 길어지면 세로 공간이 줄어서 버튼이 화면 밖으로 밀린다 |
| 컴포넌트 폭 | 최대 폭을 둬서 늘어나지 않게 한다 (10장) |
| 카메라/뷰파인더 | 화면 회전과 센서 방향을 분리해서 처리한다. 프리뷰가 화면에 맞게 회전하고 늘어나지 않는지 확인 |
| 옵트아웃 | API 36에서는 임시로 가능하지만 API 37에서 사라지므로 의존하지 않는다 |

## 6-3. 방향/크기 변경에서 Activity가 재생성된다

방향 전환, 리사이즈, 폴더블 펼침은 기본적으로 **Activity를 재생성**한다. 두 가지 방법이 있다.

| 방식 | 설명 | 선택 기준 |
| --- | --- | --- |
| **재생성을 그대로 둔다** | 상태를 ViewModel / `rememberSaveable`에 두고 재생성에서 복원 | 가장 안전한 기본값. 상태 보존이 제대로 되어 있는지 항상 검증된다 |
| **`configChanges`로 직접 처리** | Activity를 재생성하지 않고 Compose가 새 설정으로 다시 그림 | 재생성 비용이 크거나(깜빡임, 영상, 카메라) 연속 리사이즈가 잦은 경우 |

```xml
<activity android:name=".MainActivity"
    android:configChanges="orientation|screenSize|smallestScreenSize|screenLayout"
    android:exported="true" />
```

- **`uiMode`와 `locale`은 선언하지 않는다.** 이전 문서(테마/언어)가 재생성을 전제로 동작하기 때문이다.
- `configChanges`를 선언해도 프로세스 종료에서는 상태가 사라지므로 **상태 보존 규칙은 그대로 지킨다.** (11장)
- 외장 키보드를 지원하려면 `keyboard|keyboardHidden`도 함께 선언하는 경우가 많다.

<br>

# 7. 적응형 내비게이션: NavigationSuiteScaffold

## 7-1. 무엇을 해 주는가

`NavigationSuiteScaffold`는 창 크기에 따라 내비게이션 UI를 자동으로 바꾼다.

| 창 | 기본 내비게이션 |
| --- | --- |
| Compact 폭 | 하단 바 (NavigationBar) |
| Medium / Expanded 폭 | 레일 (NavigationRail) |
| 가로 폰(높이 compact)이나 탁상 자세 | 하단 바 (레일이 들어갈 세로 공간이 부족) |

기본 동작은 `NavigationSuiteScaffoldDefaults.calculateFromAdaptiveInfo(adaptiveInfo)`가 계산한다. Large 이상에서 항상 열려 있는 드로어를 쓰고 싶다면 `layoutType`을 직접 지정한다.

## 7-2. 바텀 탭에 적용

이전 문서의 `TopLevelTab`, `navigateToTab`, `TabReselectEvents`를 그대로 쓰고, `Scaffold(bottomBar = ...)`만 `NavigationSuiteScaffold`로 바꾼다.

```kotlin
@Composable
fun AppScaffold(spec: AdaptiveSpec) {
    val navController = rememberNavController()
    val backStackEntry by navController.currentBackStackEntryAsState()
    val destination = backStackEntry?.destination
    val reselectEvents = remember { TabReselectEvents() }

    // 탭 루트에서만 내비게이션 UI를 보여준다 (상세/편집 같은 전체 화면 흐름에서는 숨김)
    val showNavigation = destination.isTopLevelScreen()

    val layoutType = when {
        !showNavigation -> NavigationSuiteType.None
        spec.width == WidthTier.Large -> NavigationSuiteType.NavigationDrawer      // 큰 화면: 항상 열린 드로어
        else -> NavigationSuiteScaffoldDefaults.calculateFromAdaptiveInfo(currentWindowAdaptiveInfo())
    }

    NavigationSuiteScaffold(
        layoutType = layoutType,
        navigationSuiteItems = {
            TopLevelTab.entries.forEach { tab ->
                val selected = destination?.hierarchy?.any { it.hasRoute(tab.graph::class) } == true
                item(
                    selected = selected,
                    onClick = {
                        when {
                            !selected -> navController.navigateToTab(tab)
                            destination.hasRoute(tab.startRoute::class) -> reselectEvents.emit(tab)
                            else -> navController.popBackStack(tab.startRoute::class, inclusive = false)
                        }
                    },
                    icon = { Icon(painterResource(tab.iconRes), contentDescription = null) },
                    label = { Text(stringResource(tab.labelRes)) },
                )
            }
        },
    ) {
        CompositionLocalProvider(LocalTabReselectEvents provides reselectEvents) {
            AppNavHost(navController = navController, spec = spec)
        }
    }
}
```

`NavigationSuiteType`의 상수(`NavigationBar`, `NavigationRail`, `NavigationDrawer`, `None`)와 최신 버전에서 추가된 와이드 레일 계열은 사용하는 Material3 버전에서 확인한다.

## 7-3. 주의할 점

- 내비게이션 UI가 **바에서 레일로** 바뀌면 콘텐츠 영역이 가로로 줄고 위치가 달라진다. `Scaffold`의 `bottomBar`와 직접 만든 `padding`에 의존하는 코드는 깨진다. 스캐폴드가 주는 콘텐츠 영역을 그대로 쓴다.
- 탭 루트가 아닌 화면에서는 `NavigationSuiteType.None`으로 숨긴다. 숨기지 않으면 전체 화면 흐름 위에도 레일이 남는다.
- 에지 투 에지를 쓰는 앱에서는 레일이 **시스템 바와 컷아웃**을 피하는지(`WindowInsets`) 확인한다.
- 시작 라우트에 인자가 있다면 (`NoteListDetail(noteId)`) 탭 루트 판정과 `popBackStack`은 인스턴스가 아니라 **`KClass`** 로 비교한다. 인스턴스 비교는 인자가 다르면 일치하지 않는다.

<br>

# 8. 목록-상세 레이아웃

## 8-1. 동작

| 창 | 보이는 패널 |
| --- | --- |
| Compact | 한 번에 **하나**. 목록을 보다가 항목을 누르면 상세가 목록을 대체하고, 뒤로 가기로 목록으로 돌아온다 |
| Medium (기본값) | 한 번에 하나. (두 패널을 원하면 디렉티브를 조정, 8-5) |
| Expanded 이상 | **목록 | 상세** 두 패널. 항목을 누르면 상세 패널만 바뀐다 |

`NavigableListDetailPaneScaffold`는 이 전환과 뒤로 가기, 예측 뒤로 가기 애니메이션을 한 번에 처리한다.

## 8-2. 기본 구조

```kotlin
@OptIn(ExperimentalMaterial3AdaptiveApi::class)
@Composable
fun NoteListDetailSkeleton(notes: List<Note>) {
    val navigator = rememberListDetailPaneScaffoldNavigator<String>()     // 선택된 noteId를 contentKey로 보관
    val scope = rememberCoroutineScope()

    NavigableListDetailPaneScaffold(
        navigator = navigator,
        listPane = {
            AnimatedPane {
                NoteList(
                    notes = notes,
                    onOpenNote = { id ->
                        scope.launch { navigator.navigateTo(ListDetailPaneScaffoldRole.Detail, id) }
                    },
                )
            }
        },
        detailPane = {
            AnimatedPane {
                val id = navigator.currentDestination?.contentKey
                if (id != null) NoteDetail(noteId = id) else NoDetailSelected()
            }
        },
    )
}
```

- `rememberListDetailPaneScaffoldNavigator<String>()`의 타입 인자가 **선택 상태**(`contentKey`)의 타입이다. 문자열 ID는 기본적으로 저장 가능해서 회전이나 프로세스 종료 후에도 선택이 복원된다.
- `navigateTo`는 버전에 따라 `suspend` 함수일 수 있다. `rememberCoroutineScope()`로 호출한다.
- 패널 내용은 `AnimatedPane`으로 감싸야 전환 애니메이션이 적용된다.

## 8-3. 선택 상태를 읽는 방법

```kotlin
val selectedId: String? = navigator.currentDestination
    ?.takeIf { it.pane == ListDetailPaneScaffoldRole.Detail }
    ?.contentKey

// 두 패널이 함께 보이는가 (선택 강조와 뒤로 가기 버튼 표시에 쓴다)
val detailVisible = navigator.scaffoldValue[ListDetailPaneScaffoldRole.Detail] == PaneAdaptedValue.Expanded
val listVisible = navigator.scaffoldValue[ListDetailPaneScaffoldRole.List] == PaneAdaptedValue.Expanded
```

| 질문 | 확인 방법 |
| --- | --- |
| 지금 선택된 항목은? | `navigator.currentDestination?.contentKey` (Detail 패널일 때) |
| 두 패널이 동시에 보이는가? | `listVisible && detailVisible` |
| 상세만 보이는가 (compact)? | `detailVisible && !listVisible` |

## 8-4. 패널별 UI 규칙

| 규칙 | 이유 |
| --- | --- |
| 목록에서 **선택된 항목을 강조**한다 (두 패널이 보일 때만) | 상세에 무엇이 열려 있는지 알 수 있어야 한다. 한 패널일 때는 강조가 의미 없다 |
| 상세 패널의 **뒤로 가기 버튼은 목록이 숨겨져 있을 때만** 보인다 | 두 패널이 보이는데 뒤로 가기 버튼이 있으면 어디로 가는지 모호하다 |
| 선택이 없을 때 상세 패널에 **빈 상태**를 보여준다 | 처음 expanded로 열면 상세 패널이 비어 있다. "메모를 선택해 주세요" 같은 안내가 필요하다 |
| 선택된 항목이 **삭제되면** 선택을 해제한다 | 사라진 항목을 상세에 계속 보여주지 않는다 (13장) |

```kotlin
@Composable
private fun NoteListPane(
    notes: List<Note>,
    selectedId: String?,
    showSelection: Boolean,
    listState: LazyListState,
    onOpenNote: (String) -> Unit,
) {
    LazyColumn(state = listState, modifier = Modifier.fillMaxSize()) {
        items(notes, key = { it.id }) { note ->
            val selected = showSelection && note.id == selectedId
            ListItem(
                headlineContent = { Text(note.title) },
                colors = ListItemDefaults.colors(
                    containerColor = if (selected) MaterialTheme.colorScheme.secondaryContainer
                                     else Color.Transparent,
                ),
                modifier = Modifier.selectable(selected = selected, onClick = { onOpenNote(note.id) }),
            )
        }
    }
}

@Composable
private fun NoDetailSelected() {
    Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
        Text(stringResource(R.string.select_a_note), style = MaterialTheme.typography.bodyLarge)
    }
}
```

## 8-5. 패널 배치 규칙(디렉티브) 조정

기본값은 Compact와 Medium에서 한 패널, Expanded 이상에서 두 패널(Large 이상에서는 더 많은 패널을 허용)이다. 규칙을 바꾸려면 navigator에 디렉티브를 넘긴다.

```kotlin
val directive = calculatePaneScaffoldDirective(
    currentWindowAdaptiveInfo(supportLargeAndXLargeWidth = true),
)
val navigator = rememberListDetailPaneScaffoldNavigator<String>(scaffoldDirective = directive)
```

Medium 폭에서도 두 패널을 쓰고 싶다면 `calculatePaneScaffoldDirectiveWithTwoPanesOnMediumWidth` 계열을 쓴다. 패널 사이 간격, 최대 파티션 수도 디렉티브의 `copy`로 조정할 수 있다. 이름과 파라미터는 버전별로 확인한다.

## 8-6. 뒤로 가기 동작

`NavigableListDetailPaneScaffold`는 뒤로 가기 처리를 내장한다. 기본값(`PopUntilScaffoldValueChange`)은 **화면 구성이 실제로 바뀔 때까지** 거슬러 올라간다.

| 뒤로 가기 방식 | compact | expanded |
| --- | --- | --- |
| `PopUntilScaffoldValueChange` (기본) | 상세 → 목록 | 목록과 상세가 모두 보이므로 화면을 떠난다 (선택만 해제되지 않는다) |
| `PopUntilContentChange` | 상세 → 목록 | 이전에 선택한 항목으로 돌아간다 |
| `PopLatest` | 마지막 이동 하나를 되돌린다 | 같음 |

Android 15 이하에서 예측 뒤로 가기 애니메이션을 쓰려면 매니페스트에서 `android:enableOnBackInvokedCallback="true"`를 켠다.

<br>

# 9. 목록-상세와 Navigation, 딥링크, 보조 패널

## 9-1. 상세를 어디에 둘 것인가

| 방식 | 설명 | 평가 |
| --- | --- | --- |
| **목록-상세를 한 목적지 안에** (이 문서) | 탭 루트(`NoteListDetail`)가 스캐폴드를 가지고, 상세는 패널로 표시 | 큰 화면에서 두 패널이 자연스럽다. 선택 상태는 navigator가 관리 |
| 상세를 별도 Navigation 목적지로 | 항상 전체 화면 상세로 이동 | 구현이 단순하지만 큰 화면에서 화면이 낭비된다. 큰 화면용으로 따로 분기해야 한다 |

이전 문서(네비게이션)의 `NoteList`(탭 루트)와 전체 화면 `NoteDetail`이 **`NoteListDetail`(한 목적지)** 로 합쳐진다고 보면 된다. 편집, 카테고리 선택, 삭제 확인 같은 **전체 화면 흐름은 그대로** 별도 목적지로 둔다.

```kotlin
@Serializable data class NoteListDetail(val noteId: String? = null)    // 탭 루트. noteId는 딥링크로 열 상세
```

```kotlin
composable<NoteListDetail>(
    deepLinks = listOf(navDeepLink<NoteListDetail>(basePath = "myapp://note")),
) { entry ->
    val route = entry.toRoute<NoteListDetail>()
    NoteListDetailScreen(
        initialNoteId = route.noteId,
        onEdit = { id -> navController.navigateIfResumed(entry, NoteEdit(id)) },
    )
}
```

## 9-2. 딥링크로 열린 상세를 선택에 반영

라우트의 `noteId`는 **최초 한 번만** 선택에 적용해야 한다. 매번 적용하면 화면 회전이나 재구성 때 사용자가 그 사이 선택한 항목이 원래 값으로 되돌아간다.

```kotlin
// NoteListDetailScreen 안
var consumed by rememberSaveable(initialNoteId) { mutableStateOf(false) }

LaunchedEffect(initialNoteId, consumed) {
    if (!consumed && initialNoteId != null) {
        navigator.navigateTo(ListDetailPaneScaffoldRole.Detail, initialNoteId)
        consumed = true
    }
}
```

- `rememberSaveable(initialNoteId)`의 키가 `initialNoteId`라서 **다른 딥링크 ID가 들어오면** 다시 적용된다.
- compact에서는 이 이동으로 상세가 열리고, 뒤로 가기를 누르면 목록으로 돌아온다. (navigator의 이동 기록이 `[목록, 상세]`)

## 9-3. 보조 패널과 3패널

| 스캐폴드 | 용도 | 예 |
| --- | --- | --- |
| `ListDetailPaneScaffold` | 목록 + 상세 (+ 추가 패널) | 메일, 메모, 연락처 |
| `SupportingPaneScaffold` | 메인 콘텐츠 + 보조 정보 | 문서 편집 + 댓글/미리보기, 강의 영상 + 자료 |

- `ListDetailPaneScaffold`는 `extraPane`으로 세 번째 패널(예: 첨부 파일, 메타데이터)을 지원하고, Large 이상에서 세 패널이 함께 보일 수 있다.
- `SupportingPaneScaffold`는 `rememberSupportingPaneScaffoldNavigator`와 `NavigableSupportingPaneScaffold`로 같은 방식으로 쓴다.
- 패널 사이의 경계를 사용자가 끌어서 폭을 조절하는 기능(패널 확장 핸들)은 `PaneExpansionState` 계열로 제공된다. 필요할 때 버전별 문서를 확인한다.

패널이 많아져도 **선택 상태는 navigator 하나**가 원천이다.

<br>

# 10. 한 화면 안의 적응: 폭 제한, 그리드, 폼, 시트

## 10-1. 창 크기 vs 컨테이너 크기

| 기준 | 도구 | 쓰는 곳 |
| --- | --- | --- |
| **창** 크기 | `AdaptiveSpec` (Window Size Class) | 앱 수준의 결정 (내비게이션 UI, 패널 수, 화면 여백) |
| **컨테이너** 크기 | `BoxWithConstraints`, `GridCells.Adaptive`, `widthIn` | 재사용 컴포넌트 (패널 안의 카드, 격자) |

목록-상세의 상세 패널은 창은 expanded여도 **패널의 폭은 400dp**일 수 있다. 패널 안의 컴포넌트가 창 폭(`AdaptiveSpec`)으로 판단하면 틀린다. 재사용 컴포넌트는 자신이 받은 제약(`constraints`)으로 판단한다.

```kotlin
@Composable
fun NoteCard(note: Note, modifier: Modifier = Modifier) {
    BoxWithConstraints(modifier) {
        val compact = maxWidth < 360.dp          // 이 카드가 놓인 공간의 폭
        if (compact) VerticalCard(note) else HorizontalCard(note)
    }
}
```

## 10-2. 콘텐츠 최대 폭

```kotlin
@Composable
fun CenteredContent(spec: AdaptiveSpec, content: @Composable ColumnScope.() -> Unit) {
    Box(Modifier.fillMaxSize(), contentAlignment = Alignment.TopCenter) {
        Column(
            modifier = Modifier
                .widthIn(max = spec.contentMaxWidth)       // Compact는 Unspecified = 제한 없음
                .fillMaxWidth()
                .verticalScroll(rememberScrollState())
                .padding(horizontal = spec.horizontalPadding),
            content = content,
        )
    }
}
```

- 읽기 좋은 한 줄의 길이는 대략 40~75자다. 폭 제한 없이 큰 화면에 텍스트를 펼치면 읽기 어렵다.
- 폼, 설정, 상세 같은 **텍스트 중심 화면**에 적용한다. 목록이나 격자처럼 공간을 쓰는 화면은 폭을 제한하지 않고 열 수를 늘린다.
- `verticalScroll`을 항상 둔다. 가로 모드에서 세로 공간이 줄어도 모든 콘텐츠에 접근할 수 있어야 한다.

## 10-3. 격자는 열 수가 아니라 최소 폭으로

```kotlin
LazyVerticalGrid(
    columns = GridCells.Adaptive(minSize = spec.gridMinCellWidth),   // 폭에 맞춰 열 수가 자동으로 정해진다
    contentPadding = PaddingValues(spec.horizontalPadding),
    horizontalArrangement = Arrangement.spacedBy(16.dp),
    verticalArrangement = Arrangement.spacedBy(16.dp),
) {
    items(notes, key = { it.id }) { NoteCard(it) }
}
```

`GridCells.Fixed(2)`처럼 열 수를 고정하면 창이 커질 때 카드가 한없이 커진다. `GridCells.Adaptive`는 컨테이너 폭에 맞춰 열 수를 바꾼다.

## 10-4. 폼과 입력 화면

| 창 | 배치 |
| --- | --- |
| Compact | 한 열, 전체 폭 |
| Medium 이상 | **한 열을 유지하되 최대 폭 제한** (입력창이 지나치게 길어지지 않게) |
| Expanded 이상 | 관련 입력을 **두 열**로 묶을 수 있음 (이름 / 이메일 나란히) |

폼을 억지로 여러 열로 나누기보다 **폭 제한 + 가운데 정렬**이 대부분의 경우에 더 나은 선택이다.

## 10-5. 바텀 시트와 다이얼로그

- `ModalBottomSheet`는 큰 화면에서 기본 최대 폭(640dp)까지만 늘어나지만, 화면 하단에 붙은 시트는 큰 화면에서 어색할 수 있다. 큰 화면에서는 가운데 다이얼로그나 측면 시트로 바꾸는 것을 고려한다.
- 다이얼로그의 폭을 `fillMaxWidth()`로 두지 않는다.
- 선택 목록이 긴 경우 큰 화면에서는 시트 대신 팝업 메뉴나 다이얼로그가 적절하다.

## 10-6. 이미지와 간격

- 이미지는 `ContentScale.Crop`과 **비율 제한**(`aspectRatio`)을 쓰고, 큰 화면에서 저해상도 이미지가 늘어나지 않게 최대 크기를 둔다.
- 여백과 간격은 `spec.horizontalPadding` 같은 값으로 티어별로 정한다. 큰 화면일수록 여백도 커진다.

## 10-7. 시스템 UI와 컷아웃

- 가로 모드에서는 **디스플레이 컷아웃과 시스템 바**가 좌우에 생긴다. `WindowInsets.safeDrawing` 또는 `safeContent`를 적용한다.
- 레일(내비게이션) 옆의 콘텐츠는 레일이 가리는 영역을 스캐폴드가 제외해서 주므로 별도 패딩이 필요하지 않다.

<br>

# 11. 상태 보존: 창 크기 변경과 Activity 재생성

## 11-1. 규칙

| 상태 | 둘 곳 | 이유 |
| --- | --- | --- |
| 비즈니스 상태, 로딩된 데이터 | ViewModel | 재생성에서 살아남는다 |
| 선택된 항목 | navigator (`contentKey`) 또는 `rememberSaveable` | 두 패널 ↔ 한 패널 전환에서 유지 |
| 스크롤 위치 | **scaffold 바깥**의 `rememberLazyListState()` | 패널이 사라졌다 다시 그려져도 유지 |
| 입력 중인 텍스트 | ViewModel 또는 `rememberSaveable` | 회전과 리사이즈에서 유지 |
| `remember { mutableStateOf(...) }` (saveable 아님) | 중요한 값에는 쓰지 않는다 | 재생성에서 사라진다 |

## 11-2. 스크롤 상태를 scaffold 바깥에 둔다

```kotlin
// 안티패턴: 패널 안에서 만든 스크롤 상태
listPane = { AnimatedPane { val listState = rememberLazyListState(); NoteList(listState) } }
// 폴더블을 펼쳐서 목록 패널이 다시 구성되면 스크롤이 맨 위로 돌아갈 수 있다

// 권장: scaffold 바깥에서 만들어 넘긴다
val listState = rememberLazyListState()
NavigableListDetailPaneScaffold(
    listPane = { AnimatedPane { NoteList(listState = listState, ...) } },
    ...
)
```

compact에서 목록이 숨겨졌다가 expanded로 펼쳐지면 목록 패널은 **새로 구성**된다. 상태가 패널 안에 있으면 그때 초기화된다.

## 11-3. 상세 패널의 스크롤은 항목별로

```kotlin
val detailScroll = rememberSaveable(selectedId, saver = ScrollState.Saver) { ScrollState(0) }
```

선택된 항목이 바뀌면 상세 스크롤은 처음부터 시작하고, 같은 항목에서 회전하면 유지된다.

## 11-4. 폴더블을 접고 펴는 흐름

| 순서 | 기대 동작 |
| --- | --- |
| expanded에서 목록 | 두 패널, 항목 3 선택 |
| 접음 (compact) | 상세 패널만 보임 (선택한 항목 3). 뒤로 가기 → 목록 |
| 다시 펼침 | 목록 | 상세, 선택은 여전히 항목 3, 목록 스크롤 위치 유지 |

이 동작은 선택 상태가 navigator에 있고 스크롤이 바깥에 있어야 성립한다. **접었다 펴는 시나리오를 항상 수동으로 확인한다.**

## 11-5. 초기화 코드의 반복 실행

`LaunchedEffect(Unit)`에서 데이터를 로드하면 재생성될 때마다 다시 실행된다. 데이터 로드는 ViewModel의 `init`에서 하고, UI에서는 "한 번만 적용해야 하는 값"에만 `rememberSaveable` 플래그를 쓴다. (9-2의 `consumed`)

<br>

# 12. 입력 방식과 접근성: 키보드, 마우스, 폰트 스케일

큰 화면은 터치 외에 **키보드, 마우스, 스타일러스**로 쓰는 경우가 많다.

## 12-1. 입력 방식별 대응

| 입력 | 대응 |
| --- | --- |
| 키보드 | 포커스 이동(Tab, 방향키)이 논리적인 순서로 동작, Enter로 항목 열기, 단축키(새 메모, 삭제) |
| 마우스 | 호버 상태 표시, 우클릭 컨텍스트 메뉴, 휠 스크롤 |
| 터치 | 터치 영역 48dp 이상 |
| 스타일러스 | 필요한 앱(그림, 필기)에서 별도 처리 |

## 12-2. 키보드 단축키

```kotlin
Modifier.onPreviewKeyEvent { event ->
    if (event.type == KeyEventType.KeyDown && event.isCtrlPressed) {
        when (event.key) {
            Key.N -> { onCreateNote(); true }
            Key.F -> { onFocusSearch(); true }
            else -> false
        }
    } else {
        false
    }
}
```

- 단축키는 **화면의 최상위 컨테이너**에 걸고, 입력창에 포커스가 있을 때 문자 입력과 충돌하지 않는 조합(Ctrl/Cmd 포함)만 쓴다.
- 목록 항목은 `Modifier.selectable`/`clickable`이 포커스를 받을 수 있으므로 방향키 이동이 기본적으로 동작하는지 실제 키보드로 확인한다.

## 12-3. 호버와 우클릭

```kotlin
val interactionSource = remember { MutableInteractionSource() }
val hovered by interactionSource.collectIsHoveredAsState()

ListItem(
    headlineContent = { Text(note.title) },
    colors = ListItemDefaults.colors(
        containerColor = if (hovered) MaterialTheme.colorScheme.surfaceVariant else Color.Transparent,
    ),
    modifier = Modifier
        .hoverable(interactionSource)
        .pointerHoverIcon(PointerIcon.Hand)
        .clickable(interactionSource = interactionSource, indication = LocalIndication.current) { onOpenNote(note.id) },
)
```

우클릭 컨텍스트 메뉴(복사, 삭제)가 필요한 앱은 `PointerEventType.Press`와 보조 버튼 눌림을 감지해서 메뉴를 띄운다. 메뉴의 동작은 길게 누르기/더보기 메뉴와 **같은 경로**를 쓴다.

## 12-4. 접근성

| 항목 | 대응 |
| --- | --- |
| 패널 변화 안내 | 각 패널에 `Modifier.semantics { paneTitle = "메모 상세" }`를 지정하면 스크린 리더가 패널이 나타날 때 알려준다 |
| 포커스 순서 | 목록 → 상세 순서가 시각적 순서와 일치해야 한다 |
| 폰트 스케일 / 표시 크기 | 큰 폰트에서 패널 폭이 줄어도 잘리지 않게 `maxLines`, 줄바꿈, 스크롤을 둔다 |
| 터치 영역 | 큰 화면에서도 48dp 이상 |

```kotlin
detailPane = {
    AnimatedPane(
        modifier = Modifier.semantics { paneTitle = context.getString(R.string.pane_note_detail) },
    ) { /* ... */ }
}
```

<br>

# 13. MVI에서의 상태 관리

## 13-1. 레이아웃은 ViewModel의 상태가 아니다

```kotlin
// 안티패턴
data class NoteListState(
    val notes: List<Note>,
    val isTwoPane: Boolean,         // ViewModel은 창 크기를 모른다
    val selectedNoteId: String?,    // navigator와 따로 존재 -> 어긋남
)
```

- ViewModel은 Activity 재생성에서 살아남지만 **창 크기는 UI의 정보**다. 값을 UI에서 ViewModel로 보내고 다시 받으면 순서가 꼬인다.
- 창 크기가 바뀌어도 목록 데이터는 같다. **같은 상태를 다르게 배치**할 뿐이다.

## 13-2. 무엇을 어디에 두는가

| 종류 | 위치 | 이유 |
| --- | --- | --- |
| 창 크기, 자세 | `AdaptiveSpec` (UI 파생) | 플랫폼이 알려주는 값 |
| 선택된 항목 | navigator (`contentKey`) | 크기 변화와 프로세스 종료에서 유지. ViewModel에 복사하지 않는다 |
| 메모 목록 | `UiState` (ViewModel) | 비즈니스 상태 |
| "선택된 메모가 삭제되었다" | `Effect` | 선택을 해제할 UI 동작을 트리거하는 1회성 이벤트 |
| 목록 스크롤 | scaffold 바깥 `rememberLazyListState()` | UI 상태 |

## 13-3. 계약과 ViewModel

```kotlin
data class NoteListState(
    val notes: List<Note> = emptyList(),
    val isLoading: Boolean = true,
)

sealed interface NoteListIntent {
    data class Delete(val id: String) : NoteListIntent
}

sealed interface NoteListEffect {
    data class NoteDeleted(val id: String) : NoteListEffect
}

@HiltViewModel
class NoteListViewModel @Inject constructor(
    private val repository: NoteRepository,       // 오프라인 우선 문서의 저장소
) : ViewModel() {

    val state: StateFlow<NoteListState> = repository.observeNotes()
        .map { NoteListState(notes = it, isLoading = false) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), NoteListState())

    private val _effect = Channel<NoteListEffect>(Channel.BUFFERED)
    val effect = _effect.receiveAsFlow()

    fun onIntent(intent: NoteListIntent) {
        when (intent) {
            is NoteListIntent.Delete -> viewModelScope.launch {
                repository.delete(intent.id)
                _effect.send(NoteListEffect.NoteDeleted(intent.id))
            }
        }
    }
}
```

ViewModel에는 창 크기도, 선택된 항목도 없다. 삭제가 끝났다는 사실만 Effect로 알린다.

## 13-4. 화면: 상태와 navigator를 연결

```kotlin
@OptIn(ExperimentalMaterial3AdaptiveApi::class)
@Composable
fun NoteListDetailScreen(
    initialNoteId: String?,
    onEdit: (noteId: String?) -> Unit,
    viewModel: NoteListViewModel = hiltViewModel(),
) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    val navigator = rememberListDetailPaneScaffoldNavigator<String>()
    val scope = rememberCoroutineScope()
    val listState = rememberLazyListState()               // scaffold 바깥: 패널 구성이 바뀌어도 스크롤 유지

    // ---- 선택 상태는 navigator에서 읽는다 ----
    val selectedId = navigator.currentDestination
        ?.takeIf { it.pane == ListDetailPaneScaffoldRole.Detail }
        ?.contentKey
    val listVisible = navigator.scaffoldValue[ListDetailPaneScaffoldRole.List] == PaneAdaptedValue.Expanded
    val detailVisible = navigator.scaffoldValue[ListDetailPaneScaffoldRole.Detail] == PaneAdaptedValue.Expanded
    val selectedNote = state.notes.firstOrNull { it.id == selectedId }

    // ---- 딥링크로 열린 상세는 한 번만 선택에 반영 ----
    var consumed by rememberSaveable(initialNoteId) { mutableStateOf(false) }
    LaunchedEffect(initialNoteId, consumed) {
        if (!consumed && initialNoteId != null) {
            navigator.navigateTo(ListDetailPaneScaffoldRole.Detail, initialNoteId)
            consumed = true
        }
    }

    // ---- 선택된 항목이 삭제되면 선택을 해제 ----
    CollectEffects(viewModel.effect) { effect ->
        when (effect) {
            is NoteListEffect.NoteDeleted ->
                if (effect.id == selectedId) navigator.navigateBack()
        }
    }

    NavigableListDetailPaneScaffold(
        navigator = navigator,
        listPane = {
            AnimatedPane(Modifier.semantics { paneTitle = "메모 목록" }) {
                NoteListPane(
                    notes = state.notes,
                    selectedId = selectedId,
                    showSelection = listVisible && detailVisible,       // 두 패널이 함께 보일 때만 강조
                    listState = listState,
                    onOpenNote = { id ->
                        scope.launch { navigator.navigateTo(ListDetailPaneScaffoldRole.Detail, id) }
                    },
                    onCreateNote = { onEdit(null) },
                )
            }
        },
        detailPane = {
            AnimatedPane(Modifier.semantics { paneTitle = "메모 상세" }) {
                if (selectedId == null) {
                    NoDetailSelected()
                } else {
                    NoteDetailPane(
                        note = selectedNote,                              // null이면 삭제되었거나 아직 로딩 전
                        showBackButton = !listVisible,                    // 목록이 숨겨진 compact에서만 뒤로 가기 버튼
                        onBack = { scope.launch { navigator.navigateBack() } },
                        onEdit = { onEdit(selectedId) },
                        onDelete = { viewModel.onIntent(NoteListIntent.Delete(selectedId)) },
                    )
                }
            }
        },
    )
}
```

- 상세 패널의 `NoteDetailPane`은 별도의 ViewModel 없이 **목록의 상태에서 찾은 `Note`** 를 그리기만 한다. 상세에 자체 로딩/편집 로직이 많아지면 Hilt의 assisted injection으로 항목별 ViewModel을 만드는 것을 고려한다.
- 삭제 이후 `navigateBack()`은 compact에서는 목록으로, expanded에서는 선택을 해제(또는 화면 이탈)하는 방향으로 동작한다. 기본 뒤로 가기 방식이 expanded에서 화면을 떠나는 동작이면 삭제 후에는 `navigateTo(ListDetailPaneScaffoldRole.List)`로 선택을 해제하는 편이 더 자연스러울 수 있다. 제품의 기대 동작에 맞춰 정한다.
- `CollectEffects`는 이전 문서(네비게이션)의 헬퍼다. `STARTED`일 때만 수집한다.

<br>

# 14. 테스트

## 14-1. AdaptiveSpec: 순수 함수 테스트

`WindowSizeClass`는 Android에 의존하지 않는 `window-core`의 클래스라서 JVM 단위 테스트에서 만들 수 있다.

```kotlin
class AdaptiveSpecTest {

    private fun spec(widthDp: Float, heightDp: Float = 900f, tabletop: Boolean = false): AdaptiveSpec {
        val sizeClass = WindowSizeClass.BREAKPOINTS_V2.computeWindowSizeClass(widthDp, heightDp)
        return AdaptiveSpec.from(sizeClass, tabletop)
    }

    @Test fun 폭_599dp는_Compact() = assertEquals(WidthTier.Compact, spec(599f).width)
    @Test fun 폭_600dp는_Medium() = assertEquals(WidthTier.Medium, spec(600f).width)
    @Test fun 폭_839dp는_Medium() = assertEquals(WidthTier.Medium, spec(839f).width)
    @Test fun 폭_840dp는_Expanded() = assertEquals(WidthTier.Expanded, spec(840f).width)
    @Test fun 폭_1199dp는_Expanded() = assertEquals(WidthTier.Expanded, spec(1199f).width)
    @Test fun 폭_1200dp는_Large() = assertEquals(WidthTier.Large, spec(1200f).width)
    @Test fun 폭_1700dp도_Large에_포함() = assertEquals(WidthTier.Large, spec(1700f).width)

    @Test fun 높이_479dp는_높이가_compact() = assertTrue(spec(900f, 479f).isHeightCompact)
    @Test fun 높이_480dp는_높이가_compact가_아니다() = assertFalse(spec(900f, 480f).isHeightCompact)

    @Test fun Compact는_콘텐츠_폭을_제한하지_않는다() =
        assertEquals(Dp.Unspecified, spec(400f).contentMaxWidth)

    @Test fun Expanded는_콘텐츠_폭을_제한한다() =
        assertEquals(840.dp, spec(1000f).contentMaxWidth)

    @Test fun 여백은_창이_클수록_커진다() {
        assertTrue(spec(400f).horizontalPadding < spec(700f).horizontalPadding)
        assertTrue(spec(700f).horizontalPadding < spec(1000f).horizontalPadding)
    }
}
```

`computeWindowSizeClass`의 시그니처는 window-core 버전에 따라 다를 수 있다. 확인해서 맞춘다.

## 14-2. 프리뷰로 크기별 확인

```kotlin
@PreviewScreenSizes
@Composable
private fun AppPreview() {
    AppTheme { /* AppScaffold 또는 화면 */ }
}

@Preview(name = "폴더블 펼침", device = Devices.FOLDABLE)
@Preview(name = "태블릿", device = Devices.TABLET)
@Preview(name = "가로 폰", device = "spec:width=891dp,height=411dp")
@Preview(name = "폰", device = Devices.PHONE)
annotation class AdaptivePreviews
```

한 폰에서만 프리뷰를 확인하면 큰 화면의 문제를 놓친다. 새 화면은 **폰, 가로 폰, 세로 태블릿, 가로 태블릿, 폴더블** 정도를 프리뷰로 걸어 둔다. 스크린샷 테스트에 같은 조합을 넣으면 회귀를 막을 수 있다.

## 14-3. UI 테스트에서 창 크기 지정

```kotlin
@get:Rule val composeRule = createComposeRule()

@Test
fun 넓은_창에서는_목록과_상세가_함께_보인다() {
    composeRule.setContent {
        DeviceConfigurationOverride(
            DeviceConfigurationOverride.ForcedSize(DpSize(1280.dp, 800.dp)),
        ) {
            AppTheme { NoteListDetailScreen(initialNoteId = null, onEdit = {}) }
        }
    }

    composeRule.onNodeWithText("메모를 선택해 주세요").assertIsDisplayed()      // 상세의 빈 상태가 함께 보인다
    composeRule.onNodeWithTag("note_list").assertIsDisplayed()
}

@Test
@Config(qualifiers = "w400dp-h800dp")           // Robolectric을 쓴다면
fun 좁은_창에서는_목록만_보인다() { /* ... */ }
```

`DeviceConfigurationOverride`가 `currentWindowAdaptiveInfo()`에 반영되는지는 adaptive 라이브러리 버전에 따라 다를 수 있다. 반영되지 않으면 Robolectric 설정(`qualifiers`)이나 에뮬레이터 기반 계측 테스트를 쓰고, `AdaptiveSpec`을 파라미터로 받는 하위 컴포저블은 값을 직접 넣어서 검증한다. (4장에서 spec을 파라미터로 받도록 한 이유다.)

## 14-4. 선택 상태 로직

- 항목을 누르면 상세에 그 항목이 표시된다.
- 선택된 항목을 삭제하면 상세 패널이 빈 상태가 되거나 목록으로 돌아간다.
- 딥링크로 열린 노트가 선택되고, 회전 후에도 그 사이 사용자가 선택을 바꿨다면 원래 값으로 되돌아가지 않는다. (`consumed` 플래그)

## 14-5. 수동 확인 체크리스트

리사이즈 가능한 에뮬레이터(Android Studio의 **Resizable** 에뮬레이터)로 폰, 폴더블, 태블릿, 데스크톱 크기를 바꿔 가며 확인한다.

- 폰 세로에서 목록만 보이고, 항목을 누르면 상세로 이동하며, 뒤로 가기로 목록에 돌아온다.
- 태블릿 가로에서 목록 | 상세 두 패널이 보이고, 처음에는 상세에 빈 상태 안내가 있다.
- 두 패널에서 항목을 바꿔 누르면 상세만 바뀌고, 선택된 항목이 목록에서 강조된다.
- 두 패널에서 뒤로 가기를 누르면 화면을 떠난다. (선택만 해제되지 않는다)
- **폴더블을 접었다 펴도** 선택과 목록 스크롤 위치가 유지된다.
- 분할 화면과 자유 창에서 폭을 줄이고 늘릴 때 내비게이션이 하단 바 ↔ 레일로 바뀌고, 상태가 유지된다.
- 가로 폰(높이 compact)에서 하단 바가 사용되고 콘텐츠 일부가 화면 밖으로 밀리지 않는다.
- 폼, 설정, 상세 화면이 큰 화면에서 폭이 제한되어 가운데에 놓인다.
- 격자가 창 폭에 따라 열 수를 바꾼다.
- 외장 키보드로 Tab / 방향키 / Enter / 단축키가 동작한다. 마우스 호버가 표시된다.
- 폰트 크기를 최대로 키워도 두 패널에서 텍스트가 잘리지 않는다.
- TalkBack에서 패널이 바뀔 때 패널 제목이 안내된다.
- 프로세스를 종료했다 복귀해도 같은 항목이 선택된 상태다.

<br>

# 15. 흔한 실수

## 15-1. `isTablet` 같은 기기 종류로 분기

창 크기는 분할 화면, 폴더블, 자유 창에서 계속 바뀐다. 기기가 아니라 창 크기 클래스로 판단한다.

## 15-2. 화면 방향을 고정

`screenOrientation`과 크기 제한은 Android 16 대상 앱의 큰 화면에서 무시된다. 어떤 방향과 크기에서도 다시 배치되도록 만들고, 옵트아웃은 API 37에서 사라지므로 의존하지 않는다.

## 15-3. 패널 안에서 창 폭으로 컴포넌트를 판단

두 패널 중 상세 패널의 폭은 창 폭보다 훨씬 좁다. 재사용 컴포넌트는 창 정보가 아니라 자신이 받은 제약(`BoxWithConstraints`, `GridCells.Adaptive`)으로 판단한다.

## 15-4. 큰 화면에서 콘텐츠를 가장자리까지 늘림

텍스트가 한 줄에 100자를 넘고 버튼이 화면 폭만큼 늘어난다. 텍스트 중심 화면은 최대 폭을 제한하고 가운데에 둔다.

## 15-5. 고정 dp 폭으로 레이아웃

창이 커지거나 줄면 어색해진다. `weight`, `fillMaxWidth`, 최대 폭, `GridCells.Adaptive`처럼 상대적인 제약을 쓴다.

## 15-6. 화면마다 breakpoint를 따로 계산

같은 창에서 화면마다 다르게 판단한다. `AdaptiveSpec` 하나에서 계산해서 파라미터로 내려준다.

## 15-7. 레이아웃 정보를 ViewModel 상태에 저장

ViewModel은 창 크기를 모르고 재생성에서 값이 낡는다. 창 크기는 UI에서 파생하고, 같은 상태를 다르게 배치한다.

## 15-8. 선택 상태를 목록과 상세가 따로 가짐

두 패널이 서로 다른 선택을 가지게 된다. 선택의 원천은 navigator 하나다.

## 15-9. 스크롤 상태를 패널 안에서 `remember`

폴더블을 펼치거나 접을 때 패널이 다시 구성되면서 스크롤 위치가 초기화된다. scaffold 바깥에서 상태를 만들어 넘긴다.

## 15-10. expanded에서도 상세를 전체 화면으로 이동

큰 화면의 절반이 낭비되고 목록 맥락이 사라진다. 목록-상세를 한 목적지에서 패널로 처리하고, 전체 화면은 편집 같은 별도 흐름에만 쓴다.

## 15-11. 상세 패널의 뒤로 가기 버튼을 항상 표시

두 패널이 보이는데 뒤로 가기 버튼이 있으면 어디로 가는지 모호하다. 목록이 숨겨져 있을 때만 표시한다.

## 15-12. 선택이 없는 상세 패널을 비워 둠

expanded로 처음 열면 상세 패널이 빈 공간이다. "항목을 선택해 주세요" 같은 빈 상태를 보여준다.

## 15-13. 삭제된 항목이 선택된 채로 남음

사라진 항목의 상세가 계속 보이거나 오류가 난다. 삭제 이벤트를 받아 선택을 해제하고, 상세 패널은 `note == null`을 처리한다.

## 15-14. 딥링크 ID를 매번 적용

회전이나 재구성마다 사용자의 선택이 딥링크 값으로 되돌아간다. 최초 한 번만 적용하는 플래그(`rememberSaveable(initialNoteId)`)를 둔다.

## 15-15. 내비게이션 UI를 하단 바로 고정

큰 화면에서 하단 바는 손이 닿기 어렵고 화면 폭을 낭비한다. `NavigationSuiteScaffold`로 바 / 레일 / 드로어를 자동 전환한다.

## 15-16. `configChanges`에 `uiMode`와 `locale`까지 선언

테마와 언어 변경이 재생성을 전제로 하는 앱에서는 변경이 반영되지 않는다. 화면 크기 관련 항목만 선언한다.

## 15-17. `configChanges`를 선언하고 상태 보존을 소홀히 함

프로세스 종료에서는 여전히 상태가 사라진다. 선언 여부와 무관하게 상태는 ViewModel과 `rememberSaveable`에 둔다.

## 15-18. 힌지를 무시

폴더블의 힌지 위에 중요한 콘텐츠나 버튼이 놓여 가려진다. `ListDetailPaneScaffold`를 쓰거나 `hingeList`로 영역을 확인한다.

## 15-19. 키보드와 마우스를 고려하지 않음

큰 화면은 외장 키보드와 마우스로 쓰는 경우가 많다. 포커스 순서, 호버, 단축키, 우클릭을 확인한다.

## 15-20. 폰 하나로만 프리뷰하고 확인

큰 화면과 가로 모드의 문제를 출시 후에 발견한다. 프리뷰와 스크린샷 테스트에 여러 크기를 포함하고, 리사이즈 가능한 에뮬레이터로 확인한다.

## 15-21. 실험적 API를 앱 전체에 흩뿌림

`@ExperimentalMaterial3AdaptiveApi`는 버전이 오르면 시그니처가 바뀔 수 있다. 사용하는 곳을 `NoteListDetailScreen`, `AppScaffold` 같은 몇 개 래퍼에 모아서 변경 범위를 좁힌다.

<br>

# 16. 전체 예제 (복붙용)

## 16-1. 모델 / 계약

```kotlin
// WidthTier, AdaptiveSpec, toWidthTier(), rememberAdaptiveSpec()  -> 5-3
// NoteListState, NoteListIntent, NoteListEffect, NoteListViewModel -> 13-3
// Note, NoteRepository                                            -> 오프라인 우선 문서

@Serializable data class NoteListDetail(val noteId: String? = null)    // 탭 루트
// NoteEdit, CategoryPicker, ConfirmDelete 등 전체 화면 흐름은 네비게이션 문서 그대로
```

## 16-2. 코드 위치

| 코드 | 위치 |
| --- | --- |
| `AdaptiveSpec`, `rememberAdaptiveSpec()` | 5-3 |
| 매니페스트 (`configChanges`, 제한 제거) | 6장 |
| `AppScaffold` (`NavigationSuiteScaffold`) | 7-2 |
| 목록-상세 스켈레톤, 패널 UI(`NoteListPane`, `NoDetailSelected`) | 8장 |
| `NoteListDetail` 라우트, 딥링크 | 9-1, 9-2 |
| `CenteredContent`, `NoteCard`, 적응형 격자 | 10장 |
| `NoteListDetailScreen` (전체) | 13-4 |
| 테스트 | 14장 |

위 코드를 그대로 사용한다. `TopLevelTab`, `navigateToTab`, `TabReselectEvents`, `CollectEffects`, `navigateIfResumed`는 네비게이션 문서의 코드를 그대로 쓴다.

## 16-3. 최상위: spec 읽어서 내려주기

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        val splash = installSplashScreen()
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()

        setContent {
            AppTheme {
                val spec = rememberAdaptiveSpec()          // 창 정보는 여기서 한 번만 읽는다
                AppRoot(spec = spec)
            }
        }
    }
}

@Composable
fun AppRoot(spec: AdaptiveSpec, viewModel: RootViewModel = hiltViewModel()) {
    val entry by viewModel.state.collectAsStateWithLifecycle()
    when (entry) {
        AppEntryState.Loading -> Unit
        AppEntryState.NeedsOnboarding -> OnboardingScreen()
        AppEntryState.NeedsLogin -> LoginNavGraph()
        AppEntryState.Ready -> AppScaffold(spec = spec)
    }
}
```

## 16-4. NavHost의 탭 루트

```kotlin
@Composable
fun AppNavHost(navController: NavHostController, spec: AdaptiveSpec, modifier: Modifier = Modifier) {
    NavHost(navController, startDestination = NotesGraph, modifier = modifier) {

        navigation<NotesGraph>(startDestination = NoteListDetail()) {
            composable<NoteListDetail>(
                deepLinks = listOf(navDeepLink<NoteListDetail>(basePath = "myapp://note")),
            ) { entry ->
                val route = entry.toRoute<NoteListDetail>()
                NoteListDetailScreen(
                    initialNoteId = route.noteId,
                    onEdit = { id -> navController.navigateIfResumed(entry, NoteEdit(id)) },
                )
            }
        }

        navigation<SettingsGraph>(startDestination = SettingsHome) {
            composable<SettingsHome> {
                SettingsHomeScreen(spec = spec)        // 폭 제한(CenteredContent)을 spec으로 적용
            }
        }

        // NoteEdit, CategoryPicker, ConfirmDelete ... -> 네비게이션 문서의 noteFlowDestinations
    }
}
```

## 16-5. 문자열 리소스

```xml
<!-- res/values/strings.xml -->
<string name="select_a_note">메모를 선택해 주세요</string>
<string name="pane_note_list">메모 목록</string>
<string name="pane_note_detail">메모 상세</string>
```

## 16-6. 매니페스트

```xml
<application
    android:enableOnBackInvokedCallback="true" ...>

    <!-- 세로 고정, resizeableActivity=false, min/maxAspectRatio는 두지 않는다 -->
    <activity
        android:name=".MainActivity"
        android:exported="true"
        android:launchMode="singleTop"
        android:configChanges="orientation|screenSize|smallestScreenSize|screenLayout" />
</application>
```

`configChanges`는 선택 사항이다. 재생성을 그대로 두는 방식이 더 안전한 기본값이다. (6-3)

## 16-7. 의존성

```kotlin
// build.gradle.kts (app)
implementation("androidx.compose.material3:material3:<최신 버전>")
implementation("androidx.compose.material3.adaptive:adaptive:<최신 버전>")
implementation("androidx.compose.material3.adaptive:adaptive-layout:<최신 버전>")
implementation("androidx.compose.material3.adaptive:adaptive-navigation:<최신 버전>")
implementation("androidx.compose.material3:material3-adaptive-navigation-suite:<최신 버전>")

implementation("androidx.navigation:navigation-compose:<2.8 이상>")
implementation("androidx.hilt:hilt-navigation-compose:<최신 버전>")
implementation("androidx.lifecycle:lifecycle-runtime-compose:<최신 버전>")

// 창 크기 클래스 계산 (adaptive 라이브러리가 가져오지만, 테스트에서 직접 쓰면 명시)
testImplementation("androidx.window:window-core:<1.5 이상>")
testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:<최신 버전>")
androidTestImplementation("androidx.compose.ui:ui-test-junit4:<최신 버전>")

// 프리뷰
debugImplementation("androidx.compose.ui:ui-tooling:<최신 버전>")
```

<br>

# 정리

1. 적응형 레이아웃은 "폰 UI를 키우는 것"이 아니라 **창 크기와 자세가 바뀌는 환경에서 같은 앱이 알맞게 다시 배치되는 것**이다. Android 16 대상 앱은 큰 화면에서 방향, 크기, 종횡비 제한이 무시되므로 세로 고정에 의존할 수 없고, API 37을 대상으로 하면 옵트아웃도 사라진다.
2. 판단 기준은 기기 종류가 아니라 **Window Size Class**(compact 600dp 미만 / medium / expanded 840dp 이상 / large 1200dp 이상)다. 분할 화면, 폴더블, 자유 창에서 창 크기는 계속 바뀌므로 `isTablet`을 쓰지 않는다. 창 정보는 최상위에서 한 번 읽어 **`AdaptiveSpec`** 으로 정리하고, 화면은 이를 파라미터로 받는다.
3. 창 크기는 데이터가 아니라 **표현**이다. ViewModel은 창 크기를 모르고, 같은 상태를 UI가 한 패널 또는 두 패널로 배치한다. `isTwoPane` 같은 값을 ViewModel 상태에 넣지 않는다.
4. 내비게이션은 `NavigationSuiteScaffold`가 창 크기에 맞춰 하단 바, 레일, 드로어를 자동 전환한다. 탭 루트가 아닌 화면에서는 `None`으로 숨기고, 시작 라우트에 인자가 있다면 `KClass`로 비교한다.
5. 목록-상세는 `NavigableListDetailPaneScaffold`가 한 패널 ↔ 두 패널 전환, 뒤로 가기, 예측 뒤로 가기를 처리한다. **선택 상태의 원천은 navigator 하나**이고, 목록에서 선택을 강조하는 것은 두 패널이 함께 보일 때만, 상세의 뒤로 가기 버튼은 목록이 숨겨져 있을 때만, 선택이 없을 때는 빈 상태를 보여준다.
6. 상태는 크기 변화를 견뎌야 한다. 방향 전환과 리사이즈는 Activity를 재생성하므로 비즈니스 상태는 ViewModel, 선택과 입력은 `rememberSaveable`에 두고, **스크롤 상태는 scaffold 바깥**에 둬서 폴더블을 접고 펼쳐도 유지한다. 딥링크로 열린 항목은 최초 한 번만 선택에 반영한다.
7. 한 화면 안에서는 앱 수준 판단은 `AdaptiveSpec`으로, 재사용 컴포넌트는 자신이 받은 제약(`BoxWithConstraints`, `GridCells.Adaptive`)으로 판단한다. 텍스트 중심 화면은 최대 폭을 제한해서 가운데에 두고, 가로 모드를 위해 스크롤을 항상 둔다.
8. 큰 화면은 키보드와 마우스로도 쓴다. 포커스 순서, 단축키, 호버, 우클릭, 패널 제목(`paneTitle`)과 큰 폰트에서의 잘림을 확인한다.
9. 테스트는 `AdaptiveSpec`의 breakpoint 경계를 순수 함수 테스트로 고정하고, `@PreviewScreenSizes`와 스크린샷 테스트로 여러 크기를 확인하며, 리사이즈 가능한 에뮬레이터로 접기/펴기, 분할 화면, 회전을 수동 검증한다. 어댑티브 API 중 실험적인 것은 몇 개 래퍼에 모아서 버전 변경의 영향을 줄인다.
10. 흔한 실수는 `isTablet` 분기, 방향 고정, 패널 안에서 창 폭으로 판단, 콘텐츠를 가장자리까지 늘림, 화면마다 breakpoint 중복, 레이아웃 정보를 ViewModel에 저장, 선택 상태 이중 관리, 스크롤 상태를 패널 안에 둠, 큰 화면에서도 전체 화면 상세 이동, 딥링크 ID 반복 적용, 하단 바 고정, `configChanges`에 `uiMode`/`locale` 선언, 폰 하나로만 확인이다.
