# Jetpack Compose 접근성: TalkBack, 폰트 스케일, 터치 영역, 시맨틱스

## 목차

1.  개요: 접근성은 별도 기능이 아니라 UI 품질이다
2.  전체 구조와 구성 요소
3.  가장 기본적인 구현
4.  Semantics: Compose가 UI를 설명하는 방식
5.  TalkBack 탐색과 읽기 순서
6.  텍스트, 콘텐츠 설명, 역할
7.  상태와 동작을 전달하는 시맨틱스
8.  터치 영역과 포인터 입력
9.  폰트 스케일과 반응형 레이아웃
10. 색상, 아이콘, 시각적 정보
11. 입력 폼과 오류 메시지
12. 동적 콘텐츠, 알림, 애니메이션
13. 커스텀 컴포넌트와 Canvas 접근성
14. 접근성 테스트와 진단
15. 흔한 실수
16. 전체 예제 (복붙용)

------------------------------------------------------------------------

# 1. 개요: 접근성은 별도 기능이 아니라 UI 품질이다

접근성은 장애가 있는 사용자만을 위한 보조 기능이 아니다. 작은 화면, 큰
글자, 한 손 조작, 화면을 보지 못하는 상황, 일시적인 부상처럼 다양한 사용
환경에서 앱을 안정적으로 사용할 수 있게 만드는 기본 품질이다.

Compose에서는 화면을 그리는 코드와 별개로 **사용자에게 UI의 의미와
동작을 전달하는 Semantics 트리**를 구성한다. TalkBack 같은 보조 기술은
픽셀을 해석하는 대신 이 정보를 사용한다.

접근성 문제는 보통 다음과 같은 형태로 나타난다.

1.  **의미가 전달되지 않는다.** 아이콘 버튼을 읽을 때 "버튼"만 들리고
    어떤 동작인지 알 수 없다.
2.  **탐색 단위가 잘못된다.** 하나의 카드 안에 제목, 설명, 버튼이 따로
    읽히거나, 반대로 필요한 버튼이 카드와 합쳐져 선택할 수 없다.
3.  **상태가 전달되지 않는다.** 체크박스가 선택되었는지, 탭이
    선택되었는지, 펼침 영역이 열렸는지 알 수 없다.
4.  **터치하기 어렵다.** 시각적으로는 아이콘이 보여도 실제 터치 영역이
    너무 작거나 주변 버튼과 붙어 있다.
5.  **큰 글자에서 레이아웃이 깨진다.** 텍스트가 잘리거나 버튼 밖으로
    넘치고, 고정 높이 때문에 내용이 보이지 않는다.
6.  **색과 모양에만 의미를 맡긴다.** 오류나 선택 상태가 색상으로만
    표현되어 구분하기 어렵다.

해결 원칙은 여섯 가지다.

-   **의미를 제공한다.** 모든 조작 요소에 목적, 역할, 상태가 전달되어야
    한다.
-   **중복 설명을 줄인다.** 시각적으로 하나의 동작인 요소는
    TalkBack에서도 자연스러운 하나의 단위로 탐색되게 한다.
-   **기본 컴포넌트를 우선한다.** `Button`, `Checkbox`, `Switch`, `Tab`
    등은 기본 시맨틱스를 제공한다.
-   **터치 영역을 충분히 확보한다.** 일반적인 터치 대상은 최소 48dp ×
    48dp를 목표로 한다.
-   **글자 크기를 제한하지 않는다.** 시스템 폰트 스케일을 존중하고
    다양한 크기에서 레이아웃을 검증한다.
-   **실제 보조 기술로 확인한다.** Semantics 코드만 보고 완료했다고
    판단하지 않고 TalkBack과 접근성 검사 도구로 테스트한다.

이 문서는 Jetpack Compose의 일반적인 Material 3 기반 화면을 기준으로
한다. API와 동작은 사용 중인 Compose UI 및 Material 3 버전에서 확인한다.

  -----------------------------------------------------------------------
  항목                                기준
  ----------------------------------- -----------------------------------
  접근성 트리                         Compose Semantics

  스크린 리더                         Android TalkBack

  터치 대상                           최소 48dp × 48dp 권장

  글자 크기                           시스템 `fontScale` 존중, 최대
                                      배율을 임의로 제한하지 않음

  테스트                              TalkBack, Accessibility Scanner,
                                      Compose UI Test

  주요 대상                           Android 휴대폰과 태블릿
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 2. 전체 구조와 구성 요소

## 2-1. 접근성 정보가 전달되는 구조

``` text
시각 UI (Composable)
       |
       v
Semantics Modifier / Material 컴포넌트의 기본 Semantics
       |
       v
Semantics Tree
       |
       +----> TalkBack: 읽기, 포커스, 탐색
       |
       +----> Switch Access / Voice Access 등 보조 기술
       |
       +----> Compose UI Test: 의미와 상태 검증
```

Compose의 Semantics는 화면에 그려진 UI를 보조 기술이 이해할 수 있도록
설명한다.

  정보                예시
  ------------------- -----------------------------------------
  의미(Description)   "검색", "프로필 사진", "첨부 파일 삭제"
  역할(Role)          버튼, 체크박스, 스위치, 탭
  상태(State)         선택됨, 체크됨, 펼쳐짐, 비활성화
  동작(Action)        클릭, 스크롤, 펼치기, 사용자 정의 동작
  구조(Structure)     제목, 목록, 그룹, 탐색 순서

## 2-2. 주요 API

  --------------------------------------------------------------------------
  API                                    역할
  -------------------------------------- -----------------------------------
  `Modifier.semantics { }`               시맨틱스 속성을 추가하거나 수정

  `contentDescription`                   이미지나 아이콘의 의미를 설명

  `role`                                 요소의 역할을 전달

  `stateDescription`                     상태를 사람이 이해할 수 있는
                                         문장으로 설명

  `selected`, `toggleableState`          선택 및 토글 상태 전달

  `clickable`, `toggleable`,             동작과 관련 시맨틱스 제공
  `selectable`                           

  `semantics(mergeDescendants = true)`   자식의 의미를 하나로 병합

  `clearAndSetSemantics { }`             기존 자식 시맨틱스를 제거하고 새
                                         의미로 대체

  `customActions`                        스와이프 등 사용자 정의 동작을
                                         대체할 접근성 액션 제공

  `liveRegion`                           동적으로 바뀐 내용을 보조 기술에
                                         알림

  `traversalIndex`                       같은 영역 내 탐색 순서 조정

  `heading()`                            제목임을 표시
  --------------------------------------------------------------------------

## 2-3. 접근성 문제의 네 가지 원인

  -----------------------------------------------------------------------------
  원인              증상              확인 방법         대응
  ----------------- ----------------- ----------------- -----------------------
  의미 누락         아이콘 버튼의     TalkBack으로      `contentDescription`,
                    목적을 알 수 없음 포커스            텍스트 라벨

  구조 오류         읽기 순서가       Semantics Tree,   merge, clear, traversal
                    부자연스럽거나    TalkBack          
                    요소가 중복됨                       

  조작 어려움       작은 버튼, 촘촘한 Accessibility     48dp 영역, 간격 확보
                    컨트롤            Scanner, 직접     
                                      터치              

  표시 문제         큰 글자에서       글꼴 크기 200% 등 유연한 크기, 스크롤,
                    잘림·겹침                           재배치
  -----------------------------------------------------------------------------

------------------------------------------------------------------------

# 3. 가장 기본적인 구현

다음 코드는 화면에는 문제가 없어 보이지만 접근성 관점에서는 부족하다.

``` kotlin
@Composable
fun BasicToolbar(
    onSearch: () -> Unit,
    onMore: () -> Unit,
) {
    Row {
        Icon(
            imageVector = Icons.Default.Search,
            contentDescription = null,
            modifier = Modifier.clickable { onSearch() },
        )

        Icon(
            imageVector = Icons.Default.MoreVert,
            contentDescription = null,
            modifier = Modifier.clickable { onMore() },
        )
    }
}
```

문제는 다음과 같다.

-   두 아이콘의 `contentDescription`이 `null`이라 TalkBack에서 목적을 알
    수 없다.
-   아이콘 자체에만 클릭 영역이 적용되어 터치 대상이 작을 수 있다.
-   `Icon`을 클릭 가능하게 만들었지만 버튼 역할과 일반적인 버튼
    상호작용이 명확하지 않다.
-   시각적 크기와 실제 터치 영역을 따로 설계하지 않았다.

기본 컴포넌트로 바꾸는 편이 좋다.

``` kotlin
@Composable
fun AccessibleToolbar(
    onSearch: () -> Unit,
    onMore: () -> Unit,
) {
    Row {
        IconButton(onClick = onSearch) {
            Icon(
                imageVector = Icons.Default.Search,
                contentDescription = "검색",
            )
        }

        IconButton(onClick = onMore) {
            Icon(
                imageVector = Icons.Default.MoreVert,
                contentDescription = "더보기",
            )
        }
    }
}
```

`IconButton`은 버튼 역할과 기본 상호작용 시맨틱스를 제공한다. 아이콘의
`contentDescription`은 버튼의 목적을 설명한다.

------------------------------------------------------------------------

# 4. Semantics: Compose가 UI를 설명하는 방식

## 4-1. Semantics는 픽셀이 아니라 의미를 전달한다

TalkBack은 색상, 모양, 위치만으로 버튼의 기능을 추측하지 않는다. UI에
연결된 시맨틱스 정보를 읽는다.

``` kotlin
Box(
    modifier = Modifier.semantics {
        contentDescription = "동기화 상태"
        stateDescription = "동기화 완료"
    }
)
```

직접 `semantics`를 붙일 때는 사용자에게 실제로 필요한 정보만 제공한다.
시각적으로 이미 표시된 텍스트를 무조건 반복하거나, 구현 세부 정보를
그대로 읽게 만들지 않는다.

## 4-2. mergeDescendants

카드처럼 여러 자식이 하나의 동작 단위인 경우 자식의 의미를 합칠 수 있다.

``` kotlin
Row(
    modifier = Modifier
        .fillMaxWidth()
        .clickable { onOpen() }
        .semantics(mergeDescendants = true) {},
) {
    Icon(
        imageVector = Icons.Default.Description,
        contentDescription = null,
    )
    Column {
        Text("회의록")
        Text("2026.12.22 수정")
    }
}
```

-   카드 전체가 하나의 동작이라면 하나의 접근성 포커스로 읽히는 것이
    자연스럽다.
-   장식 아이콘은 `contentDescription = null`로 중복 낭독을 막는다.
-   자식 안에 별도의 버튼이 있다면 무조건 병합하지 않는다. 카드 열기와
    메뉴 버튼은 별개의 동작이므로 각각 접근 가능해야 한다.

## 4-3. clearAndSetSemantics

기존 자식 시맨틱스를 제거하고 하나의 의미로 다시 정의할 때 사용한다.

``` kotlin
Row(
    modifier = Modifier
        .clickable { onOpen() }
        .clearAndSetSemantics {
            contentDescription = "회의록, 12월 22일 수정"
            role = Role.Button
        },
) {
    Icon(Icons.Default.Description, contentDescription = null)
    Text("회의록")
    Text("2026.12.22 수정")
}
```

`clearAndSetSemantics`는 자식의 접근성 정보를 제거한다. 내부에 별도 조작
요소가 있으면 그 요소까지 숨겨질 수 있으므로 신중하게 사용한다. 단순히
읽기 문장을 바꾸려는 목적이라면 먼저 `semantics`와 병합을 검토한다.

## 4-4. semantics 속성 추가와 덮어쓰기

``` kotlin
Modifier.semantics {
    contentDescription = "프로필"
}
```

기존 시맨틱스에 정보를 추가할지, 자식 정보를 병합할지, 기존 정보를
지울지에 따라 결과가 달라진다. Modifier 순서와 상위·하위 노드 관계가
중요하므로 TalkBack에서 최종 결과를 확인한다.

------------------------------------------------------------------------

# 5. TalkBack 탐색과 읽기 순서

## 5-1. 기본 탐색 순서를 먼저 자연스럽게 만든다

TalkBack은 접근성 트리의 구조와 레이아웃을 바탕으로 요소를 탐색한다.
일반적인 화면에서는 시각적 배치와 읽기 순서가 일치하도록 구성한다.

-   위에서 아래, 왼쪽에서 오른쪽 순서가 자연스럽게 되도록 배치한다.
-   의미 없는 장식 요소는 접근성 트리에서 제외한다.
-   제목, 설명, 버튼이 한 카드에 있을 때 사용자가 수행할 동작에 맞춰
    탐색 단위를 결정한다.
-   포커스가 화면 밖의 요소나 숨겨진 요소로 이동하지 않게 한다.

## 5-2. 제목은 heading으로 표시한다

``` kotlin
Text(
    text = "최근 문서",
    style = MaterialTheme.typography.titleLarge,
    modifier = Modifier.semantics { heading() },
)
```

제목을 `heading()`으로 표시하면 TalkBack 사용자가 제목 단위로 이동하고
화면 구조를 파악하기 쉽다. 글자 크기나 굵기만으로 제목임을 표현하지
않는다.

## 5-3. 탐색 순서가 꼭 필요한 경우

``` kotlin
Row {
    Text(
        "첫 번째",
        modifier = Modifier.semantics { traversalIndex = 0f },
    )
    Text(
        "두 번째",
        modifier = Modifier.semantics { traversalIndex = 1f },
    )
}
```

`traversalIndex`는 기본 탐색 순서가 실제 의미와 다를 때만 사용한다. 화면
전체의 모든 요소에 번호를 지정하면 유지보수가 어려워진다. 먼저
레이아웃과 시맨틱스 구조를 올바르게 만드는 것이 우선이다.

## 5-4. 시각적으로 숨긴 요소와 접근성 포커스

`alpha(0f)`나 화면 밖 배치만으로 요소가 접근성 트리에서 자동으로
제외된다고 가정하지 않는다. 표시 여부에 따라 실제 UI와 시맨틱스 노출을
함께 관리한다.

``` kotlin
if (expanded) {
    Column {
        Text("추가 정보")
        Button(onClick = onAction) { Text("실행") }
    }
}
```

조건부로 구성 요소를 제거하는 방식은 보이지 않는 콘텐츠가 포커스되는
문제를 줄이는 데 도움이 된다. 애니메이션으로 숨기는 경우에는 종료 시점의
접근성 노출도 확인한다.

------------------------------------------------------------------------

# 6. 텍스트, 콘텐츠 설명, 역할

## 6-1. contentDescription 작성 규칙

좋은 설명은 짧고 동작이나 목적을 분명하게 전달한다.

  -----------------------------------------------------------------------
  상황                                권장
  ----------------------------------- -----------------------------------
  검색 아이콘 버튼                    `"검색"`

  닫기 아이콘 버튼                    `"닫기"`

  첨부 파일 삭제 버튼                 `"첨부 파일 삭제"`

  프로필 이미지가 사용자 식별에 중요  `"홍길동 프로필 사진"`

  단순 장식 이미지                    `contentDescription = null`

  바로 옆에 같은 내용을 표시하는 장식 `contentDescription = null`
  아이콘                              
  -----------------------------------------------------------------------

`contentDescription`에 `"이미지"`, `"아이콘 버튼"`처럼 역할을 중복해서
넣지 않는다. 역할은 `IconButton` 등 컴포넌트가 전달하고 설명은 목적을
전달하면 된다.

## 6-2. 이미지가 정보를 전달하는가?

``` kotlin
Image(
    painter = painterResource(R.drawable.company_logo),
    contentDescription = "회사 로고",
)
```

이미지가 주변 텍스트와 완전히 같은 정보를 반복한다면 장식 이미지로
처리할 수 있다.

``` kotlin
Image(
    painter = painterResource(R.drawable.decorative_pattern),
    contentDescription = null,
)
```

이미지 안에 텍스트가 포함되어 있고 그 텍스트가 UI에서 중요하다면 별도의
실제 텍스트를 제공하는 편이 좋다. 이미지 설명만으로 긴 문장을 전달하지
않는다.

## 6-3. 역할을 직접 지정해야 하는 경우

``` kotlin
Box(
    modifier = Modifier
        .clickable { onSelect() }
        .semantics {
            role = Role.Button
        },
)
```

가능하면 `Button`, `IconButton`, `RadioButton`, `Checkbox`, `Switch`,
`Tab` 같은 의미가 있는 컴포넌트를 사용한다. `clickable`과
`semantics { role = ... }`를 직접 조합하는 것은 커스텀 UI가 필요한
경우에 한정한다.

## 6-4. 텍스트를 읽기 좋게 구성한다

-   문장 중간에 불필요한 줄바꿈이나 기호를 넣지 않는다.
-   날짜와 숫자는 사용자가 이해할 수 있는 표현으로 제공한다.
-   버튼 라벨은 동작을 나타내는 동사 중심으로 작성한다.
-   같은 정보가 제목과 콘텐츠 설명에서 중복 낭독되지 않게 한다.
-   시각적 줄임표(`…`)로 잘린 텍스트의 전체 내용을 접근성 설명에 제공할
    필요가 있는지 검토한다.

------------------------------------------------------------------------

# 7. 상태와 동작을 전달하는 시맨틱스

## 7-1. 선택 상태

``` kotlin
@Composable
fun CategoryItem(
    title: String,
    selected: Boolean,
    onClick: () -> Unit,
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .selectable(
                selected = selected,
                role = Role.RadioButton,
                onClick = onClick,
            )
            .padding(16.dp),
    ) {
        Text(title)
    }
}
```

`selectable`은 선택 상태와 역할을 함께 전달한다. 선택 가능한 항목을 직접
`clickable`로만 만들면 TalkBack에서 선택 상태가 전달되지 않을 수 있다.

## 7-2. 체크박스와 스위치

``` kotlin
@Composable
fun NotificationSetting(
    enabled: Boolean,
    onEnabledChange: (Boolean) -> Unit,
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .toggleable(
                value = enabled,
                role = Role.Switch,
                onValueChange = onEnabledChange,
            )
            .padding(16.dp),
    ) {
        Text("푸시 알림")
        Spacer(Modifier.weight(1f))
        Switch(
            checked = enabled,
            onCheckedChange = null,
        )
    }
}
```

행 전체가 하나의 조작 대상이면 행에 `toggleable`을 주고 내부 `Switch`는
`onCheckedChange = null`로 중복 동작을 방지할 수 있다. 이 패턴을 쓸 때는
TalkBack에서 행이 스위치 역할과 상태로 한 번만 노출되는지 확인한다.

## 7-3. 펼침 상태

``` kotlin
@Composable
fun ExpandableSection(
    expanded: Boolean,
    onToggle: () -> Unit,
) {
    Column {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .clickable(onClick = onToggle)
                .semantics {
                    stateDescription = if (expanded) "펼쳐짐" else "접힘"
                }
                .padding(16.dp),
        ) {
            Text("상세 정보")
            Spacer(Modifier.weight(1f))
            Icon(
                imageVector = if (expanded) Icons.Default.ExpandLess else Icons.Default.ExpandMore,
                contentDescription = null,
            )
        }

        if (expanded) {
            Text("상세 내용")
        }
    }
}
```

`stateDescription`은 기본 상태 표현만으로 사용자가 이해하기 어려울 때
보완한다. 기본 컴포넌트가 이미 적절한 상태를 제공한다면 같은 내용을
중복해서 추가하지 않는다.

## 7-4. 비활성 상태

기본 Material 컴포넌트의 `enabled = false`를 우선 사용한다. 직접 만든
UI는 `disabled()` 시맨틱스를 고려하되, 실제 클릭 콜백도 실행되지 않도록
함께 제어한다.

``` kotlin
Box(
    modifier = Modifier
        .semantics {
            disabled()
        }
)
```

시맨틱스에 비활성이라고 표시하면서 실제로 클릭이 되는 불일치가 생기지
않게 한다.

------------------------------------------------------------------------

# 8. 터치 영역과 포인터 입력

## 8-1. 최소 터치 영역

Android 접근성 가이드라인에서는 터치 대상의 크기를 일반적으로 최소 48dp
× 48dp로 권장한다.

``` kotlin
IconButton(
    onClick = onClose,
    modifier = Modifier.size(48.dp),
) {
    Icon(
        imageVector = Icons.Default.Close,
        contentDescription = "닫기",
    )
}
```

아이콘 그래픽은 24dp여도 실제 버튼 영역은 48dp가 되도록 한다. 버튼끼리
너무 가까우면 오터치가 발생하므로 적절한 간격도 확보한다.

## 8-2. 시각적 크기와 터치 영역 분리

``` kotlin
Box(
    modifier = Modifier
        .sizeIn(minWidth = 48.dp, minHeight = 48.dp)
        .clickable(onClick = onClick),
    contentAlignment = Alignment.Center,
) {
    Icon(
        imageVector = Icons.Default.MoreVert,
        contentDescription = null,
        modifier = Modifier.size(24.dp),
    )
}
```

`sizeIn`으로 최소 크기를 확보하고 내부 아이콘은 별도 크기로 표시한다.

Compose Material의 일부 컴포넌트는 최소 터치 타깃을 위해 시각적 bounds
밖으로 터치 영역을 확장할 수 있다. 따라서 화면에 보이는 크기만으로
판단하지 말고 실제 기기에서 인접 컨트롤과 충돌하는지 확인한다.

## 8-3. 클릭 영역은 아이콘보다 바깥에 둔다

``` kotlin
// 권장: 충분한 영역을 가진 부모가 클릭을 처리
Box(
    modifier = Modifier
        .size(48.dp)
        .clickable(onClick = onClick),
    contentAlignment = Alignment.Center,
) {
    Icon(Icons.Default.Delete, contentDescription = null)
}
```

아이콘 자체에만 `clickable`을 주는 것보다 부모 컨테이너가 충분한 크기를
갖고 동작을 처리하는 편이 명확하다.

## 8-4. 스와이프 동작에는 대체 수단을 제공한다

스와이프만으로 삭제하거나 이동할 수 있게 만들면 TalkBack 사용자가 해당
동작을 발견하지 못할 수 있다. 같은 기능을 메뉴나 버튼으로도 제공한다.

``` kotlin
Row(
    modifier = Modifier.semantics {
        customActions = listOf(
            CustomAccessibilityAction("삭제") {
                onDelete()
                true
            },
        )
    },
) {
    Text("첨부 파일")
}
```

사용자 정의 접근성 액션은 스와이프 같은 제스처를 대체하는 수단이다.
화면에 별도 삭제 버튼을 제공할 수 있다면 그 방식이 더 발견하기 쉬울 수
있다.

------------------------------------------------------------------------

# 9. 폰트 스케일과 반응형 레이아웃

## 9-1. 시스템 글자 크기를 존중한다

사용자는 시스템 설정에서 글자 크기를 크게 설정할 수 있다. 앱에서
`fontScale`을 임의로 고정하거나 `sp` 대신 `dp`로 텍스트 크기를 지정하면
사용자의 설정을 무시하게 된다.

``` kotlin
Text(
    text = "문서 제목",
    fontSize = 16.sp,
)
```

-   텍스트 크기는 `sp`를 사용한다.
-   컨테이너와 간격은 일반적으로 `dp`를 사용한다.
-   `fontScale`을 1f로 강제하지 않는다.
-   `maxLines = 1`과 `TextOverflow.Ellipsis`를 모든 텍스트에 습관적으로
    적용하지 않는다.

## 9-2. 고정 높이를 피한다

``` kotlin
// 피하기: 글자가 커지면 텍스트가 잘릴 수 있다
Column(
    modifier = Modifier.height(56.dp),
) {
    Text("설정 설명이 길어질 수 있습니다.")
}

// 권장: 필요한 만큼 높이가 늘어난다
Column(
    modifier = Modifier
        .fillMaxWidth()
        .defaultMinSize(minHeight = 56.dp)
        .padding(vertical = 12.dp),
) {
    Text("설정 설명이 길어질 수 있습니다.")
}
```

고정 높이보다 `defaultMinSize`, `wrapContentHeight`, 콘텐츠 기반
레이아웃을 우선한다. 디자인상 높이가 정해진 컴포넌트도 큰 글자에서
내용이 잘리지 않는지 확인한다.

## 9-3. 가로 배치를 세로 배치로 전환한다

``` kotlin
@Composable
fun ResponsiveActionRow(
    title: String,
    onConfirm: () -> Unit,
) {
    BoxWithConstraints(Modifier.fillMaxWidth()) {
        val compact = maxWidth < 360.dp

        if (compact) {
            Column(
                modifier = Modifier.fillMaxWidth(),
                verticalArrangement = Arrangement.spacedBy(8.dp),
            ) {
                Text(title)
                Button(
                    onClick = onConfirm,
                    modifier = Modifier.fillMaxWidth(),
                ) {
                    Text("확인")
                }
            }
        } else {
            Row(
                modifier = Modifier.fillMaxWidth(),
                verticalAlignment = Alignment.CenterVertically,
            ) {
                Text(title, modifier = Modifier.weight(1f))
                Button(onClick = onConfirm) {
                    Text("확인")
                }
            }
        }
    }
}
```

위 코드는 간단한 예시다. 실제 화면에서는 화면 폭뿐 아니라 텍스트 크기,
콘텐츠 길이, 창 크기와 폴더블 상태를 함께 고려한다. 가능하면
`BoxWithConstraints`를 항목마다 반복하지 않고 화면 단위에서 반응형
구조를 결정한다.

## 9-4. 큰 글자에서 확인할 항목

  항목           확인
  -------------- -----------------------------------------
  제목과 본문    잘림, 겹침, 지나친 줄 수 제한이 없는가
  버튼           라벨이 버튼 밖으로 넘치지 않는가
  입력창         입력 내용과 오류 메시지가 모두 보이는가
  상단·하단 바   큰 글자에서도 주요 동작에 접근 가능한가
  다이얼로그     버튼이 화면 밖으로 밀리지 않는가
  목록 행        높이가 콘텐츠에 맞게 늘어나는가
  가로 스크롤    중요한 정보나 버튼이 숨겨지지 않는가

## 9-5. 폰트 패딩과 줄 간격

`includeFontPadding`을 변경하거나 `lineHeight`를 지정할 때는 글리프가
잘리지 않는지 확인한다. 글꼴과 언어에 따라 위아래 여백이 달라질 수
있으므로 한글, 영문, 숫자, 기호가 섞인 텍스트로 테스트한다.

------------------------------------------------------------------------

# 10. 색상, 아이콘, 시각적 정보

## 10-1. 색상만으로 상태를 표현하지 않는다

``` kotlin
// 부족: 빨간색만으로 오류를 표현
Text(
    text = "이메일",
    color = Color.Red,
)

// 권장: 색상 + 텍스트 + 필요하면 아이콘
Row(verticalAlignment = Alignment.CenterVertically) {
    Icon(
        imageVector = Icons.Default.Error,
        contentDescription = null,
        tint = MaterialTheme.colorScheme.error,
    )
    Text(
        text = "이메일 형식을 확인해 주세요.",
        color = MaterialTheme.colorScheme.error,
    )
}
```

선택, 오류, 성공, 필수 입력 여부를 색상만으로 구분하지 않는다. 텍스트,
아이콘, 테두리, 모양 등 다른 단서를 함께 제공한다.

## 10-2. 명도 대비

일반 텍스트는 배경과 충분한 명도 대비를 확보한다. WCAG 기준을 참고하면
일반 텍스트는 4.5:1, 큰 텍스트는 3:1을 최소 기준으로 삼는다. 아이콘과
컨트롤 경계 등 의미 있는 비텍스트 요소도 충분한 대비가 필요하다.

브랜드 색상이나 비활성 색상이라고 해서 대비 검토를 생략하지 않는다. 실제
테마의 배경, 다크 모드, 상태별 색 조합을 함께 확인한다.

## 10-3. 아이콘 버튼은 목적을 말한다

``` kotlin
IconButton(onClick = onBookmark) {
    Icon(
        imageVector = if (bookmarked) Icons.Default.Bookmark else Icons.Default.BookmarkBorder,
        contentDescription = if (bookmarked) "북마크 해제" else "북마크 추가",
    )
}
```

현재 상태만 읽는 것보다 사용자가 실행할 동작을 라벨로 제공하는 편이
명확한 경우가 많다. 다만 기본 컴포넌트가 이미 상태를 전달한다면 중복
문구가 발생하지 않는지 확인한다.

------------------------------------------------------------------------

# 11. 입력 폼과 오류 메시지

## 11-1. 입력 필드에 명확한 라벨을 제공한다

``` kotlin
@Composable
fun EmailField(
    value: String,
    onValueChange: (String) -> Unit,
    error: String?,
) {
    OutlinedTextField(
        value = value,
        onValueChange = onValueChange,
        label = { Text("이메일") },
        isError = error != null,
        supportingText = {
            if (error != null) {
                Text(error)
            } else {
                Text("로그인에 사용할 이메일을 입력하세요.")
            }
        },
        modifier = Modifier.fillMaxWidth(),
        singleLine = true,
    )
}
```

`placeholder`만 라벨로 사용하지 않는다. 입력을 시작하면 placeholder가
사라질 수 있으므로 `label`을 제공한다. 오류는 색상뿐 아니라 텍스트로도
설명한다.

## 11-2. 필수 입력과 형식 안내

-   필수 입력 여부를 시각적으로만 별표로 표시하지 말고 텍스트나 시맨틱스
    설명으로 전달한다.
-   입력 가능한 형식과 제한을 입력 전에 알린다.
-   오류 문구는 무엇이 잘못되었고 어떻게 고칠 수 있는지 설명한다.
-   오류가 발생했을 때 입력값을 무조건 지우지 않는다.

## 11-3. 오류 상태를 전달한다

Material TextField는 기본 시맨틱스를 제공한다. 커스텀 입력 컴포넌트라면
오류 상태와 설명이 TalkBack에서 전달되는지 확인한다.

``` kotlin
Modifier.semantics {
    error("이메일 형식이 올바르지 않습니다.")
}
```

오류 메시지를 `supportingText`로 보여주는 것만으로 충분한지 TalkBack에서
테스트한다. 같은 오류를 여러 번 반복해서 읽게 만들지 않는다.

## 11-4. 키보드와 포커스

-   `KeyboardOptions`로 이메일, 숫자, 비밀번호 등 적절한 키보드를
    제공한다.
-   포커스 이동 순서는 입력 흐름과 일치시킨다.
-   제출 실패 시 오류가 있는 첫 필드로 포커스를 이동할지 검토한다.
-   키보드가 열린 상태에서도 주요 버튼을 사용할 수 있는지 확인한다.

------------------------------------------------------------------------

# 12. 동적 콘텐츠, 알림, 애니메이션

## 12-1. 동적으로 바뀌는 메시지

``` kotlin
Text(
    text = "저장되었습니다.",
    modifier = Modifier.semantics {
        liveRegion = LiveRegionMode.Polite
    },
)
```

`liveRegion`은 동적으로 바뀐 콘텐츠를 보조 기술에 알릴 때 사용한다.

-   `Polite`: 현재 읽기 흐름을 방해하지 않고 알린다.
-   `Assertive`: 긴급한 변경을 즉시 알릴 수 있지만 현재 낭독을 중단할 수
    있으므로 제한적으로 사용한다.

모든 텍스트에 live region을 적용하면 TalkBack이 지나치게 많은 정보를
읽는다. 사용자가 알아야 할 중요한 상태 변경에만 사용한다.

## 12-2. 로딩 상태

``` kotlin
@Composable
fun LoadingContent(isLoading: Boolean) {
    if (isLoading) {
        CircularProgressIndicator(
            modifier = Modifier.semantics {
                contentDescription = "불러오는 중"
            },
        )
    }
}
```

로딩 중이라는 정보가 시각적으로만 표현되지 않도록 한다. 진행률을 알 수
있다면 단순히 "로딩 중"이라고만 하지 말고 실제 진행 상황을 제공할 수
있는지 검토한다.

## 12-3. 애니메이션과 움직임

-   애니메이션이 끝나기 전에도 중요한 정보와 동작에 접근할 수 있어야
    한다.
-   화면에서 사라진 요소가 접근성 포커스에 남지 않게 한다.
-   깜빡임이나 반복 움직임으로 중요한 정보를 전달하지 않는다.
-   시스템의 애니메이션 제거 설정을 고려해 필수 동작이 애니메이션에
    의존하지 않게 한다.

------------------------------------------------------------------------

# 13. 커스텀 컴포넌트와 Canvas 접근성

## 13-1. Canvas는 자동으로 의미를 제공하지 않는다

Canvas로 직접 그린 차트, 그래프, 다이어그램은 픽셀만으로 보조 기술에
충분한 정보를 전달하지 못한다.

``` kotlin
@Composable
fun SalesChart(
    summary: String,
    values: List<Float>,
) {
    Column {
        Canvas(
            modifier = Modifier
                .fillMaxWidth()
                .height(180.dp)
                .semantics {
                    contentDescription = summary
                },
        ) {
            // 차트 그리기
        }

        Text("월별 매출")
        Text(summary)
    }
}
```

차트의 핵심 정보를 텍스트 요약이나 데이터 목록으로도 제공한다.
`contentDescription` 하나에 모든 데이터 포인트를 길게 나열하는 방식은
피한다.

## 13-2. 커스텀 컴포넌트의 계약

커스텀 컴포넌트를 만들 때 아래를 정의한다.

  항목        질문
  ----------- ----------------------------------------------
  역할        버튼, 탭, 체크박스, 장식 중 무엇인가?
  이름        사용자가 무엇인지 이해할 수 있는가?
  상태        선택, 펼침, 활성, 진행 중 상태가 전달되는가?
  동작        클릭, 선택, 스크롤 등 동작이 노출되는가?
  포커스      탐색 순서가 자연스러운가?
  대체 입력   스와이프나 드래그에 버튼 대안이 있는가?

## 13-3. 드래그 앤 드롭

드래그로만 항목 순서를 바꿀 수 있게 만들지 않는다. 접근성 사용자를 위해
"위로 이동", "아래로 이동" 같은 대체 액션을 제공한다.

``` kotlin
Modifier.semantics {
    customActions = listOf(
        CustomAccessibilityAction("위로 이동") {
            onMoveUp()
            true
        },
        CustomAccessibilityAction("아래로 이동") {
            onMoveDown()
            true
        },
    )
}
```

## 13-4. 커스텀 컨트롤은 기본 컴포넌트와 동등한 정보를 제공한다

직접 만든 슬라이더나 별점 선택 UI라면 현재 값, 범위, 조작 방법을
전달해야 한다. 가능하면 Compose Material의 기본 컴포넌트를 사용하고,
커스텀 구현이 필요하면 `progressBarRangeInfo`, `setProgress`, `role` 등
적절한 시맨틱스를 검토한다.

------------------------------------------------------------------------

# 14. 접근성 테스트와 진단

## 14-1. 증상별 도구

  증상                           도구
  ------------------------------ -----------------------------------------
  TalkBack 낭독이 부자연스럽다   실제 TalkBack
  요소가 누락되거나 중복된다     Semantics Tree, Layout Inspector
  터치 대상이 작다               Accessibility Scanner, 실제 기기
  큰 글자에서 잘린다             시스템 글꼴 크기 설정, 다양한 화면 크기
  시맨틱스 계약이 깨졌다         Compose UI Test
  색상 대비가 부족하다           대비 검사 도구, 테마별 수동 확인

## 14-2. TalkBack 수동 테스트

1.  Android 설정에서 TalkBack을 켠다.
2.  화면을 왼쪽·오른쪽으로 쓸어 모든 접근성 요소를 순서대로 탐색한다.
3.  각 요소의 이름, 역할, 상태가 자연스럽게 읽히는지 확인한다.
4.  두 번 탭으로 동작을 실행할 수 있는지 확인한다.
5.  스크롤, 선택, 펼치기, 다이얼로그, 오류 흐름을 테스트한다.
6.  화면 회전이나 창 크기 변경 후 포커스가 사라지거나 엉키지 않는지
    확인한다.

TalkBack 제스처는 설정과 버전에 따라 달라질 수 있다. 테스트 기기의 실제
설정을 기준으로 확인한다.

## 14-3. Semantics Tree 확인

Compose UI Test에서 `printToLog`를 사용하면 테스트 중 시맨틱스 트리를
로그로 확인할 수 있다.

``` kotlin
@get:Rule
val composeRule = createComposeRule()

@Test
fun semanticsTree() {
    composeRule.setContent {
        AccessibleToolbar(
            onSearch = {},
            onMore = {},
        )
    }

    composeRule.onRoot().printToLog("SemanticsTree")
}
```

`useUnmergedTree = true`를 사용하면 병합 전 자식 노드도 확인할 수 있다.

``` kotlin
composeRule
    .onNodeWithContentDescription("검색")
    .assertExists()
    .assertHasClickAction()
```

## 14-4. 상태 검증

``` kotlin
@Test
fun selectedItem_exposesSelectedState() {
    composeRule.setContent {
        CategoryItem(
            title = "공지",
            selected = true,
            onClick = {},
        )
    }

    composeRule
        .onNodeWithText("공지")
        .assertIsSelected()
}
```

체크 상태, 선택 상태, 클릭 액션, 비활성 상태 등은 테스트로 고정할 수
있다. 테스트 matcher는 실제 시맨틱스 구조에 맞춰 선택한다.

## 14-5. Accessibility Scanner

Accessibility Scanner는 화면의 터치 대상 크기, 콘텐츠 라벨, 대비 등 흔한
문제를 찾는 데 도움이 된다. 다만 모든 접근성 문제를 자동으로 검출하지는
못한다. TalkBack으로 실제 탐색하는 테스트를 대체하지 않는다.

## 14-6. 폰트 스케일 테스트

최소한 다음 조건을 확인한다.

  조건                      목적
  ------------------------- -------------------------------
  기본 글자 크기            기본 레이아웃 회귀 확인
  큰 글자 크기              줄바꿈, 높이 확장 확인
  최대에 가까운 글자 크기   잘림, 버튼 밀림 확인
  좁은 화면                 가로 공간 부족 상황 확인
  태블릿 / 분할 화면        넓은 화면과 창 크기 변화 확인
  다크 모드                 색상 대비와 상태 구분 확인

------------------------------------------------------------------------

# 15. 흔한 실수

## 15-1. 모든 아이콘에 `contentDescription = null`

장식 아이콘은 괜찮지만 조작 가능한 아이콘에는 목적을 알려야 한다.
`IconButton` 안의 아이콘에 적절한 설명을 제공한다.

## 15-2. 모든 이미지에 설명을 넣음

장식 이미지까지 읽으면 낭독이 길어지고 핵심 정보가 묻힌다. 의미 있는
이미지에만 설명을 제공한다.

## 15-3. `contentDescription`에 역할까지 중복 작성

`"검색 버튼"` 대신 `"검색"`을 제공하고 버튼 역할은 컴포넌트가 전달하게
한다.

## 15-4. `clearAndSetSemantics` 남용

자식 버튼이나 상태 정보까지 제거할 수 있다. 기존 의미를 병합하거나
필요한 속성만 추가할 수 있는지 먼저 검토한다.

## 15-5. 카드 전체를 병합해 내부 버튼을 숨김

카드 열기와 메뉴 열기는 서로 다른 동작이다. 독립적인 조작 요소가 있다면
각각 접근 가능하게 구성한다.

## 15-6. `clickable`만 붙이고 역할과 상태를 고려하지 않음

선택 항목은 `selectable`, 토글은 `toggleable`, 버튼은 `Button` 등 의미에
맞는 API를 우선한다.

## 15-7. 터치 영역을 아이콘 크기와 같게 만듦

24dp 아이콘을 그대로 클릭 대상으로 만들지 않는다. 최소 48dp × 48dp의
실제 터치 영역을 확보한다.

## 15-8. 터치 영역만 키우고 컨트롤을 겹치게 배치

인접 버튼의 터치 영역이 겹치면 오작동할 수 있다. 충분한 간격과 실제 터치
테스트가 필요하다.

## 15-9. `fontScale`을 고정

사용자의 시스템 설정을 무시하지 않는다. `sp`를 사용하고 큰 글자에서
레이아웃을 재구성한다.

## 15-10. 모든 텍스트에 `maxLines = 1`

큰 글자와 긴 번역 문구에서 정보가 잘린다. 한 줄 제한이 꼭 필요한 곳에만
적용한다.

## 15-11. 고정 높이로 텍스트를 가둠

큰 글자에서 잘릴 수 있다. `height` 대신 `heightIn`이나 `defaultMinSize`
등 콘텐츠가 늘어날 수 있는 구조를 사용한다.

## 15-12. 색상만으로 오류와 선택을 표현

텍스트, 아이콘, 모양 등 다른 시각적 단서를 함께 제공한다.

## 15-13. 모든 변경에 `liveRegion` 적용

TalkBack이 지나치게 자주 알린다. 사용자가 알아야 하는 중요한 동적
메시지에만 사용한다.

## 15-14. 스와이프 동작만 제공

TalkBack 사용자는 스와이프 제스처를 일반 탐색에 사용한다. 메뉴, 버튼,
사용자 정의 접근성 액션 등 대체 수단을 제공한다.

## 15-15. 시맨틱스 트리만 보고 완료 처리

트리 구조가 맞아도 실제 낭독이 어색할 수 있다. TalkBack으로 직접
확인한다.

## 15-16. 기본 컴포넌트를 직접 재구현

기본 Material 컴포넌트가 제공하는 역할, 상태, 포커스, 터치 처리를 놓칠
수 있다. 기본 컴포넌트를 우선한다.

------------------------------------------------------------------------

# 16. 전체 예제 (복붙용)

## 16-1. 접근성 있는 문서 행

``` kotlin
@Composable
fun AccessibleNoteRow(
    title: String,
    updatedText: String,
    bookmarked: Boolean,
    onOpen: () -> Unit,
    onBookmark: () -> Unit,
    modifier: Modifier = Modifier,
) {
    Row(
        modifier = modifier
            .fillMaxWidth()
            .padding(horizontal = 8.dp, vertical = 4.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Row(
            modifier = Modifier
                .weight(1f)
                .defaultMinSize(minHeight = 56.dp)
                .clickable(onClick = onOpen)
                .semantics(mergeDescendants = true) {}
                .padding(12.dp),
            verticalAlignment = Alignment.CenterVertically,
        ) {
            Icon(
                imageVector = Icons.Default.Description,
                contentDescription = null,
            )

            Spacer(Modifier.width(12.dp))

            Column(Modifier.weight(1f)) {
                Text(
                    text = title,
                    style = MaterialTheme.typography.bodyLarge,
                )
                Text(
                    text = updatedText,
                    style = MaterialTheme.typography.bodySmall,
                )
            }
        }

        IconButton(onClick = onBookmark) {
            Icon(
                imageVector = if (bookmarked) {
                    Icons.Default.Bookmark
                } else {
                    Icons.Default.BookmarkBorder
                },
                contentDescription = if (bookmarked) {
                    "북마크 해제"
                } else {
                    "북마크 추가"
                },
            )
        }
    }
}
```

핵심은 문서 열기 영역과 북마크 버튼을 별도 조작 요소로 유지하는 것이다.
문서 영역의 자식은 병합하되 북마크 버튼은 병합 범위 밖에 둔다.

## 16-2. 접근성 있는 선택 항목

``` kotlin
@Composable
fun AccessibleSelectableRow(
    title: String,
    selected: Boolean,
    onSelectedChange: (Boolean) -> Unit,
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .toggleable(
                value = selected,
                role = Role.Checkbox,
                onValueChange = onSelectedChange,
            )
            .defaultMinSize(minHeight = 48.dp)
            .padding(horizontal = 16.dp, vertical = 12.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Text(title, modifier = Modifier.weight(1f))
        Checkbox(
            checked = selected,
            onCheckedChange = null,
        )
    }
}
```

행 전체를 하나의 체크박스 조작으로 제공한다. 내부 `Checkbox`에는 별도
콜백을 주지 않아 중복 조작을 방지한다.

## 16-3. 큰 글자에서도 늘어나는 설정 행

``` kotlin
@Composable
fun AccessibleSettingRow(
    title: String,
    description: String,
    checked: Boolean,
    onCheckedChange: (Boolean) -> Unit,
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .toggleable(
                value = checked,
                role = Role.Switch,
                onValueChange = onCheckedChange,
            )
            .defaultMinSize(minHeight = 64.dp)
            .padding(horizontal = 16.dp, vertical = 12.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Column(
            modifier = Modifier.weight(1f),
        ) {
            Text(
                text = title,
                style = MaterialTheme.typography.bodyLarge,
            )
            Text(
                text = description,
                style = MaterialTheme.typography.bodyMedium,
            )
        }

        Spacer(Modifier.width(12.dp))

        Switch(
            checked = checked,
            onCheckedChange = null,
        )
    }
}
```

## 16-4. 테스트 예제

``` kotlin
@Test
fun bookmarkButton_hasActionLabel() {
    composeRule.setContent {
        AccessibleNoteRow(
            title = "회의록",
            updatedText = "2026.12.22 수정",
            bookmarked = false,
            onOpen = {},
            onBookmark = {},
        )
    }

    composeRule
        .onNodeWithContentDescription("북마크 추가")
        .assertExists()
        .assertHasClickAction()
}
```

## 16-5. 의존성 및 테스트 설정

``` kotlin
// app/build.gradle.kts
dependencies {
    implementation(platform("androidx.compose:compose-bom:<사용 버전>"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")

    // Compose UI Test
    androidTestImplementation(platform("androidx.compose:compose-bom:<사용 버전>"))
    androidTestImplementation("androidx.compose.ui:ui-test-junit4")
    debugImplementation("androidx.compose.ui:ui-test-manifest")
}
```

## 16-6. 접근성 점검 체크리스트

  영역          점검 항목
  ------------- ---------------------------------------------------------
  TalkBack      모든 조작 요소에 목적이 전달되는가
  역할          버튼, 탭, 체크박스, 스위치 역할이 올바른가
  상태          선택, 체크, 펼침, 비활성 상태가 전달되는가
  탐색          읽기 순서가 시각적·논리적 순서와 일치하는가
  병합          하나의 동작은 자연스럽게 묶이고 독립 동작은 분리되는가
  이미지        의미 있는 이미지에 설명이 있고 장식 이미지는 제외했는가
  터치          주요 대상이 최소 48dp × 48dp인가
  폰트          큰 글자에서 잘림·겹침·가로 넘침이 없는가
  색상          상태를 색상만으로 전달하지 않는가
  입력          라벨, 오류, 필수 여부가 전달되는가
  동적 콘텐츠   중요한 변경만 적절히 안내하는가
  대체 동작     스와이프·드래그에 대체 수단이 있는가
  테스트        실제 TalkBack과 자동화 테스트를 모두 수행했는가

------------------------------------------------------------------------

# 정리

1.  Compose 접근성의 핵심은 화면의 픽셀이 아니라 **Semantics Tree에
    의미를 정확히 제공하는 것**이다. 이름, 역할, 상태, 동작이 사용자에게
    전달되어야 한다.
2.  **기본 Material 컴포넌트를 우선한다.** `Button`, `IconButton`,
    `Checkbox`, `Switch`, `selectable`, `toggleable`은 기본 시맨틱스를
    제공한다. 커스텀 UI에서만 필요한 속성을 직접 추가한다.
3.  `contentDescription`은 목적을 짧게 설명한다. 장식 이미지는 `null`로
    제외하고, 의미 있는 이미지는 설명한다. 역할을 설명에 중복해서 넣지
    않는다.
4.  카드와 행은 동작 단위에 맞춰 병합한다. `mergeDescendants`는 하나의
    동작을 묶을 때, `clearAndSetSemantics`는 기존 자식 의미를 의도적으로
    제거할 때 사용한다. 내부의 독립 버튼을 숨기지 않도록 주의한다.
5.  선택, 체크, 펼침, 비활성 상태를 적절한 시맨틱스로 전달한다. 상태와
    동작이 다른 UI라면 `clickable` 하나로 뭉뚱그리지 않고 `selectable`,
    `toggleable` 등 의미에 맞는 API를 쓴다.
6.  터치 대상은 일반적으로 **최소 48dp × 48dp**를 목표로 한다. 아이콘
    그래픽 크기와 실제 터치 영역을 분리하고, 주변 컨트롤과의 간격도
    확인한다.
7.  텍스트는 `sp`로 지정하고 시스템 폰트 스케일을 존중한다. 고정 높이와
    무조건적인 한 줄 제한을 피하고 큰 글자에서 레이아웃이 자연스럽게
    늘어나거나 재배치되게 한다.
8.  오류, 선택, 성공을 색상만으로 표현하지 않는다. 명도 대비를 확인하고
    텍스트나 아이콘 같은 추가 단서를 제공한다.
9.  스와이프와 드래그만으로 중요한 기능을 제공하지 않는다. 버튼이나
    `customActions` 등 보조 기술 사용자가 실행할 대체 수단을 제공한다.
10. 접근성은 코드 리뷰만으로 끝나지 않는다. Semantics Tree와 Compose UI
    Test로 구조를 검증하고, 실제 기기에서 TalkBack·큰 글자·터치 영역을
    함께 테스트한다.
