# Jetpack Compose 애니메이션과 화면 전환: Shared Element, AnimatedContent, 전환 설계

## 목차

1.  개요: 애니메이션은 상태 변화의 설명이다
2.  전체 구조와 구성 요소
3.  가장 기본적인 구현
4.  애니메이션 설계 원칙
5.  Compose 애니메이션 API 선택
6.  AnimatedVisibility
7.  AnimatedContent
8.  updateTransition
9.  animate\*AsState와 Animatable
10. Shared Element Transition
11. Navigation Compose 화면 전환
12. 제스처와 스크롤 기반 애니메이션
13. 성능과 안정성
14. 접근성 및 테스트
15. 흔한 실수
16. 전체 예제 및 체크리스트

------------------------------------------------------------------------

# 1. 개요: 애니메이션은 상태 변화의 설명이다

애니메이션은 화면을 화려하게 만드는 장식이 아니다. 사용자가 실행한
동작의 결과와 UI 상태의 변화를 자연스럽게 연결하는 피드백이다.

목록에서 항목을 눌러 상세 화면으로 이동할 때 선택한 카드가 상세 화면의
이미지와 제목으로 이어져 보이면 사용자는 두 화면의 관계를 쉽게 이해한다.
반대로 모든 화면이 무조건 좌우로 밀리거나 여러 요소가 동시에 튀면 전환이
오히려 방해가 된다.

Compose에서 자주 발생하는 문제는 다음과 같다.

1.  **상태 변화와 애니메이션이 분리된다.** 애니메이션 값만 바꾸고 실제
    UI 상태는 별도로 관리해 화면이 순간적으로 튄다.
2.  **전환 API를 목적과 다르게 사용한다.** 단일 속성 변화에
    `AnimatedContent`를 쓰거나, 여러 속성을 각각 독립 애니메이션으로
    구현해 타이밍이 어긋난다.
3.  **화면 전환이 맥락을 잃는다.** 목록과 상세 화면 사이에서 사용자가
    선택한 요소가 연결되지 않는다.
4.  **레이아웃이 흔들린다.** 콘텐츠 크기 변화와 텍스트 줄바꿈이
    애니메이션과 충돌한다.
5.  **애니메이션이 성능을 떨어뜨린다.** 프레임마다 비싼 계산과 레이아웃
    측정이 반복된다.
6.  **뒤로 가기와 빠른 연속 입력에서 상태가 꼬인다.** 전환 중 새로운
    상태가 들어오면 이전 애니메이션과 화면이 충돌한다.

해결 원칙은 다음과 같다.

-   상태를 먼저 설계하고 애니메이션은 상태 변화의 결과로 실행한다.
-   가장 단순한 API를 선택한다.
-   같은 화면 계층과 같은 종류의 동작에는 일관된 방향과 속도를 사용한다.
-   공유 요소는 안정적인 key로 식별한다.
-   레이아웃 애니메이션과 그리기 애니메이션을 구분한다.
-   실제 기기에서 프레임 드롭, 입력 지연, 뒤로 가기까지 확인한다.

이 문서는 Jetpack Compose Animation 및 Navigation Compose를 기준으로
한다. Shared Element API와 Navigation 전환 API는 버전에 따라 실험적
표시와 사용 방식이 달라질 수 있으므로 프로젝트에서 사용하는 버전의
문서를 확인한다.

  -----------------------------------------------------------------------
  항목                                기준
  ----------------------------------- -----------------------------------
  기본 애니메이션                     Compose Animation

  콘텐츠 교체                         `AnimatedContent`

  표시/숨김                           `AnimatedVisibility`

  여러 속성 전환                      `updateTransition`

  공유 요소                           `SharedTransitionLayout`,
                                      `sharedElement`, `sharedBounds`

  화면 이동                           Navigation Compose

  성능 확인                           Layout Inspector, System Trace,
                                      Macrobenchmark
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 2. 전체 구조와 구성 요소

## 2-1. 애니메이션의 기본 흐름

``` text
사용자 이벤트
    |
    v
상태 변경 (State / ViewModel / Navigation)
    |
    v
Target State 결정
    |
    v
Animation API가 현재 값 -> 목표 값 보간
    |
    v
Composition / Layout / Draw
    |
    v
화면에 프레임 표시
```

Compose 애니메이션은 현재 상태와 목표 상태를 기준으로 동작한다. 개발자가
매 프레임 값을 직접 계산하기보다 목표 상태를 선언하면 Compose가 중간
값을 만든다.

## 2-2. 주요 API

  --------------------------------------------------------------------------
  API                        역할                    대표 사용 사례
  -------------------------- ----------------------- -----------------------
  `animate*AsState`          단일 값의 목표 값 변화  alpha, 크기, 색상

  `Animatable`               명령형으로 제어하는 값  드래그 후 복귀, 순차
                                                     동작

  `Transition` /             하나의 상태에 연결된    선택에 따른
  `updateTransition`         여러 속성               색상·크기·아이콘

  `AnimatedVisibility`       콘텐츠 표시 및 숨김     펼침 영역, 툴팁

  `AnimatedContent`          상태에 따라 콘텐츠 교체 탭, 숫자, 페이지

  `Crossfade`                콘텐츠를 교차 페이드로  간단한 화면 조각
                             교체                    

  `animateContentSize`       콘텐츠 크기 변경        설명 펼치기

  `SharedTransitionLayout`   공유 요소 전환 범위     목록 → 상세
                             제공                    

  `sharedElement`            동일 요소의 정체성을    썸네일 → 상세 이미지
                             공유                    

  `sharedBounds`             서로 다른 콘텐츠 영역의 카드 → 상세 헤더
                             경계 전환               
  --------------------------------------------------------------------------

## 2-3. 애니메이션의 세 요소

  요소             설명                     예
  ---------------- ------------------------ -------------------
  Target state     도달해야 하는 상태       `expanded = true`
  Animation spec   시간과 움직임의 규칙     `tween`, `spring`
  Animated value   프레임마다 보간되는 값   alpha 0f → 1f

``` kotlin
val alpha by animateFloatAsState(
    targetValue = if (visible) 1f else 0f,
    label = "contentAlpha",
)
```

## 2-4. API 선택 기준

  원하는 결과                         우선 검토할 API
  ----------------------------------- -----------------------------------
  투명도·회전·색상 하나 변경          `animate*AsState`
  여러 속성이 같은 상태에 맞춰 변경   `updateTransition`
  UI 추가·제거                        `AnimatedVisibility`
  콘텐츠 자체 교체                    `AnimatedContent`
  단순 페이드 교체                    `Crossfade`
  콘텐츠 크기 변화                    `animateContentSize`
  목록과 상세의 동일 요소 연결        Shared Element
  드래그에 따른 직접 제어             `Animatable` 또는 드래그 상태 API

------------------------------------------------------------------------

# 3. 가장 기본적인 구현

``` kotlin
@Composable
fun BasicAnimatedButton(
    selected: Boolean,
    onClick: () -> Unit,
) {
    val scale by animateFloatAsState(
        targetValue = if (selected) 1.15f else 1f,
        label = "iconScale",
    )

    val color by animateColorAsState(
        targetValue = if (selected) Color(0xFF6750A4) else Color.Gray,
        label = "iconColor",
    )

    IconButton(onClick = onClick) {
        Icon(
            imageVector = if (selected) Icons.Default.Favorite else Icons.Default.FavoriteBorder,
            contentDescription = if (selected) "좋아요 취소" else "좋아요",
            tint = color,
            modifier = Modifier.graphicsLayer {
                scaleX = scale
                scaleY = scale
            },
        )
    }
}
```

-   `selected`가 바뀌면 목표 색상과 크기가 바뀐다.
-   Compose가 중간 값을 계산해 자연스럽게 전환한다.
-   `graphicsLayer`에서 scale을 적용해 매 프레임 레이아웃을 다시
    측정하지 않는다.
-   실제 선택 상태는 상위에서 관리한다.

단순한 목표 값 변화는 `animate*AsState`로 충분하다. 처음부터
`Animatable`이나 직접 프레임을 제어하는 코드를 만들 필요는 없다.

------------------------------------------------------------------------

# 4. 애니메이션 설계 원칙

## 4-1. 움직임의 목적을 먼저 정한다

  목적          예시                   적합한 움직임
  ------------- ---------------------- ------------------------
  피드백        버튼 선택, 북마크      짧은 scale·color 변화
  구조 설명     메뉴 열기, 상세 진입   위치·크기·투명도
  연속성        썸네일 → 상세 이미지   Shared Element
  상태 안내     로딩, 진행률           값 변화, 제한된 반복
  공간 관계     하위 패널 표시         아래에서 나타나기
  콘텐츠 교체   탭 변경                Fade 또는 Slide + Fade

애니메이션이 동작의 의미를 더 잘 설명하지 못한다면 추가하지 않는 편이
낫다.

## 4-2. 전환 계층 구분

``` text
앱 화면 전환
  └─ 목록 -> 상세

화면 내부 콘텐츠 전환
  └─ 탭 A -> 탭 B

컴포넌트 상태 전환
  └─ 접힘 -> 펼침

시각 속성 변화
  └─ 회색 -> 강조 색상
```

화면 전환은 Navigation 계층, 화면 내부 콘텐츠 교체는 `AnimatedContent`,
컴포넌트 상태는 해당 컴포넌트에서 관리한다.

## 4-3. AnimationSpec

``` kotlin
val alpha by animateFloatAsState(
    targetValue = if (visible) 1f else 0f,
    animationSpec = tween(
        durationMillis = 220,
        easing = FastOutSlowInEasing,
    ),
    label = "alpha",
)
```

  AnimationSpec          특징                                사용 사례
  ---------------------- ----------------------------------- ------------------
  `tween`                지정 시간 동안 easing에 따라 보간   일반 UI 전환
  `spring`               물리 기반으로 목표에 접근           눌림, 크기, 복귀
  `keyframes`            특정 시점의 값을 지정               단계가 있는 강조
  `snap`                 즉시 목표 값으로 변경               즉시 반영할 상태
  `repeatable`           지정 횟수 반복                      제한된 주의 환기
  `infiniteRepeatable`   무한 반복                           로딩

시간은 디자인 시스템에서 역할별로 정한다. 예를 들어 버튼 피드백은
100\~180ms, 작은 콘텐츠 전환은 150\~250ms, 주요 화면 전환은 250\~400ms
범위를 시작점으로 검토할 수 있다. 이는 절대 규칙이 아니다.

## 4-4. 전환 중 입력 처리

애니메이션이 진행 중일 때도 입력이 들어올 수 있다. 다음 동작을 정한다.

-   빠르게 두 번 탭하면 마지막 상태를 목표로 할 것인가?
-   전환 중 뒤로 가기를 허용할 것인가?
-   로딩 중 버튼을 비활성화할 것인가?
-   이전 화면으로 돌아갈 때 진행 중 애니메이션을 취소할 것인가?

상태 기반 API는 새 목표 값이 들어오면 새 목표로 이어서 전환한다.
Navigation back stack과 공유 요소의 생명주기는 별도로 검증한다.

------------------------------------------------------------------------

# 5. Compose 애니메이션 API 선택

## 5-1. animate\*AsState

``` kotlin
val size by animateDpAsState(
    targetValue = if (expanded) 180.dp else 64.dp,
    label = "boxSize",
)

Box(
    Modifier
        .size(size)
        .background(MaterialTheme.colorScheme.primary),
)
```

장점: - 코드가 짧고 선언적이다. - 상태가 바뀌면 자동으로 새 목표 값으로
전환한다. - 일반적인 UI 속성 변화에 적합하다.

애니메이션을 명령형으로 중단하거나 순차 실행해야 한다면 `Animatable`을
검토한다. 여러 속성이 같은 상태에 종속되면 `updateTransition`으로
묶는다.

## 5-2. Crossfade

``` kotlin
Crossfade(
    targetState = selectedTab,
    label = "tabContent",
) { tab ->
    when (tab) {
        Tab.Home -> HomeContent()
        Tab.Profile -> ProfileContent()
    }
}
```

두 콘텐츠가 겹쳐 보이는 시간이 생긴다. 공간 이동이나 공유 요소 연결이
필요한 경우에는 적합하지 않다.

## 5-3. animateContentSize

``` kotlin
Column(
    modifier = Modifier
        .fillMaxWidth()
        .animateContentSize()
        .background(MaterialTheme.colorScheme.surface)
        .padding(16.dp),
) {
    Text("공지사항")
    if (expanded) {
        Text("추가 설명이 여기에 표시됩니다.")
    }
}
```

콘텐츠 크기 변경을 애니메이션한다. 콘텐츠 표시 여부 자체를 부드럽게
처리하고 싶다면 `AnimatedVisibility`와 조합할 수 있다. Modifier 순서에
따라 크기와 배경, 클릭 영역의 동작이 달라질 수 있으므로 확인한다.

------------------------------------------------------------------------

# 6. AnimatedVisibility: 나타남과 사라짐

## 6-1. 기본 사용법

``` kotlin
@Composable
fun ExpandableMessage(visible: Boolean) {
    AnimatedVisibility(
        visible = visible,
        enter = fadeIn() + expandVertically(),
        exit = fadeOut() + shrinkVertically(),
    ) {
        Text(
            text = "추가 안내 내용입니다.",
            modifier = Modifier
                .fillMaxWidth()
                .padding(16.dp),
        )
    }
}
```

`AnimatedVisibility`는 표시 여부에 따라 콘텐츠를 추가하거나 제거한다.
`enter`와 `exit`에서 나타날 때와 사라질 때의 움직임을 각각 지정한다.

## 6-2. 자주 사용하는 전환

  Enter                     Exit                       효과
  ------------------------- -------------------------- ----------------
  `fadeIn()`                `fadeOut()`                투명도 변화
  `slideInVertically()`     `slideOutVertically()`     세로 이동
  `slideInHorizontally()`   `slideOutHorizontally()`   가로 이동
  `expandVertically()`      `shrinkVertically()`       세로 크기 변화
  `expandHorizontally()`    `shrinkHorizontally()`     가로 크기 변화
  `scaleIn()`               `scaleOut()`               크기 변화
  `expandIn()`              `shrinkOut()`              전체 크기 변화

``` kotlin
AnimatedVisibility(
    visible = visible,
    enter = fadeIn(tween(180)) + slideInVertically(
        animationSpec = tween(220),
        initialOffsetY = { it / 3 },
    ),
    exit = fadeOut(tween(120)) + slideOutVertically(
        animationSpec = tween(180),
        targetOffsetY = { it / 3 },
    ),
) {
    MenuContent()
}
```

## 6-3. 자식별 전환

`AnimatedVisibility` 콘텐츠는 `AnimatedVisibilityScope`를 제공한다.
`animateEnterExit`로 특정 자식만 다른 방식으로 움직일 수 있다.

``` kotlin
AnimatedVisibility(
    visible = visible,
    enter = fadeIn(),
    exit = fadeOut(),
) {
    Row {
        Icon(
            imageVector = Icons.Default.Info,
            contentDescription = null,
            modifier = Modifier.animateEnterExit(
                enter = slideInHorizontally { -it / 2 },
                exit = slideOutHorizontally { -it / 2 },
            ),
        )
        Text("안내 메시지")
    }
}
```

부모와 자식에 각각 전환을 적용하면 효과가 합성된다. 의도하지 않은 이동
거리나 투명도 변화가 생기지 않도록 확인한다.

## 6-4. MutableTransitionState

처음부터 애니메이션을 실행하거나 현재 표시 상태와 목표 상태를 구분해야
할 때 사용한다.

``` kotlin
val visibilityState = remember {
    MutableTransitionState(false).apply {
        targetState = true
    }
}

AnimatedVisibility(
    visibleState = visibilityState,
    enter = fadeIn(),
    exit = fadeOut(),
) {
    WelcomeContent()
}
```

`currentState`, `targetState`, `isIdle`을 통해 전환 상태를 확인할 수
있다. 단순 표시 여부만 필요하다면 Boolean 기반 API로 충분하다.

------------------------------------------------------------------------

# 7. AnimatedContent: 상태에 따른 콘텐츠 교체

## 7-1. 기본 사용법

``` kotlin
@Composable
fun PageContent(page: Int) {
    AnimatedContent(
        targetState = page,
        label = "pageContent",
    ) { targetPage ->
        when (targetPage) {
            0 -> HomePage()
            1 -> SearchPage()
            else -> ProfilePage()
        }
    }
}
```

람다 안에서는 외부의 `page`가 아니라 전달받은 `targetPage`를 사용한다.
그래야 전환 중 이전 콘텐츠와 새 콘텐츠를 구분할 수 있다.

## 7-2. 전환 방향 지정

``` kotlin
AnimatedContent(
    targetState = page,
    transitionSpec = {
        if (targetState > initialState) {
            slideInHorizontally { width -> width } + fadeIn() togetherWith
                slideOutHorizontally { width -> -width } + fadeOut()
        } else {
            slideInHorizontally { width -> -width } + fadeIn() togetherWith
                slideOutHorizontally { width -> width } + fadeOut()
        }
    },
    label = "pageSlide",
) { targetPage ->
    PageContent(page = targetPage)
}
```

-   `initialState`: 전환이 시작된 상태
-   `targetState`: 도달할 상태
-   `togetherWith`: 들어오는 콘텐츠와 나가는 콘텐츠의 전환을 연결
-   `using`: `ContentTransform`에 크기 변환 등을 추가할 때 사용

순서를 정의할 수 있는 페이지 상태에는 방향 기반 전환이 유용하다. 서로
다른 화면 계층의 상태를 단순 숫자 비교로 판단하지 않는다.

## 7-3. 콘텐츠 크기 변화

``` kotlin
AnimatedContent(
    targetState = expanded,
    transitionSpec = {
        (fadeIn() togetherWith fadeOut()).using(
            SizeTransform(clip = false),
        )
    },
    label = "detailContent",
) { isExpanded ->
    if (isExpanded) DetailedContent() else CompactContent()
}
```

`clip = false`는 콘텐츠가 컨테이너 경계를 벗어나 그려질 수 있게 한다.
주변 UI와 겹치거나 화면 밖으로 나가지 않는지 확인한다.

## 7-4. contentKey

상태가 달라도 실제 콘텐츠가 동일하다면 `contentKey`로 같은 콘텐츠임을
표현할 수 있다.

``` kotlin
AnimatedContent(
    targetState = uiState,
    contentKey = { state ->
        if (state.isLoading) "loading" else state.contentId
    },
    label = "screenContent",
) { state ->
    ScreenContent(state)
}
```

`contentKey`는 애니메이션 콘텐츠의 정체성을 제어한다. 실제 콘텐츠를
구분하는 안정적인 값을 선택한다.

------------------------------------------------------------------------

# 8. updateTransition: 여러 속성을 하나의 상태 전환으로 묶기

선택 상태 하나에 따라 배경색, 크기, 회전, 텍스트 색상이 함께 바뀐다면
각각 `animate*AsState`를 호출할 수도 있다. 여러 속성이 같은 상태 전환을
공유한다면 `updateTransition`으로 묶는 편이 관리하기 쉽다.

``` kotlin
@Composable
fun SelectableCard(
    selected: Boolean,
    onClick: () -> Unit,
) {
    val transition = updateTransition(
        targetState = selected,
        label = "cardSelection",
    )

    val background by transition.animateColor(label = "background") { isSelected ->
        if (isSelected) Color(0xFFE8DEF8) else Color.White
    }

    val scale by transition.animateFloat(label = "scale") { isSelected ->
        if (isSelected) 1.03f else 1f
    }

    val rotation by transition.animateFloat(label = "rotation") { isSelected ->
        if (isSelected) 2f else 0f
    }

    Box(
        modifier = Modifier
            .graphicsLayer {
                scaleX = scale
                scaleY = scale
                rotationZ = rotation
            }
            .background(background)
            .clickable(onClick = onClick)
            .padding(20.dp),
    ) {
        Text("선택 카드")
    }
}
```

상태가 늘어날수록 각 애니메이션의 매핑을 명확하게 작성한다. 여러
Boolean을 조합하면 불가능한 조합이 생길 수 있으므로 의미 있는 상태를
enum 또는 sealed 타입으로 모델링하는 편이 안전하다.

------------------------------------------------------------------------

# 9. animate\*AsState와 Animatable

## 9-1. 비교

  항목          `animate*AsState`            `Animatable`
  ------------- ---------------------------- --------------------------
  제어 방식     목표 값 선언                 suspend 함수로 직접 제어
  목표 변경     상태가 바뀌면 자동 전환      `animateTo()` 호출
  중단·취소     새 목표 값으로 이어서 전환   `stop()`, `snapTo()` 등
  연속 동작     상태 API 조합                코루틴에서 순차 실행
  적합한 용도   일반 UI 속성 변화            제스처, 순차 애니메이션

## 9-2. Animatable 기본 사용

``` kotlin
@Composable
fun ShakeButton() {
    val offsetX = remember { Animatable(0f) }
    val scope = rememberCoroutineScope()

    Button(
        onClick = {
            scope.launch {
                offsetX.snapTo(0f)
                offsetX.animateTo(12f, tween(60))
                offsetX.animateTo(-12f, tween(60))
                offsetX.animateTo(0f, spring())
            }
        },
        modifier = Modifier.offset {
            IntOffset(offsetX.value.roundToInt(), 0)
        },
    ) {
        Text("다시 시도")
    }
}
```

`Animatable`은 순차 동작이나 현재 값에 기반한 제어가 필요할 때 적합하다.
단순히 Boolean에 따라 위치를 바꾸는 용도라면 `animateDpAsState` 등으로
충분하다.

## 9-3. 드래그 후 스프링 복귀

``` kotlin
@Composable
fun DraggableCard() {
    val offsetX = remember { Animatable(0f) }

    Box(
        modifier = Modifier
            .offset { IntOffset(offsetX.value.roundToInt(), 0) }
            .pointerInput(Unit) {
                detectDragGestures(
                    onDrag = { change, dragAmount ->
                        change.consume()
                        launch {
                            offsetX.snapTo(offsetX.value + dragAmount.x)
                        }
                    },
                    onDragEnd = {
                        launch {
                            offsetX.animateTo(
                                targetValue = 0f,
                                animationSpec = spring(
                                    dampingRatio = Spring.DampingRatioMediumBouncy,
                                ),
                            )
                        }
                    },
                )
            }
            .size(160.dp)
            .background(MaterialTheme.colorScheme.primary),
    )
}
```

위 코드는 개념 예제다. 실제 드래그 UI에서는 `anchoredDraggable` 또는
`draggable` 등 요구사항에 맞는 API를 우선 검토하고 경계·속도·취소·접근성
대체 동작을 구현한다.

## 9-4. LaunchedEffect에서 실행

``` kotlin
val alpha = remember { Animatable(0f) }

LaunchedEffect(messageId) {
    alpha.snapTo(0f)
    alpha.animateTo(1f)
}
```

효과의 key가 바뀌면 이전 작업이 취소되고 새 작업이 시작된다.
`messageId`가 실제로 애니메이션을 다시 시작해야 하는 상태인지 확인한다.

------------------------------------------------------------------------

# 10. Shared Element Transition: 화면 사이의 연속성

## 10-1. Shared Element란?

서로 다른 화면에 있는 동일한 UI 요소가 하나의 요소처럼 이어져 보이게
하는 전환이다.

``` text
목록 화면                         상세 화면

┌──────────────┐                 ┌────────────────────┐
│ ┌──────┐     │                 │                    │
│ │ 사진 │ 제목│   ---------->   │       사진         │
│ └──────┘     │                 │                    │
│ 다른 항목    │                 │ 제목               │
└──────────────┘                 │ 상세 설명          │
                                 └────────────────────┘
```

목록 썸네일이 상세 화면의 큰 이미지로 확장되고, 제목이나 카드 영역도
함께 이어지게 만들 수 있다.

## 10-2. 핵심 API

  API                              역할
  -------------------------------- -------------------------------------------
  `SharedTransitionLayout`         공유 요소 전환을 관리하는 범위
  `SharedTransitionScope`          공유 요소 Modifier를 사용할 수 있는 scope
  `AnimatedVisibilityScope`        요소의 표시·숨김 전환 scope
  `Modifier.sharedElement()`       동일 요소를 화면 사이에서 연결
  `Modifier.sharedBounds()`        서로 다른 콘텐츠의 경계 영역을 연결
  `rememberSharedContentState()`   공유 요소의 key와 상태를 기억

Shared Element API는 Compose 버전에 따라 실험적 API일 수 있다. 프로젝트
버전에 맞는 `@OptIn(ExperimentalSharedTransitionApi::class)` 필요 여부와
Navigation 연동 방식을 확인한다.

## 10-3. 기본 구조

두 화면이 동일한 `SharedTransitionLayout` 범위 안에 있고, 각각의
콘텐츠가 같은 key를 사용해야 한다.

``` kotlin
@OptIn(ExperimentalSharedTransitionApi::class)
@Composable
fun SharedElementSample(selected: Boolean) {
    SharedTransitionLayout {
        AnimatedContent(
            targetState = selected,
            label = "sharedContent",
        ) { isSelected ->
            if (isSelected) {
                DetailContent(
                    sharedTransitionScope = this@SharedTransitionLayout,
                    animatedVisibilityScope = this,
                )
            } else {
                ListContent(
                    sharedTransitionScope = this@SharedTransitionLayout,
                    animatedVisibilityScope = this,
                )
            }
        }
    }
}
```

실제 프로젝트에서는 화면마다 Composable을 분리하고
`SharedTransitionScope`와 `AnimatedVisibilityScope`를 필요한 하위 요소로
전달한다.

## 10-4. sharedElement 적용

``` kotlin
@OptIn(ExperimentalSharedTransitionApi::class)
@Composable
fun NoteThumbnail(
    note: NoteUi,
    sharedTransitionScope: SharedTransitionScope,
    animatedVisibilityScope: AnimatedVisibilityScope,
    onClick: () -> Unit,
) {
    with(sharedTransitionScope) {
        Image(
            painter = rememberAsyncImagePainter(note.imageUrl),
            contentDescription = "${note.title} 이미지",
            modifier = Modifier
                .size(88.dp)
                .sharedElement(
                    state = rememberSharedContentState(key = "note-image-${note.id}"),
                    animatedVisibilityScope = animatedVisibilityScope,
                )
                .clickable(onClick = onClick),
        )
    }
}
```

상세 화면에서도 같은 key를 사용한다.

``` kotlin
@OptIn(ExperimentalSharedTransitionApi::class)
@Composable
fun NoteDetailImage(
    note: NoteUi,
    sharedTransitionScope: SharedTransitionScope,
    animatedVisibilityScope: AnimatedVisibilityScope,
) {
    with(sharedTransitionScope) {
        Image(
            painter = rememberAsyncImagePainter(note.imageUrl),
            contentDescription = "${note.title} 이미지",
            modifier = Modifier
                .fillMaxWidth()
                .height(280.dp)
                .sharedElement(
                    state = rememberSharedContentState(key = "note-image-${note.id}"),
                    animatedVisibilityScope = animatedVisibilityScope,
                ),
        )
    }
}
```

이 코드는 API 구조를 설명하는 예제다. 실제 앱에서는 이미지 로딩 상태,
콘텐츠 크기, 화면 생명주기, 전환 범위와 Navigation 연동을 함께 처리해야
한다.

## 10-5. key 설계

``` kotlin
rememberSharedContentState(
    key = "note-title-${note.id}",
)
```

좋은 key: - 도메인의 고유 ID를 포함한다. - 목록과 상세 화면에서 같은
규칙을 사용한다. - 여러 항목이 동시에 존재해도 충돌하지 않는다.

피해야 할 key: - 목록 index - `hashCode()`만 사용한 값 - 매번 새로
생성되는 임의 값 - 화면마다 서로 다른 key 규칙

같은 화면에 같은 key를 가진 요소가 동시에 여러 개 존재하면 잘못된
요소끼리 연결될 수 있다.

## 10-6. sharedElement와 sharedBounds

  -----------------------------------------------------------------------
  구분                    sharedElement           sharedBounds
  ----------------------- ----------------------- -----------------------
  목적                    동일한 시각 요소의      서로 다른 콘텐츠 영역의
                          연속성                  경계 연속성

  대표 예                 썸네일 → 상세 이미지    목록 카드 → 상세 헤더

  콘텐츠                  같은 요소가 화면        내부 콘텐츠가 달라도
                          사이에서 이어짐         경계를 공유

  고려 사항               이미지 비율, crop, 정렬 내부 콘텐츠 배치와 크기
                                                  변화
  -----------------------------------------------------------------------

`sharedBounds`는 카드와 상세 헤더처럼 내부 콘텐츠가 달라도 바깥 영역의
크기와 위치를 이어주고 싶을 때 유용하다.

## 10-7. 연결되지 않은 콘텐츠

공유 요소로 연결되지 않은 텍스트나 버튼은 일반 전환으로 처리할 수 있다.

``` kotlin
AnimatedVisibility(
    visible = showDetails,
    enter = fadeIn(),
    exit = fadeOut(),
) {
    Text("상세 설명")
}
```

이미지와 제목은 공유 요소로 연결하고 상세 설명은 짧게 페이드인하는
식으로 역할을 나눈다.

## 10-8. Shared Element 문제 진단

  ------------------------------------------------------------------------
  문제                    원인                     확인 및 대응
  ----------------------- ------------------------ -----------------------
  요소가 연결되지 않음    key 불일치               양쪽 key와 scope 확인

  엉뚱한 요소가 연결됨    key 중복                 도메인 ID 포함

  이미지가 튐             크기·비율·contentScale   양쪽 정렬과 crop 검토
                          차이                     

  전환 중 깜빡임          한쪽 요소가 일찍 제거됨  scope와 visibility 확인

  뒤로 가기에서 연결 안   back stack과 scope 문제  pop 전환과 생명주기
  됨                                               확인

  Lazy 목록에서 연결 안   시작 항목이              key와 항목 유지 확인
  됨                      제거·재사용됨            
  ------------------------------------------------------------------------

------------------------------------------------------------------------

# 11. Navigation Compose 화면 전환

## 11-1. 화면 전환은 Navigation 계층에서 관리한다

``` kotlin
NavHost(
    navController = navController,
    startDestination = "home",
) {
    composable("home") {
        HomeScreen(
            onOpenDetail = { id ->
                navController.navigate("detail/$id")
            },
        )
    }

    composable("detail/{id}") { entry ->
        val id = entry.arguments?.getString("id")
        DetailScreen(id = id)
    }
}
```

기본 전환을 먼저 사용하고 앱의 탐색 구조에 맞는 일관된 화면 전환이
필요할 때 destination별 전환을 설정한다.

## 11-2. Destination 전환

Navigation Compose 버전에 따라 `composable` 또는 `NavHost`에
`enterTransition`, `exitTransition`, `popEnterTransition`,
`popExitTransition`을 지정할 수 있다.

``` kotlin
composable(
    route = "detail/{id}",
    enterTransition = {
        slideIntoContainer(
            towards = AnimatedContentTransitionScope.SlideDirection.Start,
            animationSpec = tween(300),
        ) + fadeIn(tween(180))
    },
    exitTransition = {
        slideOutOfContainer(
            towards = AnimatedContentTransitionScope.SlideDirection.Start,
            animationSpec = tween(300),
        ) + fadeOut(tween(180))
    },
    popEnterTransition = {
        slideIntoContainer(
            towards = AnimatedContentTransitionScope.SlideDirection.End,
            animationSpec = tween(300),
        ) + fadeIn(tween(180))
    },
    popExitTransition = {
        slideOutOfContainer(
            towards = AnimatedContentTransitionScope.SlideDirection.End,
            animationSpec = tween(300),
        ) + fadeOut(tween(180))
    },
) {
    DetailScreen()
}
```

API는 Navigation Compose 버전에 따라 사용 가능 여부와 scope 타입이 다를
수 있다. 프로젝트에서 사용하는 `NavHost` 및 destination transition API를
확인한다.

## 11-3. Forward와 pop 방향

  동작                      일반적인 방향
  ------------------------- ------------------------------------
  목록 → 상세               앞으로 이동
  상세 → 목록 (뒤로 가기)   이전 화면으로 복귀
  탭 전환                   계층 이동보다 콘텐츠 교체에 가까움
  모달 열기                 아래 또는 위에서 나타남
  전체 화면 흐름 종료       이전 흐름으로 복귀

오른쪽에서 왼쪽으로 이동하는 것이 항상 정답은 아니다. RTL 언어 지원,
플랫폼 관습, 앱의 내비게이션 구조에 맞춰 방향을 결정한다.

## 11-4. 화면 상태 복원

-   목록의 스크롤 위치
-   검색어와 필터
-   선택한 탭
-   상세 화면에서 돌아왔을 때의 입력 상태

상태는 Navigation back stack과 ViewModel, `rememberSaveable` 등 적절한
범위에 보관한다. 애니메이션을 위해 화면 상태를 임시로 복제하지 않는다.

## 11-5. Shared Element와 Navigation 연결

다음을 확인한다.

1.  목록과 상세 destination이 공유 요소 전환이 가능한 공통 scope 안에
    있는가?
2.  두 destination이 같은 공유 key를 사용하는가?
3.  이동과 pop 양쪽에서 시작 요소와 대상 요소가 적절히 존재하는가?
4.  Lazy 목록에서 선택한 항목이 전환에 필요한 시점까지 유지되는가?
5.  뒤로 가기, 빠른 연속 이동, 프로세스 복원 시에도 안전한가?

Shared Element scope와 destination 전환 API는 버전에 따라 통합 방법이
달라질 수 있다. 지원되는 통합 패턴을 확인하고, 맞지 않으면 기본 NavHost
전환부터 적용한다.

------------------------------------------------------------------------

# 12. 제스처와 스크롤 기반 애니메이션

## 12-1. 스크롤에 따라 헤더 이동

``` kotlin
@Composable
fun CollapsingHeader(listState: LazyListState) {
    Box(
        modifier = Modifier
            .fillMaxWidth()
            .height(180.dp)
            .graphicsLayer {
                translationY = -listState.firstVisibleItemScrollOffset * 0.3f
            }
            .background(MaterialTheme.colorScheme.primary),
    ) {
        Text(
            text = "최근 문서",
            modifier = Modifier.align(Alignment.BottomStart).padding(16.dp),
            color = Color.White,
        )
    }
}
```

실제 구현에서는 `firstVisibleItemIndex`와 offset을 함께 고려하고, 고빈도
상태를 컴포지션에서 직접 읽지 않도록 람다 Modifier나 `graphicsLayer`
블록 안에서 읽는다.

## 12-2. 스크롤 진행률

``` kotlin
val scrollProgress by remember {
    derivedStateOf {
        (listState.firstVisibleItemScrollOffset / 600f).coerceIn(0f, 1f)
    }
}

Box(
    Modifier.graphicsLayer {
        alpha = 1f - scrollProgress
        scaleX = 1f - scrollProgress * 0.1f
        scaleY = 1f - scrollProgress * 0.1f
    },
)
```

프레임마다 바뀌는 값이 레이아웃이나 그리기에만 필요하다면
`graphicsLayer {}` 내부에서 상태를 직접 읽어 컴포지션 무효화를 줄일 수
있다.

## 12-3. 스와이프 페이지 전환

페이지를 넘기는 제스처는 `Pager` 등 목적에 맞는 컴포넌트를 우선
사용한다. 직접 구현한다면 드래그 임계 거리, fling, 경계 페이지, 취소 시
복귀, TalkBack에서 사용할 이전·다음 버튼, RTL 방향을 정한다.

드래그나 스와이프만으로 중요한 기능을 제공하지 않는다. 같은 기능을 버튼,
메뉴, 접근성 custom action 등으로도 실행할 수 있게 한다.

------------------------------------------------------------------------

# 13. 애니메이션 성능과 안정성

## 13-1. 상태를 읽는 단계

Compose는 상태를 읽은 단계부터 다시 실행한다.

  상태 읽기 위치       변경 시 영향
  -------------------- ---------------------------------
  컴포저블 본문        Composition → Layout → Draw
  레이아웃 람다        Layout → Draw
  그리기·레이어 람다   Draw 또는 레이어 속성 갱신 중심

애니메이션 값이 위치나 투명도에만 사용된다면 `Modifier.offset { }`,
`graphicsLayer { }`, `drawBehind { }` 같은 람다 기반 Modifier를
검토한다.

## 13-2. 레이아웃 애니메이션과 레이어 애니메이션

  속성             일반적으로 적합한 방법
  ---------------- ------------------------------------------
  alpha            `graphicsLayer { alpha = ... }`
  회전             `graphicsLayer { rotationZ = ... }`
  scale            `graphicsLayer { scaleX = ... }`
  translation      `graphicsLayer { translationX/Y = ... }`
  실제 배치 위치   `offset { }` 또는 레이아웃 애니메이션
  콘텐츠 크기      `animateContentSize`, `SizeTransform`
  요소 추가·제거   `AnimatedVisibility`

`graphicsLayer`는 시각적 변형에 적합하지만 실제 레이아웃 공간을 바꾸지는
않는다. 화면에서 이동한 것처럼 보여도 주변 형제 요소의 위치는 그대로일
수 있다.

## 13-3. 불필요한 애니메이션 중복

같은 크기나 위치를 여러 계층에서 제어하면 예측하기 어려운 움직임이 생길
수 있다. `animateContentSize`와 `graphicsLayer`를 함께 쓸 수는 있지만
각각 다른 속성을 담당하도록 한다.

## 13-4. 프레임마다 실행되는 계산

-   매 프레임 정렬, 필터링, 복잡한 문자열 가공을 하지 않는다.
-   애니메이션 람다 안에서 큰 객체를 반복 생성하지 않는다.
-   `Path`, `Brush` 등은 `drawWithCache`나 `remember`를 검토한다.
-   큰 Blur, 그림자, 오프스크린 레이어를 여러 개 겹치지 않는다.
-   Lazy 목록의 모든 행에 복잡한 무한 애니메이션을 적용하지 않는다.

## 13-5. Lazy 목록의 아이템 이동

``` kotlin
LazyColumn {
    items(
        items = notes,
        key = { it.id },
    ) { note ->
        NoteRow(
            note = note,
            modifier = Modifier.animateItem(),
        )
    }
}
```

`animateItem()`은 Lazy 레이아웃 항목의 추가, 제거, 이동 애니메이션에
사용한다. 고유한 key가 있어야 항목 정체성을 안정적으로 추적할 수 있다.
모든 데이터 갱신에 적용하지 말고 사용자가 이동을 이해하는 데 도움이 되는
경우에만 쓴다.

## 13-6. 무한 애니메이션

``` kotlin
val infiniteTransition = rememberInfiniteTransition(label = "loading")

val alpha by infiniteTransition.animateFloat(
    initialValue = 0.4f,
    targetValue = 1f,
    animationSpec = infiniteRepeatable(
        animation = tween(700),
        repeatMode = RepeatMode.Reverse,
    ),
    label = "loadingAlpha",
)
```

화면이 보이지 않을 때도 실행되는지, 여러 행에서 동시에 실행되는지
확인한다. 실제 로딩 상태가 끝나면 애니메이션도 종료되어야 한다.

## 13-7. 성능 측정

-   릴리스에 가까운 빌드에서 전환 시나리오를 측정한다.
-   목록 → 상세 → 뒤로 가기 흐름을 반복한다.
-   전환 중 프레임 시간과 긴 프레임을 확인한다.
-   이미지 디코딩, 네트워크 로딩, 레이아웃 재측정이 병목인지 구분한다.
-   단순히 애니메이션 시간을 줄이기 전에 실제 병목을 확인한다.

------------------------------------------------------------------------

# 14. 접근성 및 테스트

## 14-1. 애니메이션이 정보를 독점하지 않게 한다

애니메이션이 없어도 사용자는 현재 상태와 가능한 동작을 이해할 수 있어야
한다.

-   색상이나 움직임만으로 선택 상태를 표시하지 않는다.
-   애니메이션이 끝나야만 버튼이 활성화되는 구조를 피한다.
-   화면 전환 중 TalkBack 포커스가 논리적으로 유지되도록 한다.
-   공유 요소로 연결되지 않은 텍스트와 버튼의 읽기 순서를 확인한다.

## 14-2. 애니메이션 감소 설정 고려

Android의 애니메이션 제거 또는 감소 설정을 고려한다. 모든 애니메이션을
임의로 강제로 실행하지 말고, 필수적인 상태 전달은 즉시 반영되어도 동작이
유지되게 설계한다.

프로젝트의 Compose 및 Android 버전에 맞는 시스템 애니메이션 설정 접근
방식을 확인하고 애니메이션이 꺼진 환경에서도 화면이 정상적으로
표시되는지 테스트한다.

## 14-3. Compose 테스트 clock

``` kotlin
@get:Rule
val composeRule = createComposeRule()

@Test
fun contentBecomesVisible() {
    composeRule.mainClock.autoAdvance = false

    composeRule.setContent {
        var visible by remember { mutableStateOf(false) }

        Column {
            Button(onClick = { visible = true }) {
                Text("열기")
            }

            AnimatedVisibility(visible = visible) {
                Text("상세 내용")
            }
        }
    }

    composeRule.onNodeWithText("열기").performClick()
    composeRule.mainClock.advanceTimeBy(500)

    composeRule
        .onNodeWithText("상세 내용")
        .assertIsDisplayed()
}
```

실제 UI 테스트에서는 애니메이션 중간 프레임에 의존하는 검증을
최소화한다. 목표 상태 도달, 클릭 가능 여부, 콘텐츠 노출 여부 등 사용자
관점의 결과를 중심으로 테스트한다.

## 14-4. 확인할 시나리오

  시나리오                 확인 항목
  ------------------------ ------------------------------------------
  빠른 연속 탭             목표 상태와 콘텐츠가 꼬이지 않는가
  전환 도중 뒤로 가기      back stack과 애니메이션이 정상인가
  화면 회전·창 크기 변경   상태가 유지되고 레이아웃이 깨지지 않는가
  이미지 로딩 지연         공유 요소가 튀거나 깜빡이지 않는가
  데이터 삭제·갱신         공유 key가 사라져도 안전한가
  TalkBack 사용            포커스와 읽기 순서가 자연스러운가
  애니메이션 감소          기능이 애니메이션에 의존하지 않는가
  저사양 기기              프레임 드롭이 심하지 않은가

------------------------------------------------------------------------

# 15. 흔한 실수

## 15-1. 모든 상태 변화에 애니메이션 적용

움직임이 많아지면 핵심 동작이 묻힌다. 사용자의 이해를 돕는 변화에만
적용한다.

## 15-2. 단일 속성에 복잡한 API 사용

alpha 하나를 바꾸기 위해 `AnimatedContent`를 만들 필요는 없다.
`animateFloatAsState`처럼 목적에 맞는 가장 단순한 API를 사용한다.

## 15-3. AnimatedContent 람다에서 외부 targetState 사용

전환 중 이전 콘텐츠와 새 콘텐츠가 구분되지 않을 수 있다. 람다로 전달되는
`targetState`를 사용한다.

## 15-4. AnimatedVisibility를 단순 alpha로 대체

alpha가 0이어도 레이아웃 공간이나 접근성 노드가 남을 수 있다. 콘텐츠
자체를 추가·제거해야 한다면 `AnimatedVisibility`를 사용한다.

## 15-5. animateContentSize와 고정 높이를 함께 사용

고정 높이가 콘텐츠 확장을 막으면 애니메이션이 기대대로 동작하지 않는다.
콘텐츠 기반 크기와 최소 크기를 우선한다.

## 15-6. 같은 속성을 여러 애니메이션에서 제어

애니메이션이 서로 경쟁해 튀거나 예상하지 못한 중간 값이 생긴다. 속성별
책임을 하나로 정한다.

## 15-7. Shared Element key를 index로 지정

목록 정렬과 삽입에서 key가 바뀌어 잘못된 요소가 연결된다. 도메인 ID를
포함한 안정적인 key를 사용한다.

## 15-8. Shared Element 양쪽 key가 다름

요소가 연결되지 않고 일반 화면 전환처럼 보인다. 양쪽 화면에서 같은 key
생성 규칙을 사용한다.

## 15-9. Shared Element scope를 고려하지 않음

공유 요소는 같은 전환 범위 안에서 연결되어야 한다.
`SharedTransitionLayout`과 `AnimatedVisibilityScope`의 범위를 확인한다.

## 15-10. Lazy 목록에서 시작 항목이 사라짐

스크롤이나 데이터 변경으로 원본 요소가 제거될 수 있다. 전환 중 항목
생명주기와 key, 화면 상태를 확인한다.

## 15-11. Navigation 전환을 화면 내부에서 중복 구현

NavHost와 각 화면의 전환이 겹쳐 화면이 두 번 움직인다. 화면 간 이동은
Navigation 계층에서 관리한다.

## 15-12. 뒤로 가기 전환을 forward와 똑같이 처리

사용자가 탐색 방향을 이해하기 어렵다. push와 pop의 방향을 구분한다.

## 15-13. 애니메이션 중 입력을 고려하지 않음

빠른 연속 탭이나 뒤로 가기로 상태가 꼬일 수 있다. 새 목표 상태, 취소,
입력 차단 정책을 정의한다.

## 15-14. 애니메이션 람다에서 비싼 계산 수행

프레임마다 실행될 수 있다. 계산을 사전에 수행하거나 캐시하고 필요한 값만
애니메이션한다.

## 15-15. 모든 행에 무한 애니메이션 적용

스크롤과 렌더링 비용이 증가한다. 실제 활성 상태인 컴포넌트에만
제한적으로 사용한다.

## 15-16. 실제 기기에서 확인하지 않음

에뮬레이터나 프리뷰만으로 전환 품질을 판단하지 않는다. 저사양 기기,
이미지 로딩, TalkBack, 빠른 입력을 포함해 검증한다.

------------------------------------------------------------------------

# 16. 전체 예제 및 체크리스트

## 16-1. 상태 모델

``` kotlin
data class NoteUi(
    val id: String,
    val title: String,
    val preview: String,
    val imageUrl: String,
)
```

화면 이동은 실제 앱에서는 Navigation Compose가 관리한다. 위 모델은
애니메이션 예제의 데이터 구조를 설명하기 위한 간단한 모델이다.

## 16-2. AnimatedContent로 콘텐츠 교체

``` kotlin
@Composable
fun NoteContent(
    selectedNote: NoteUi?,
    onSelect: (String) -> Unit,
    onBack: () -> Unit,
) {
    AnimatedContent(
        targetState = selectedNote,
        transitionSpec = {
            if (targetState != null) {
                fadeIn(tween(220)) + slideInHorizontally { it / 8 } togetherWith
                    fadeOut(tween(160))
            } else {
                fadeIn(tween(220)) + slideInHorizontally { -it / 8 } togetherWith
                    fadeOut(tween(160))
            }
        },
        label = "noteContent",
    ) { note ->
        if (note == null) {
            NoteListContent(onSelect = onSelect)
        } else {
            NoteDetailContent(
                note = note,
                onBack = onBack,
            )
        }
    }
}
```

이 예제는 단일 화면 안에서 콘텐츠를 교체하는 데모다. 실제 앱의 목록과
상세가 Navigation destination이라면 Navigation Compose 전환을 우선
사용한다.

## 16-3. AnimatedVisibility 필터 패널

``` kotlin
@Composable
fun FilterPanel(
    expanded: Boolean,
    onReset: () -> Unit,
) {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .animateContentSize(),
    ) {
        AnimatedVisibility(
            visible = expanded,
            enter = fadeIn(tween(180)) + expandVertically(),
            exit = fadeOut(tween(120)) + shrinkVertically(),
        ) {
            Column(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(16.dp),
            ) {
                Text("필터 설정")
                Button(onClick = onReset) {
                    Text("초기화")
                }
            }
        }
    }
}
```

## 16-4. Shared Element 최소 구조

``` kotlin
@OptIn(ExperimentalSharedTransitionApi::class)
@Composable
fun NoteSharedTransition(
    note: NoteUi,
    showDetail: Boolean,
    onToggle: () -> Unit,
) {
    SharedTransitionLayout {
        AnimatedContent(
            targetState = showDetail,
            label = "noteSharedTransition",
        ) { detail ->
            if (detail) {
                Column {
                    with(this@SharedTransitionLayout) {
                        Image(
                            painter = rememberAsyncImagePainter(note.imageUrl),
                            contentDescription = "${note.title} 이미지",
                            modifier = Modifier
                                .fillMaxWidth()
                                .height(280.dp)
                                .sharedElement(
                                    state = rememberSharedContentState(
                                        key = "note-image-${note.id}",
                                    ),
                                    animatedVisibilityScope = this@AnimatedContent,
                                )
                                .clickable(onClick = onToggle),
                        )
                    }

                    Text(
                        text = note.title,
                        style = MaterialTheme.typography.headlineSmall,
                    )
                    Text(note.preview)
                }
            } else {
                Row(
                    modifier = Modifier
                        .fillMaxWidth()
                        .clickable(onClick = onToggle)
                        .padding(12.dp),
                    verticalAlignment = Alignment.CenterVertically,
                ) {
                    with(this@SharedTransitionLayout) {
                        Image(
                            painter = rememberAsyncImagePainter(note.imageUrl),
                            contentDescription = "${note.title} 이미지",
                            modifier = Modifier
                                .size(88.dp)
                                .sharedElement(
                                    state = rememberSharedContentState(
                                        key = "note-image-${note.id}",
                                    ),
                                    animatedVisibilityScope = this@AnimatedContent,
                                ),
                        )
                    }

                    Text(
                        text = note.title,
                        modifier = Modifier.padding(start = 12.dp),
                    )
                }
            }
        }
    }
}
```

이 예제는 같은 `SharedTransitionLayout` 안에서 두 상태를 전환하는 최소
구조다. 실제 목록·상세 Navigation에서는 scope를 destination 간에
공유하는 버전별 통합 패턴을 적용한다. 이미지 로딩 라이브러리와 오류
처리도 서비스 코드에 맞게 추가한다.

## 16-5. 애니메이션 테스트

``` kotlin
@get:Rule
val composeRule = createComposeRule()

@Test
fun expandedContentIsDisplayed() {
    composeRule.mainClock.autoAdvance = false

    composeRule.setContent {
        var expanded by remember { mutableStateOf(false) }

        Column {
            Button(onClick = { expanded = true }) {
                Text("펼치기")
            }

            AnimatedVisibility(visible = expanded) {
                Text("상세 내용")
            }
        }
    }

    composeRule.onNodeWithText("펼치기").performClick()
    composeRule.mainClock.advanceTimeBy(400)

    composeRule
        .onNodeWithText("상세 내용")
        .assertIsDisplayed()
}
```

## 16-6. 의존성 설정

``` kotlin
// app/build.gradle.kts
dependencies {
    implementation(platform("androidx.compose:compose-bom:<사용 버전>"))

    implementation("androidx.compose.animation:animation")
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")

    implementation("androidx.navigation:navigation-compose:<사용 버전>")

    androidTestImplementation(platform("androidx.compose:compose-bom:<사용 버전>"))
    androidTestImplementation("androidx.compose.ui:ui-test-junit4")
    debugImplementation("androidx.compose.ui:ui-test-manifest")
}
```

Shared Element API가 사용하는 Compose Animation 버전에 포함되어 있는지
확인한다. Navigation 통합 방식은 현재 프로젝트의 버전 카탈로그와 공식
문서를 기준으로 맞춘다.

## 16-7. 전환 설계 체크리스트

  -----------------------------------------------------------------------
  요구                    확인                    대응
  ----------------------- ----------------------- -----------------------
  버튼 상태 변화가        단일 속성 변화인가      `animate*AsState`
  딱딱하다                                        

  콘텐츠가 갑자기         표시·숨김인가           `AnimatedVisibility`
  나타난다                                        

  화면 내부 콘텐츠를      상태에 따라 콘텐츠가    `AnimatedContent`
  교체한다                달라지는가              

  여러 속성 타이밍이      하나의 상태에           `updateTransition`
  다르다                  종속되는가              

  목록과 상세 요소를      동일한 요소인가         Shared Element
  연결한다                                        

  카드와 상세 영역이      경계 연속성이 필요한가  `sharedBounds`
  연결되어야 한다                                 

  화면 이동 방향이        push/pop 구분이 있는가  Navigation 전환 설계
  부자연스럽다                                    

  크기 변화가 튄다        실제 레이아웃 크기      `animateContentSize`,
                          변화인가                `SizeTransform`

  전환 중 프레임이        비싼                    트레이스와 프레임 측정
  떨어진다                계산·레이아웃·이미지    
                          로딩인가                

  뒤로 가기에서 상태가    back stack과 전환       Navigation 및 공유 요소
  꼬인다                  scope가 맞는가          생명주기 검토
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 정리

1.  Compose 애니메이션은 **상태 변화의 시각적 표현**이다. 먼저 상태와
    전환의 의미를 설계하고 애니메이션은 그 상태를 따라가게 한다.
2.  단일 속성 변화는 `animate*AsState`, 표시·숨김은
    `AnimatedVisibility`, 콘텐츠 교체는 `AnimatedContent`, 여러 속성의
    동기화는 `updateTransition`을 우선 검토한다.
3.  `tween`, `spring`, `keyframes`, `snap`은 움직임의 성격에 맞게
    선택한다. 모든 애니메이션에 같은 시간과 easing을 적용하지 않는다.
4.  `AnimatedContent` 람다에서는 전달받은 `targetState`를 사용한다.
    `transitionSpec`의 `initialState`, `targetState`, `togetherWith`,
    `using`으로 전환을 설계한다.
5.  `Animatable`은 드래그, 순차 실행, 취소와 직접 제어가 필요할 때
    사용한다. 단순한 상태 기반 애니메이션을 명령형 코드로 복잡하게
    만들지 않는다.
6.  Shared Element는 목록과 상세 화면에서 **같은 요소의 정체성을
    안정적인 key로 연결**한다. `sharedElement`는 동일 요소의 연속성,
    `sharedBounds`는 서로 다른 콘텐츠 영역의 경계 연속성에 적합하다.
7.  화면 간 이동은 Navigation Compose 계층에서 관리하고 push와 pop의
    방향을 구분한다. Shared Element와 Navigation을 연결할 때는 공통
    scope, key, destination 생명주기, 뒤로 가기를 함께 검증한다.
8.  시각적 변형은 `graphicsLayer`, 실제 레이아웃 변화는
    `animateContentSize`나 레이아웃 애니메이션으로 처리한다. 같은 속성을
    여러 계층에서 동시에 제어하지 않는다.
9.  애니메이션 중 빠른 연속 입력, 뒤로 가기, 이미지 로딩, Lazy 목록
    재사용을 고려한다. 무한 애니메이션과 비싼 계산은 필요한 범위로
    제한한다.
10. 접근성과 성능을 함께 검증한다. 애니메이션이 없어도 기능을 이해하고
    사용할 수 있어야 하며, 실제 기기에서 전환 프레임과 TalkBack 포커스를
    확인한다.
