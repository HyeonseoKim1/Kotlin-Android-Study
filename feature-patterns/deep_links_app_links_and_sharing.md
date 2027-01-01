# Deep Links, App Links & Sharing

> Android 딥링크·앱 링크·공유 기능 구현 가이드\
> 주요 기술: Deep Link, Android App Links, Intent Filter, 링크 검증,
> Sharesheet, ACTION_SEND, 공유 데이터 수신

## 목차

1.  딥링크와 공유 기능의 전체 구조
2.  Deep Link와 Android App Links 비교
3.  URL 구조와 라우팅 설계
4.  Manifest Intent Filter 설정
5.  Android App Links 도메인 검증
6.  링크 수신 및 안전한 검증
7.  Compose Navigation과 딥링크 연결
8.  로그인·인증 후 딥링크 복귀
9.  링크 데이터와 화면 상태 처리
10. Android Sharesheet 이해
11. 텍스트·URL 공유하기
12. 이미지·파일 공유하기
13. 앱에서 공유 데이터 받기
14. 보안·개인정보·오류 처리
15. 테스트 및 디버깅
16. 통합 아키텍처와 구현 체크리스트

------------------------------------------------------------------------

## 1. 딥링크와 공유 기능의 전체 구조

딥링크와 공유하기는 앱과 외부 콘텐츠를 연결하지만 방향과 목적이 다르다.

-   **딥링크(Deep Link)**: 외부 URL 또는 앱 내부 링크를 통해 특정
    화면으로 이동
-   **Android App Links**: 웹 도메인 소유권을 검증해 해당 도메인 URL을
    앱에서 신뢰성 있게 열도록 하는 Android 기능
-   **공유하기(Share)**: 현재 앱의 콘텐츠를 다른 앱으로 전달
-   **공유 받기(Receive Share)**: 다른 앱이 전달한 텍스트, URL, 이미지,
    파일 등을 현재 앱에서 수신

``` text
외부 앱 / 브라우저
       | URL 실행
       v
Android Intent Resolver
       v
앱 링크 검증 및 Activity 전달
       v
URL 파싱 / 검증 / 인증 확인
       v
앱 내부 Navigation
       v
대상 화면 표시

현재 앱 콘텐츠
       | ACTION_SEND
       v
Android Sharesheet
       v
사용자가 대상 앱 선택
       v
콘텐츠 전달
```

  -----------------------------------------------------------------------
  기능                    주요 구성               목적
  ----------------------- ----------------------- -----------------------
  Custom Scheme Deep Link `intent-filter`, URI    앱 화면 열기
                          scheme                  

  Verified App Links      HTTPS,                  도메인 검증 기반 앱
                          `assetlinks.json`       연결

  공유하기                `Intent.ACTION_SEND`    다른 앱으로 콘텐츠 전달

  공유 받기               `ACTION_SEND`, MIME     다른 앱의 콘텐츠 수신
                          type                    
  -----------------------------------------------------------------------

딥링크는 화면 이동 기능일 뿐 사용자의 권한이나 데이터 접근 권한을
보장하지 않는다. 링크에 포함된 ID와 파라미터는 서버 또는 앱의 권한
정책으로 다시 검증해야 한다.

## 2. Deep Link와 Android App Links 비교

### Deep Link

앱이 특정 URI를 처리하도록 등록하는 방식이다.

``` text
myapp://post/123
myapp://user/42
```

Custom Scheme은 앱이 설치되어 있지 않거나 동일한 scheme을 여러 앱이
등록한 경우 연결이 모호해질 수 있다. 외부에서 널리 배포할 웹 링크에는
HTTPS App Links를 우선 고려한다.

### Android App Links

웹사이트 도메인과 Android 앱의 관계를 검증하는 HTTPS 딥링크다.

``` text
https://example.com/posts/123
```

도메인에 `assetlinks.json`을 배치하고 앱의 패키지명 및 서명 인증서
지문을 선언하면 Android가 앱과 웹사이트의 관계를 검증할 수 있다.

  구분           Custom Scheme             Android App Links
  -------------- ------------------------- ---------------------------
  URI 예시       `myapp://...`             `https://example.com/...`
  도메인 검증    없음                      Digital Asset Links
  앱 미설치 시   처리 앱이 없을 수 있음    웹으로 연결 가능
  링크 신뢰성    도메인 소유 증명 불가     도메인-앱 관계 검증
  권장 용도      앱 내부 연동, 보조 링크   외부 공유용 웹 링크

Custom Scheme도 수신 데이터를 신뢰하지 말고 별도 검증해야 한다.

## 3. URL 구조와 라우팅 설계

딥링크 구현 전에 URL 규칙을 정의한다. URL 구조가 화면 구조와 지나치게
결합되면 화면 개편 때 기존 링크가 깨질 수 있으므로 안정적인 리소스 중심
경로를 권장한다.

``` text
https://example.com/posts/{postId}
https://example.com/users/{userId}
https://example.com/invitations/{inviteCode}
```

설계 원칙:

-   경로 이름은 의미가 명확하고 장기적으로 유지할 수 있게 작성한다.
-   ID는 타입과 형식을 검증한다.
-   민감 정보나 인증 토큰을 URL에 직접 포함하지 않는다.
-   쿼리 파라미터는 필수와 선택 항목을 구분한다.
-   앱이 없는 사용자를 위한 웹 fallback 페이지를 제공한다.

``` kotlin
data class AppDeepLink(
    val type: String,
    val id: String,
)

fun parseDeepLink(uri: Uri): AppDeepLink? {
    if (uri.scheme != "https") return null
    if (uri.host != "example.com") return null

    val segments = uri.pathSegments

    return when {
        segments.size == 2 && segments[0] == "posts" -> {
            val postId = segments[1]
            if (postId.matches(Regex("[A-Za-z0-9_-]{1,64}"))) {
                AppDeepLink(type = "post", id = postId)
            } else null
        }
        else -> null
    }
}
```

허용 도메인은 명시적인 allowlist로 관리한다. `endsWith("example.com")`
같은 느슨한 검증은 `notexample.com`이나 `example.com.attacker.test`를
잘못 허용할 수 있으므로 피한다.

## 4. Manifest Intent Filter 설정

딥링크를 수신할 Activity에 `intent-filter`를 선언한다.

### Custom Scheme

``` xml
<activity
    android:name=".MainActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="myapp" android:host="post" />
    </intent-filter>
</activity>
```

위 예시는 `myapp://post/...` 형태의 URI를 처리한다.

### HTTPS App Links

``` xml
<activity
    android:name=".MainActivity"
    android:exported="true">
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data
            android:scheme="https"
            android:host="example.com"
            android:pathPrefix="/posts" />
    </intent-filter>
</activity>
```

여러 도메인과 경로를 등록할 때 `<data>` 요소의 조합 방식에 주의한다.
독립적인 도메인/스킴 조합은 별도 intent-filter로 분리하는 것이 안전하다.
`android:autoVerify="true"`를 선언했다고 검증 성공이 보장되는 것은
아니다.

## 5. Android App Links 도메인 검증

App Links는 Digital Asset Links로 앱과 웹사이트의 관계를 검증한다.

파일 위치:

``` text
https://example.com/.well-known/assetlinks.json
```

예시:

``` json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.app",
      "sha256_cert_fingerprints": [
        "AA:BB:CC:DD:..."
      ]
    }
  }
]
```

실제 배포 시에는 실제 패키지명과 서명 인증서 SHA-256 지문을 사용한다.
Play App Signing을 사용한다면 로컬 업로드 키가 아니라 Play 앱 서명 키의
인증서 지문을 확인한다.

검증 체크리스트:

-   HTTPS로 접근 가능한가?
-   `/.well-known/assetlinks.json` 경로가 정확한가?
-   JSON 형식이 올바른가?
-   패키지명이 설치 앱과 일치하는가?
-   SHA-256 지문이 배포 앱 서명 인증서와 일치하는가?
-   리다이렉트나 인증 요구 없이 파일을 읽을 수 있는가?
-   운영 도메인 및 서브도메인마다 파일이 구성되어 있는가?

``` bash
adb shell pm verify-app-links --re-verify com.example.app
adb shell pm get-app-links com.example.app
```

Android 버전과 제조사에 따라 명령 결과 및 설정 화면 표현이 다를 수 있다.

## 6. 링크 수신 및 안전한 검증

앱이 최초 실행될 때뿐 아니라 이미 실행 중일 때 새로운 링크가 전달되는
경우도 처리해야 한다.

``` kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        intent?.data?.let(::handleIncomingUri)
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        setIntent(intent)
        intent.data?.let(::handleIncomingUri)
    }

    private fun handleIncomingUri(uri: Uri) {
        val deepLink = parseDeepLink(uri) ?: return
        // 앱 수준 라우터로 전달
    }
}
```

`launchMode`와 태스크 구성에 따라 새 Intent가 `onCreate()` 또는
`onNewIntent()`로 전달될 수 있으므로 두 경로를 모두 고려한다.

검증 단계:

1.  scheme이 허용된 값인지 확인한다.
2.  host가 정확한 allowlist에 포함되는지 확인한다.
3.  path와 path segment 개수를 확인한다.
4.  ID와 쿼리 파라미터 형식을 검증한다.
5.  user-info, port, fragment 등을 정책에 따라 거부한다.
6.  서버에서 대상 리소스의 존재 여부와 접근 권한을 확인한다.
7.  검증된 내부 라우트만 Navigation 계층에 전달한다.

``` kotlin
fun isAllowedUri(uri: Uri): Boolean {
    return uri.scheme == "https" &&
        uri.host == "example.com" &&
        uri.userInfo == null &&
        (uri.port == -1 || uri.port == 443)
}
```

URL에 담긴 ID가 유효하더라도 해당 리소스에 접근할 권한이 있다는 뜻은
아니다. 서버 API에서도 사용자 인증과 리소스 권한 검사를 수행한다.

## 7. Compose Navigation과 딥링크 연결

Navigation Compose는 `composable`의 `deepLinks`에 URI 패턴을 등록해
목적지에 연결할 수 있다.

``` kotlin
NavHost(
    navController = navController,
    startDestination = "home"
) {
    composable("home") {
        HomeScreen()
    }

    composable(
        route = "post/{postId}",
        deepLinks = listOf(
            navDeepLink {
                uriPattern = "https://example.com/posts/{postId}"
            }
        )
    ) { backStackEntry ->
        val postId = backStackEntry.arguments?.getString("postId")
        PostRoute(postId = postId)
    }
}
```

설계 팁:

-   외부 URL을 곧바로 화면에 전달하지 말고 내부 목적지 모델로 변환한다.
-   route argument의 필수 여부와 타입을 정의한다.
-   외부 링크 진입 시 Back 동작을 정의한다.
-   cold start와 warm start를 모두 테스트한다.
-   로그인 전 접근할 수 없는 화면은 인증 흐름과 연결한다.

Navigation의 딥링크 매칭만으로 도메인 소유권이나 서버 권한이 검증되는
것은 아니다.

## 8. 로그인·인증 후 딥링크 복귀

로그인하지 않은 사용자가 보호된 링크를 열면 로그인 후 원래 목적지로
이동할 수 있어야 한다.

``` text
외부 링크 수신
      |
URI / 파라미터 검증
      |
로그인 상태 확인
      +---- 로그인 완료 ----> 대상 화면
      |
로그인 화면
      |
로그인 성공
      |
보류 중인 목적지 재검증
      |
대상 화면
```

``` kotlin
sealed interface PendingDestination {
    data class Post(val postId: String) : PendingDestination
    data class User(val userId: String) : PendingDestination
}
```

외부 URI 전체를 저장해 나중에 무조건 실행하기보다 검증된 내부 목적지
모델로 변환해 보관한다.

로그인 후에는 접근 권한, 리소스 삭제 여부, 링크 만료, 초대 코드 사용
여부를 다시 확인한다. 로그인 화면의 `redirect` 파라미터를 무조건
실행하면 Open Redirect 취약점이 발생할 수 있으므로 내부 라우트
allowlist를 사용한다.

## 9. 링크 데이터와 화면 상태 처리

딥링크는 UI가 준비되기 전에 수신될 수 있으므로 URI 수신과 화면 이동을
분리한다.

-   인증이 필요한 링크는 보류 상태로 관리한다.
-   네트워크 요청은 ViewModel 또는 Repository에서 수행한다.
-   동일 링크 중복 전달 시 중복 Navigation을 방지한다.
-   잘못된 링크는 오류 화면 또는 기본 화면으로 처리한다.

``` kotlin
sealed interface DeepLinkEvent {
    data class OpenPost(val postId: String) : DeepLinkEvent
    data class OpenUser(val userId: String) : DeepLinkEvent
    data object InvalidLink : DeepLinkEvent
}
```

이벤트 재전달로 동일 화면이 여러 번 쌓이지 않도록 소비 시점과 중복 방지
키를 설계한다.

## 10. Android Sharesheet 이해

Android Sharesheet는 사용자가 다른 앱이나 대상으로 콘텐츠를 공유하도록
제공하는 시스템 UI다.

일반적인 공유는 `Intent.ACTION_SEND` 또는
`Intent.ACTION_SEND_MULTIPLE`로 구현하고 `Intent.createChooser()`를
사용한다.

장점:

-   설치된 앱과 공유 대상을 시스템이 표시한다.
-   사용자가 원하는 앱을 직접 선택할 수 있다.
-   대상 앱 목록을 직접 구현할 필요가 없다.
-   Android 버전에 맞는 시스템 공유 UI를 사용할 수 있다.

특별한 요구가 없다면 시스템 Sharesheet를 우선 사용한다.

## 11. 텍스트·URL 공유하기

텍스트와 URL은 `ACTION_SEND`와 `text/plain`으로 공유한다.

``` kotlin
fun shareText(context: Context, text: String) {
    val sendIntent = Intent(Intent.ACTION_SEND).apply {
        type = "text/plain"
        putExtra(Intent.EXTRA_TEXT, text)
    }

    context.startActivity(
        Intent.createChooser(sendIntent, "공유하기")
    )
}
```

``` kotlin
fun sharePost(
    context: Context,
    title: String,
    url: String,
) {
    val intent = Intent(Intent.ACTION_SEND).apply {
        type = "text/plain"
        putExtra(Intent.EXTRA_TEXT, "$title\n$url")
    }

    context.startActivity(
        Intent.createChooser(intent, "게시글 공유")
    )
}
```

공유 URL은 검증된 HTTPS 링크를 사용하고 개인 식별 정보나 세션 토큰을
넣지 않는다. 대상 앱마다 `EXTRA_TEXT` 처리 방식이 다를 수 있으므로 실제
주요 앱에서 확인한다.

## 12. 이미지·파일 공유하기

이미지나 파일 공유에는 `content://` URI와 `FileProvider`를 사용한다.
내부 파일 경로나 `file://` URI를 외부 앱에 직접 전달하지 않는다.

Manifest:

``` xml
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths" />
</provider>
```

`res/xml/file_paths.xml`:

``` xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <cache-path name="shared_images" path="shared/" />
</paths>
```

이미지 공유:

``` kotlin
fun shareImage(context: Context, imageFile: File) {
    val contentUri = FileProvider.getUriForFile(
        context,
        "${context.packageName}.fileprovider",
        imageFile
    )

    val intent = Intent(Intent.ACTION_SEND).apply {
        type = "image/*"
        putExtra(Intent.EXTRA_STREAM, contentUri)
        clipData = ClipData.newUri(
            context.contentResolver,
            "shared image",
            contentUri
        )
        addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    }

    context.startActivity(
        Intent.createChooser(intent, "이미지 공유")
    )
}
```

여러 파일 공유 예시:

``` kotlin
fun shareImages(context: Context, uris: ArrayList<Uri>) {
    if (uris.isEmpty()) return

    val clip = ClipData.newUri(
        context.contentResolver,
        "shared files",
        uris.first()
    )

    uris.drop(1).forEach { uri ->
        clip.addItem(ClipData.Item(uri))
    }

    val intent = Intent(Intent.ACTION_SEND_MULTIPLE).apply {
        type = "image/*"
        putParcelableArrayListExtra(Intent.EXTRA_STREAM, uris)
        clipData = clip
        addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    }

    context.startActivity(
        Intent.createChooser(intent, "이미지 공유")
    )
}
```

  파일        MIME Type
  ----------- ----------------------------
  PNG         `image/png`
  JPEG        `image/jpeg`
  PDF         `application/pdf`
  텍스트      `text/plain`
  동영상      `video/*`
  임의 파일   `application/octet-stream`

FileProvider 경로는 필요한 디렉터리만 좁게 노출한다. 공유 파일은 캐시 등
임시 저장소에 두고 적절한 시점에 정리한다.

## 13. 앱에서 공유 데이터 받기

다른 앱이 공유하기를 실행하면 Android는 수신 앱의 Intent Filter와 MIME
Type을 확인해 앱을 선택지로 표시한다.

텍스트 수신 Manifest:

``` xml
<activity
    android:name=".ShareReceiverActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.SEND" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:mimeType="text/plain" />
    </intent-filter>
</activity>
```

이미지 수신 필터:

``` xml
<intent-filter>
    <action android:name="android.intent.action.SEND" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:mimeType="image/*" />
</intent-filter>
```

텍스트 수신:

``` kotlin
fun extractSharedText(intent: Intent): String? {
    if (intent.action != Intent.ACTION_SEND) return null
    if (intent.type != "text/plain") return null

    return intent.getStringExtra(Intent.EXTRA_TEXT)
        ?.takeIf { it.isNotBlank() }
}
```

이미지 URI 수신:

``` kotlin
fun extractSharedImage(intent: Intent): Uri? {
    if (intent.action != Intent.ACTION_SEND) return null
    if (intent.type?.startsWith("image/") != true) return null

    return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
        intent.getParcelableExtra(Intent.EXTRA_STREAM, Uri::class.java)
    } else {
        @Suppress("DEPRECATION")
        intent.getParcelableExtra(Intent.EXTRA_STREAM)
    }
}
```

`ACTION_SEND_MULTIPLE`은 URI 목록을 전달할 수 있다. Android 버전에 맞는
타입 안전 API를 사용하고 URI 수와 파일 크기를 제한한다.

수신 URI는 신뢰할 수 없는 외부 입력이다. 파일명, MIME Type, 크기, 실제
콘텐츠를 검증하고 필요한 경우 앱 전용 저장소로 복사한다. URI 권한이
유효한 동안에만 읽을 수 있으므로 비동기 처리가 길다면 권한 유지 또는
안전한 내부 복사 전략을 고려한다.

## 14. 보안·개인정보·오류 처리

### 딥링크 보안

-   허용된 scheme과 host만 처리한다.
-   path 및 query parameter의 타입·길이를 검증한다.
-   외부 링크 ID만으로 접근 권한을 판단하지 않는다.
-   토큰, 비밀번호, 개인정보를 URL에 넣지 않는다.
-   redirect URL은 내부 allowlist로 제한한다.
-   초대 코드는 서버에서 유효성 및 사용 여부를 확인한다.
-   중복 실행이나 재전송에 안전하도록 서버 요청을 설계한다.

### 공유 수신 보안

-   URI를 신뢰하지 않고 MIME Type과 실제 파일 내용을 확인한다.
-   파일 크기, 개수, 확장자, 압축 해제 크기를 제한한다.
-   외부 파일을 실행하거나 신뢰된 경로로 취급하지 않는다.
-   민감 파일 공유 시 사용자에게 명확히 알린다.
-   임시 공유 파일은 적절한 시점에 정리한다.
-   파일 읽기 실패, 권한 만료, 공급자 오류를 처리한다.

  실수                        위험                  개선
  --------------------------- --------------------- ----------------------------
  모든 host 허용              악성 링크 실행        정확한 allowlist
  URL ID를 권한으로 간주      권한 우회             서버 권한 확인
  `file://` 전달              접근 실패·보안 문제   FileProvider
  내부 파일 경로 노출         앱 데이터 노출        좁은 FileProvider 경로
  외부 redirect 무조건 실행   Open Redirect         내부 목적지 allowlist
  MIME Type만 신뢰            파일 위장             콘텐츠 검증
  URI 권한 누락               수신 앱 읽기 실패     읽기 권한 flag 및 ClipData
  딥링크 중복 처리            화면 중복 적재        이벤트 중복 방지

## 15. 테스트 및 디버깅

딥링크는 앱 미설치, 최초 실행, 실행 중, 로그인 전후 등 여러 진입 상태를
테스트한다.

``` bash
adb shell am start \
  -a android.intent.action.VIEW \
  -d "https://example.com/posts/123" \
  com.example.app
```

Custom Scheme:

``` bash
adb shell am start \
  -a android.intent.action.VIEW \
  -d "myapp://post/123" \
  com.example.app
```

App Links 검증:

``` bash
adb shell pm verify-app-links --re-verify com.example.app
adb shell pm get-app-links com.example.app
```

  시나리오                 기대 결과
  ------------------------ --------------------------
  앱 설치 + 검증 성공      앱에서 URL 열림
  앱 미설치                웹 fallback 동작
  검증 실패                OS 링크 처리 정책에 따름
  잘못된 host              링크 거부
  잘못된 ID                오류 처리
  로그인 전 보호 링크      로그인 후 목적지 복귀
  앱 종료 상태 링크 실행   `onCreate` 처리
  앱 실행 중 링크 실행     `onNewIntent` 처리
  텍스트 공유 수신         공유 내용 표시
  이미지 공유 수신         URI 읽기 및 미리보기
  여러 파일 수신           전체 파일 처리 및 제한
  읽기 권한 만료           안전한 오류 안내

디버깅 시 Manifest `exported`, Intent Action/Category, MIME Type,
assetlinks 파일, 실제 서명 지문, Activity launchMode, FileProvider
authority, URI grant flag 및 ClipData를 확인한다.

## 16. 통합 아키텍처와 구현 체크리스트

``` text
External Entry
 ├─ App Link / Deep Link
 └─ Share Intent
        |
        v
MainActivity / EntryActivity
        |
        v
ExternalInputHandler
 ├─ DeepLinkParser
 ├─ DeepLinkValidator
 └─ ShareContentExtractor
        |
        v
App Router / ViewModel
 ├─ Authentication Check
 ├─ Pending Destination
 └─ Navigation Event
        |
        v
Feature Screen

Feature Screen
      |
      v
ShareManager
      |
      v
Android Sharesheet
      |
      v
Target App
```

  구성 요소                 책임
  ------------------------- ------------------------------------
  `ExternalInputHandler`    외부 Intent 수신
  `DeepLinkParser`          URI를 내부 목적지로 변환
  `DeepLinkValidator`       scheme, host, path, parameter 검증
  `AppRouter`               인증 상태와 Navigation 조정
  `ShareManager`            Sharesheet 호출
  `ShareContentExtractor`   공유 수신 데이터 추출
  `FileProvider`            외부 앱에 제한된 파일 URI 제공

### 구현 순서

1.  외부에서 열 수 있는 화면과 URL 규칙을 정의한다.
2.  Custom Scheme과 HTTPS App Links 사용 범위를 결정한다.
3.  Manifest Intent Filter를 구성한다.
4.  `assetlinks.json`과 서명 지문을 배포한다.
5.  URI 파서와 allowlist 검증기를 구현한다.
6.  `onCreate`와 `onNewIntent` 수신 경로를 연결한다.
7.  Navigation과 로그인 후 복귀 정책을 구현한다.
8.  텍스트·URL 공유를 Sharesheet로 구현한다.
9.  파일 공유가 필요하면 FileProvider를 구성한다.
10. 외부 공유 수신 Intent와 파일 검증을 구현한다.
11. 앱 미설치, 프로세스 종료, 중복 이벤트, 권한 오류를 테스트한다.

### 최종 체크리스트

-   [ ] 외부 링크 URL 규칙이 문서화되어 있는가?
-   [ ] HTTPS App Links 도메인 검증이 성공하는가?
-   [ ] 실제 배포 서명 인증서 지문을 등록했는가?
-   [ ] 허용되지 않은 scheme/host를 거부하는가?
-   [ ] URI 파라미터를 검증하고 서버 권한을 확인하는가?
-   [ ] `onCreate`와 `onNewIntent`를 모두 처리하는가?
-   [ ] 로그인 후 원래 목적지로 안전하게 복귀하는가?
-   [ ] 중복 링크 실행을 방지하는가?
-   [ ] 공유 시 시스템 Sharesheet를 사용하는가?
-   [ ] 파일 공유에 FileProvider를 사용하는가?
-   [ ] 공유 URI에 읽기 권한을 부여하는가?
-   [ ] 공유 받은 파일의 MIME Type과 크기를 검증하는가?
-   [ ] 앱 미설치·오류·권한 만료 상황을 테스트했는가?

------------------------------------------------------------------------

## 참고 자료

-   Android Developers --- [Create deep
    links](https://developer.android.com/training/app-links/deep-linking)
-   Android Developers --- [Verify Android App
    Links](https://developer.android.com/training/app-links/verify-android-applinks)
-   Android Developers --- [Send simple data to other
    apps](https://developer.android.com/training/sharing/send)
-   Android Developers --- [Receive simple data from other
    apps](https://developer.android.com/training/sharing/receive)
-   Android Developers ---
    [FileProvider](https://developer.android.com/reference/androidx/core/content/FileProvider)
-   Android Developers --- [Navigation
    Compose](https://developer.android.com/develop/ui/compose/navigation)

> 링크 검증 및 Intent 처리 동작은 OS 버전, 앱 서명, 설치 상태, 제조사
> 설정에 따라 차이가 있을 수 있다. 배포 전 실제 서명된 빌드와 주요
> Android 버전에서 검증한다.
