# Biometric Authentication & App Lock

> Android 생체 인증과 앱 잠금 구현 가이드\
> 주요 기술: `BiometricPrompt`, Android Keystore, `CryptoObject`, 앱
> 잠금 상태 관리, 잠금 타이밍

## 목차

1.  생체 인증과 앱 잠금의 전체 구조
2.  Android 생체 인증 API 이해
3.  권한 및 의존성 설정
4.  BiometricPrompt 기본 구현
5.  인증 가능 여부와 기기 상태 확인
6.  인증 결과와 오류 처리
7.  Android Keystore의 역할
8.  키 생성과 생체 인증 연결
9.  CryptoObject를 이용한 암호화 작업
10. 앱 잠금 상태 모델 설계
11. 잠금 타이밍과 백그라운드 전환
12. 프로세스 재생성 및 화면 복귀 처리
13. Compose와 ViewModel 연동
14. 보안 설계와 흔한 실수
15. 테스트 및 디버깅
16. 통합 아키텍처와 구현 체크리스트

------------------------------------------------------------------------

## 1. 생체 인증과 앱 잠금의 전체 구조

생체 인증은 사용자의 지문이나 얼굴 등 기기에서 제공하는 생체 인식
수단으로 본인 여부를 확인하는 기능이다. 앱 잠금은 앱이 백그라운드로
이동하거나 일정 시간 사용되지 않은 뒤 다시 열릴 때 인증을 요구하는
기능이다.

두 기능은 연결되지만 같은 개념은 아니다.

-   **생체 인증**: Android 시스템에 인증을 요청하고 인증 결과를 받는
    기능
-   **앱 잠금**: 언제 잠글지, 어떤 화면을 보호할지, 인증 후 어떻게
    복귀할지 결정하는 앱 정책
-   **Keystore**: 암호화 키를 안전하게 생성·보관하고 키 사용을 인증과
    연결하는 보안 기반

일반적인 흐름은 다음과 같다.

``` text
앱 실행 / 포그라운드 복귀
        |
        v
잠금 정책 확인
        |
        +---- 잠금 불필요 ----> 보호된 화면 표시
        |
        v
잠금 화면 표시
        |
        v
BiometricPrompt 호출
        |
        +---- 성공 ----> 잠금 해제
        |
        +---- 실패/취소 ----> 잠금 화면 유지
```

### 앱 잠금과 민감 작업 인증의 차이

  구분            앱 잠금                   민감 작업 인증
  --------------- ------------------------- ----------------------------
  목적            앱 화면 접근 제한         특정 작업 승인
  예시            앱 재실행, 복귀 시 잠금   송금, 개인정보 표시
  인증 정책       앱이 잠금 시점 결정       작업 실행 직전에 인증
  Keystore 연계   선택 사항                 암호화 키 사용과 연계 권장

단순히 화면 진입을 막는 앱 잠금은 `BiometricPrompt`만으로 구현할 수
있다. 하지만 암호화된 데이터의 복호화나 민감 작업 승인을 생체 인증에
강하게 묶으려면 Keystore와 `CryptoObject`를 함께 사용하는 것이 좋다.

------------------------------------------------------------------------

## 2. Android 생체 인증 API 이해

Android에서는 `BiometricPrompt`를 통해 시스템이 제공하는 인증 UI를
사용한다. 앱이 지문 센서나 얼굴 인식 센서를 직접 제어하지 않는다.

주요 클래스는 다음과 같다.

  API                        역할
  -------------------------- ---------------------------------------
  `BiometricPrompt`          시스템 생체 인증 UI와 결과 처리
  `BiometricManager`         기기에서 인증을 사용할 수 있는지 확인
  `PromptInfo`               제목, 설명, 허용 인증 방식 설정
  `AuthenticationCallback`   성공, 실패, 오류 콜백
  `CryptoObject`             인증 결과를 암호화 작업 객체와 연결

### 인증 수단 구분

`BiometricManager.Authenticators`에서 허용할 인증 수준을 지정한다.

-   `BIOMETRIC_STRONG`: Class 3 수준의 강한 생체 인증
-   `BIOMETRIC_WEAK`: Class 2 이상 생체 인증
-   `DEVICE_CREDENTIAL`: PIN, 패턴, 비밀번호 등 기기 잠금 자격 증명

예를 들어 강한 생체 인증만 허용하려면 다음과 같이 지정한다.

``` kotlin
val authenticators = BiometricManager.Authenticators.BIOMETRIC_STRONG
```

생체 인증과 기기 잠금 자격 증명을 함께 허용할 수도 있다.

``` kotlin
val authenticators =
    BiometricManager.Authenticators.BIOMETRIC_STRONG or
        BiometricManager.Authenticators.DEVICE_CREDENTIAL
```

단, `DEVICE_CREDENTIAL`과 생체 인증 조합은 Android 버전 및 프롬프트
구성에 따라 제약이 있으므로 대상 API에서 공식 문서를 확인해야 한다.

------------------------------------------------------------------------

## 3. 권한 및 의존성 설정

AndroidX Biometric 라이브러리를 사용하면 API 버전 차이를 줄이고 일관된
인터페이스로 인증을 구현할 수 있다.

### Gradle

``` kotlin
dependencies {
    implementation("androidx.biometric:biometric:<latest-version>")
}
```

실제 프로젝트에서는 AndroidX 공식 릴리스 정보를 확인해 버전을 고정한다.

### Manifest

일반적인 `BiometricPrompt` 사용에는 별도의 지문 센서 권한을 직접
선언하지 않는다. 과거의 `USE_FINGERPRINT` 권한을 새 구현에 추가하는
방식은 피한다.

``` xml
<manifest>
    <application>
        <!-- 앱 구성 -->
    </application>
</manifest>
```

### 구현 전 확인 사항

-   앱의 `minSdk`와 `targetSdk` 확인
-   AndroidX Biometric 버전 확인
-   지원할 인증 수단 결정
-   기기 잠금 자격 증명을 대체 수단으로 허용할지 결정
-   인증 불가 상황에서 사용할 UX 정의

------------------------------------------------------------------------

## 4. BiometricPrompt 기본 구현

`BiometricPrompt`는 `FragmentActivity` 또는 `Fragment`의 생명주기와
연결해 생성한다. Compose를 사용하는 경우에도 Activity 또는 Fragment
계층에서 프롬프트를 구성하고 UI 상태를 전달하는 구조가 관리하기 쉽다.

``` kotlin
class BiometricAuthenticator(
    private val activity: FragmentActivity,
    private val onResult: (BiometricResult) -> Unit,
) {
    private val prompt by lazy {
        BiometricPrompt(
            activity,
            ContextCompat.getMainExecutor(activity),
            object : BiometricPrompt.AuthenticationCallback() {
                override fun onAuthenticationSucceeded(
                    result: BiometricPrompt.AuthenticationResult
                ) {
                    onResult(BiometricResult.Success)
                }

                override fun onAuthenticationFailed() {
                    onResult(BiometricResult.Failed)
                }

                override fun onAuthenticationError(
                    errorCode: Int,
                    errString: CharSequence
                ) {
                    onResult(
                        BiometricResult.Error(
                            code = errorCode,
                            message = errString.toString()
                        )
                    )
                }
            }
        )
    }

    fun authenticate() {
        val promptInfo = BiometricPrompt.PromptInfo.Builder()
            .setTitle("본인 인증")
            .setSubtitle("생체 인증으로 앱 잠금을 해제합니다.")
            .setAllowedAuthenticators(
                BiometricManager.Authenticators.BIOMETRIC_STRONG
            )
            .setNegativeButtonText("취소")
            .build()

        prompt.authenticate(promptInfo)
    }
}

sealed interface BiometricResult {
    data object Success : BiometricResult
    data object Failed : BiometricResult
    data class Error(val code: Int, val message: String) : BiometricResult
}
```

### 구현 시 주의

-   인증 UI를 직접 흉내 내지 말고 시스템 프롬프트를 사용한다.
-   `authenticate()`를 재구성 때마다 호출하지 않는다.
-   사용자가 취소하거나 인증에 실패하면 잠금 상태를 유지한다.
-   인증 성공 콜백에서만 잠금 해제 상태로 전환한다.

`onAuthenticationFailed()`는 생체 정보가 일치하지 않은 시도에 대해
호출되며, 프롬프트가 계속 표시될 수 있다. 반면
`onAuthenticationError()`는 취소, 잠금, 하드웨어 오류 등으로 현재 인증
흐름이 종료되는 경우에 호출된다.

------------------------------------------------------------------------

## 5. 인증 가능 여부와 기기 상태 확인

인증 프롬프트를 띄우기 전에 `BiometricManager.canAuthenticate()`로 사용
가능 여부를 확인한다.

``` kotlin
fun checkBiometricAvailability(
    context: Context,
): Int {
    val biometricManager = BiometricManager.from(context)

    return biometricManager.canAuthenticate(
        BiometricManager.Authenticators.BIOMETRIC_STRONG
    )
}
```

주요 결과 코드는 다음과 같다.

  --------------------------------------------------------------------------------------------
  결과                                         의미                    앱 처리
  -------------------------------------------- ----------------------- -----------------------
  `BIOMETRIC_SUCCESS`                          사용 가능               인증 진행

  `BIOMETRIC_ERROR_NO_HARDWARE`                센서 없음               대체 인증 안내

  `BIOMETRIC_ERROR_HW_UNAVAILABLE`             센서 일시 사용 불가     재시도 안내

  `BIOMETRIC_ERROR_NONE_ENROLLED`              등록된 생체 정보 없음   설정 화면 안내

  `BIOMETRIC_ERROR_SECURITY_UPDATE_REQUIRED`   보안 업데이트 필요      업데이트 안내

  `BIOMETRIC_ERROR_UNSUPPORTED`                조합 미지원             인증 방식 변경

  `BIOMETRIC_STATUS_UNKNOWN`                   상태 확인 불가          안전한 대체 흐름
  --------------------------------------------------------------------------------------------

``` kotlin
when (checkBiometricAvailability(context)) {
    BiometricManager.BIOMETRIC_SUCCESS -> {
        // 생체 인증 가능
    }

    BiometricManager.BIOMETRIC_ERROR_NONE_ENROLLED -> {
        // 생체 정보 등록 안내
    }

    BiometricManager.BIOMETRIC_ERROR_NO_HARDWARE -> {
        // 생체 인증 미지원 안내
    }

    else -> {
        // 일시적 오류 또는 기타 상태 처리
    }
}
```

기기에서 생체 인증을 사용할 수 없다고 해서 앱 잠금 자체를 자동으로
해제하면 안 된다. PIN 등 별도 앱 인증 수단을 제공하거나 사용자가 설정한
정책에 따라 접근을 제한해야 한다.

------------------------------------------------------------------------

## 6. 인증 결과와 오류 처리

`AuthenticationCallback`에서 성공, 실패, 오류를 구분해야 한다.

### 주요 오류 코드

  ------------------------------------------------------------------------------
  오류                           의미                    권장 처리
  ------------------------------ ----------------------- -----------------------
  `ERROR_USER_CANCELED`          사용자가 취소           잠금 유지

  `ERROR_NEGATIVE_BUTTON`        취소 버튼 선택          잠금 유지

  `ERROR_LOCKOUT`                인증 시도 제한          잠시 대기 안내

  `ERROR_LOCKOUT_PERMANENT`      생체 인증 영구 잠금     기기 자격 증명 등 안내

  `ERROR_HW_UNAVAILABLE`         하드웨어 사용 불가      재시도 안내

  `ERROR_NO_BIOMETRICS`          등록된 생체 정보 없음   설정 안내

  `ERROR_NO_DEVICE_CREDENTIAL`   기기 잠금 수단 없음     설정 안내

  `ERROR_TIMEOUT`                인증 시간 초과          필요 시 재시도
  ------------------------------------------------------------------------------

오류 메시지는 시스템이 전달한 원문을 그대로 노출하기보다 사용자 행동에
맞게 정리하는 것이 좋다.

``` kotlin
fun mapBiometricError(errorCode: Int): String =
    when (errorCode) {
        BiometricPrompt.ERROR_LOCKOUT ->
            "인증 시도 횟수를 초과했습니다. 잠시 후 다시 시도해 주세요."

        BiometricPrompt.ERROR_LOCKOUT_PERMANENT ->
            "생체 인증이 잠겼습니다. 기기 잠금 방식으로 확인해 주세요."

        BiometricPrompt.ERROR_USER_CANCELED,
        BiometricPrompt.ERROR_NEGATIVE_BUTTON ->
            "인증이 취소되었습니다."

        BiometricPrompt.ERROR_HW_UNAVAILABLE ->
            "생체 인증을 일시적으로 사용할 수 없습니다."

        else -> "인증을 완료하지 못했습니다. 다시 시도해 주세요."
    }
```

취소와 오류를 구분해 분석 로그를 남기되, 생체 정보나 민감한 인증
데이터를 로그에 기록해서는 안 된다.

------------------------------------------------------------------------

## 7. Android Keystore의 역할

Android Keystore는 암호화 키를 앱 프로세스 외부의 시스템 보안 영역에서
관리하도록 지원한다. 키 자료를 앱 코드에서 직접 읽지 못하게 하고, 키
사용 조건을 설정할 수 있다.

### 주요 목적

-   암호화 키 생성 및 보관
-   키 자료의 추출 방지
-   키 사용 목적 제한
-   사용자 인증이 필요한 키 설정
-   지원 기기에서 하드웨어 보안 영역 활용

Keystore를 사용한다고 모든 기기에서 키가 반드시 StrongBox 또는 TEE에
저장되는 것은 아니다. 실제 보안 수준은 기기 하드웨어와 Android 구현에
따라 달라진다.

### 앱 잠금과 Keystore

단순 앱 잠금은 `BiometricPrompt` 인증 성공을 앱 상태에 반영하는 것으로
구현할 수 있다. 하지만 앱 내부의 민감한 데이터를 보호하려면 Keystore
키를 사용해 암호화하고, 복호화 시 인증을 요구하도록 설계할 수 있다.

``` text
민감 데이터
   |
   v
Keystore 키로 암호화
   |
   v
암호문 저장

복호화 요청
   |
   v
BiometricPrompt + CryptoObject
   |
   v
인증된 키 사용
```

------------------------------------------------------------------------

## 8. 키 생성과 생체 인증 연결

`KeyGenParameterSpec`으로 키의 목적과 사용자 인증 요구 조건을 설정한다.

아래 예시는 AES 키를 생성하고 생체 인증이 필요한 사용 조건을 지정하는
개념 예제다. 인증 무효화 정책과 허용 인증 방식은 제품 보안 요구사항에
맞게 선택해야 한다.

``` kotlin
fun createBiometricKey(alias: String) {
    val keyGenerator = KeyGenerator.getInstance(
        KeyProperties.KEY_ALGORITHM_AES,
        "AndroidKeyStore"
    )

    val spec = KeyGenParameterSpec.Builder(
        alias,
        KeyProperties.PURPOSE_ENCRYPT or
            KeyProperties.PURPOSE_DECRYPT
    )
        .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
        .setUserAuthenticationRequired(true)
        .setInvalidatedByBiometricEnrollment(true)
        .build()

    keyGenerator.init(spec)
    keyGenerator.generateKey()
}
```

### 설정 항목

  ---------------------------------------------------------------------------------
  설정                                          설명
  --------------------------------------------- -----------------------------------
  `PURPOSE_ENCRYPT`                             암호화 허용

  `PURPOSE_DECRYPT`                             복호화 허용

  `BLOCK_MODE_GCM`                              인증된 암호화 모드

  `ENCRYPTION_PADDING_NONE`                     GCM에서 사용하는 패딩 설정

  `setUserAuthenticationRequired(true)`         키 사용에 사용자 인증 요구

  `setInvalidatedByBiometricEnrollment(true)`   생체 등록 변경 시 키 무효화 정책
  ---------------------------------------------------------------------------------

Android 버전에 따라 인증 유효 시간 설정 API가 달라질 수 있다.
`setUserAuthenticationParameters()`는 API 30 이상에서 사용할 수 있으며,
구버전 호환이 필요하면 별도 분기와 지원 정책을 설계해야 한다.

생체 등록 변경 시 키 무효화를 적용하면 새 지문이나 얼굴이 등록된 뒤 기존
키를 사용할 수 없게 될 수 있다. 이 동작은 민감 데이터 복구 정책과 함께
설계해야 한다.

------------------------------------------------------------------------

## 9. CryptoObject를 이용한 암호화 작업

`CryptoObject`는 `Cipher`, `Signature`, `Mac` 등의 암호화 객체를 생체
인증 흐름에 연결한다. 단순히 인증 UI에서 성공했다고 판단하는 것보다 실제
암호화 작업을 인증된 키 사용에 결합할 수 있다는 장점이 있다.

``` kotlin
fun createDecryptCipher(
    secretKey: SecretKey,
    iv: ByteArray,
): Cipher {
    return Cipher.getInstance("AES/GCM/NoPadding").apply {
        init(
            Cipher.DECRYPT_MODE,
            secretKey,
            GCMParameterSpec(128, iv)
        )
    }
}
```

인증 호출 시 `CryptoObject`를 전달한다.

``` kotlin
val cipher = createDecryptCipher(secretKey, iv)

biometricPrompt.authenticate(
    promptInfo,
    BiometricPrompt.CryptoObject(cipher)
)
```

성공 콜백에서 인증 결과에 포함된 `CryptoObject`의 `Cipher`를 사용한다.

``` kotlin
override fun onAuthenticationSucceeded(
    result: BiometricPrompt.AuthenticationResult
) {
    val authenticatedCipher = result.cryptoObject?.cipher
        ?: return

    val plaintext = authenticatedCipher.doFinal(ciphertext)
    // 복호화된 데이터를 필요한 범위에서만 사용
}
```

### AES-GCM 저장 시 유의점

암호문과 함께 IV를 저장해야 복호화할 수 있다. IV는 비밀 값은 아니지만
동일 키로 재사용하면 안 된다. 암호문, IV, 포맷 버전 등을 하나의 저장
구조로 관리하고 무결성 검증 실패를 정상적인 복호화 실패로 처리한다.

`CryptoObject`를 전달하지 않은 일반 인증과 암호화 작업에 결합된 인증은
보안 의미가 다르다. 민감 데이터 보호가 목적이라면 단순 성공 콜백만으로
키 접근을 허용하지 않는다.

------------------------------------------------------------------------

## 10. 앱 잠금 상태 모델 설계

앱 잠금 상태는 여러 화면에서 개별 Boolean으로 관리하기보다 단일 상태
모델로 관리하는 것이 좋다.

``` kotlin
sealed interface AppLockState {
    data object Unlocked : AppLockState
    data object Locked : AppLockState
    data object Authenticating : AppLockState
    data class Error(val message: String) : AppLockState
}
```

### 상태 전이

``` text
Unlocked
   |
   | 백그라운드 진입 / 잠금 조건 충족
   v
Locked
   |
   | 인증 시작
   v
Authenticating
   |
   +---- 성공 ----> Unlocked
   |
   +---- 실패 ----> Locked
   |
   +---- 오류 ----> Locked 또는 Error
```

### 상태 저장 위치

  데이터                   권장 위치
  ------------------------ -----------------------------------------
  현재 잠금 상태           앱 수준 상태 관리자
  잠금 설정 여부           DataStore
  마지막 백그라운드 시각   프로세스 메모리 또는 필요한 경우 저장소
  인증 진행 여부           UI/앱 상태
  암호화 키                Android Keystore
  암호문과 IV              암호화된 앱 저장소

`isLocked` 같은 값만 영구 저장하는 방식은 앱 강제 종료나 프로세스 재생성
시 실제 시간 경과를 반영하지 못할 수 있다. 잠금 정책의 기준 시각과 앱
생명주기를 함께 고려해야 한다.

------------------------------------------------------------------------

## 11. 잠금 타이밍과 백그라운드 전환

앱 잠금에서 가장 중요한 정책 중 하나는 언제 잠글지 결정하는 것이다.

대표적인 정책은 다음과 같다.

  -----------------------------------------------------------------------
  정책                    동작                    특징
  ----------------------- ----------------------- -----------------------
  즉시 잠금               백그라운드 진입 즉시    보안 우선
                          잠금                    

  지연 잠금               일정 시간 후 잠금       사용 편의성

  복귀 시 잠금            백그라운드 체류 시간이  일반적인 앱에 적합
                          기준 초과 시 잠금       

  화면 종료 시 잠금       특정 화면을 벗어날 때   민감 화면 보호에 적합
                          잠금                    
  -----------------------------------------------------------------------

### 시간 계산

앱이 백그라운드로 이동한 시각을 기록하고 복귀 시 경과 시간을 계산한다.

``` kotlin
class AppLockPolicy(
    private val timeoutMillis: Long,
) {
    private var backgroundAt: Long? = null

    fun onBackground() {
        backgroundAt = SystemClock.elapsedRealtime()
    }

    fun shouldLockOnForeground(): Boolean {
        val start = backgroundAt ?: return false
        val elapsed = SystemClock.elapsedRealtime() - start

        backgroundAt = null
        return elapsed >= timeoutMillis
    }
}
```

`SystemClock.elapsedRealtime()`은 기기 재부팅 이후 경과 시간을 기준으로
하며 절전 상태의 시간도 포함한다. 같은 프로세스 내 시간 간격 계산에
적합하다. 프로세스 종료를 넘어 기준을 유지해야 한다면 벽시계 시각을
저장하되, 사용자가 시간을 변경할 수 있다는 점을 고려해 보안 정책을
보완해야 한다.

### 잠금 타이밍 예시

``` kotlin
private const val LOCK_TIMEOUT = 30_000L
```

-   앱을 다른 앱으로 전환
-   30초 이내 복귀: 잠금 유지 정책에 따라 기존 화면 표시
-   30초 이상 경과 후 복귀: 잠금 화면 표시
-   인증 성공: 원래 화면으로 복귀

`onPause()`만으로 앱이 백그라운드에 진입했다고 단정하면 안 된다. 권한
다이얼로그, 시스템 프롬프트, 멀티 윈도우 등에서도 생명주기 콜백이 발생할
수 있다. 앱 전체의 포그라운드 상태는 `ProcessLifecycleOwner` 등을 활용해
관리하고, 인증 프롬프트 표시 중 발생하는 생명주기 변화는 별도로
고려한다.

------------------------------------------------------------------------

## 12. 프로세스 재생성 및 화면 복귀 처리

앱이 백그라운드에서 종료되거나 프로세스가 재생성될 수 있으므로 메모리
상태만으로 잠금 정책을 유지하면 안 된다.

### 고려할 상황

-   OS가 백그라운드 프로세스를 종료
-   사용자가 앱을 다시 실행
-   기기 재부팅
-   앱 업데이트
-   생체 정보 등록 변경
-   기기 잠금 방식 변경

### 권장 처리

1.  앱 시작 시 잠금 설정을 확인한다.
2.  마지막 백그라운드 시각을 사용할 수 있는지 확인한다.
3.  저장된 시각이 유효하지 않거나 재부팅 등으로 신뢰할 수 없다면
    보수적으로 잠근다.
4.  잠금 상태에서는 보호 화면을 먼저 표시한다.
5.  인증 성공 전에는 민감 화면의 데이터 로딩이나 노출을 제한한다.

최근 화면의 스냅샷이 앱 전환 화면에 노출될 수 있으므로 민감 화면에서는
`FLAG_SECURE` 적용을 검토한다. 단, 스크린샷 차단은 기기 및 OS 정책에
따른 제한이 있으며 모든 캡처 경로를 완벽하게 통제하는 수단은 아니다.

``` kotlin
window.addFlags(WindowManager.LayoutParams.FLAG_SECURE)

// 보호가 필요 없는 화면으로 이동할 때 정책에 따라 해제
window.clearFlags(WindowManager.LayoutParams.FLAG_SECURE)
```

잠금 화면을 보여주기 전에 민감 정보가 잠깐 노출되는 순간이 없도록 앱
시작 및 복귀 렌더링 순서를 설계한다.

------------------------------------------------------------------------

## 13. Compose와 ViewModel 연동

Compose 화면은 잠금 상태를 관찰하고 상태에 맞는 UI를 표시한다. 실제 생체
인증 호출은 Activity 계층의 인증 도우미에서 수행하고 결과를 ViewModel
또는 앱 수준 상태 관리자에 전달할 수 있다.

``` kotlin
@Composable
fun AppLockRoute(
    state: AppLockState,
    onAuthenticate: () -> Unit,
) {
    when (state) {
        AppLockState.Unlocked -> {
            // 보호된 앱 콘텐츠
        }

        AppLockState.Locked -> {
            LockScreen(onUnlockClick = onAuthenticate)
        }

        AppLockState.Authenticating -> {
            LockScreen(isLoading = true)
        }

        is AppLockState.Error -> {
            LockScreen(
                message = state.message,
                onUnlockClick = onAuthenticate
            )
        }
    }
}
```

### 잠금 화면 예시

``` kotlin
@Composable
fun LockScreen(
    isLoading: Boolean = false,
    message: String? = null,
    onUnlockClick: () -> Unit = {},
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {
        Icon(
            imageVector = Icons.Default.Lock,
            contentDescription = null
        )

        Text("앱이 잠겨 있습니다.")

        message?.let { Text(it) }

        Button(
            onClick = onUnlockClick,
            enabled = !isLoading
        ) {
            Text(if (isLoading) "인증 중..." else "생체 인증으로 잠금 해제")
        }
    }
}
```

### 중복 호출 방지

Compose의 재구성은 여러 번 발생할 수 있다. 다음과 같이 컴포저블 본문에서
직접 `authenticate()`를 호출하지 않는다.

``` kotlin
// 잘못된 예: 재구성 때마다 인증 프롬프트가 호출될 수 있음
@Composable
fun LockScreen() {
    // biometricAuthenticator.authenticate() 호출 금지
}
```

인증 요청은 사용자 이벤트나 명확한 일회성 이벤트를 통해 실행한다. 인증
프롬프트는 Activity/Fragment 생명주기에 연결되므로 ViewModel이 Activity
참조를 보관하지 않도록 한다.

------------------------------------------------------------------------

## 14. 보안 설계와 흔한 실수

### 보안 체크리스트

-   생체 정보 원본을 앱에서 수집하거나 저장하지 않는다.
-   인증 결과를 앱 내부의 신뢰할 수 있는 시스템 콜백으로만 처리한다.
-   민감 데이터는 필요에 따라 Keystore 기반 암호화로 보호한다.
-   인증 실패, 취소, 오류에서는 기본적으로 잠금 상태를 유지한다.
-   인증 성공 상태를 무기한 유지하지 않는다.
-   민감 화면의 앱 전환 스냅샷 노출을 방지한다.
-   디버그 로그에 토큰, 암호문 평문, 인증 관련 민감 값을 남기지 않는다.
-   키 별칭과 암호화 포맷을 버전 관리한다.

### 자주 발생하는 실수

  -----------------------------------------------------------------------
  실수                    문제                    개선
  ----------------------- ----------------------- -----------------------
  `onPause()`마다 즉시    시스템 UI에도 잠길 수   앱 수준 포그라운드 상태
  잠금                    있음                    관리

  실패 콜백에서 잠금 해제 인증 우회 가능          성공 콜백에서만 해제

  Keystore를 일반 설정    키 관리 목적 혼동       암호화 키 전용으로 사용
  저장소처럼 사용                                 

  생체 인증 성공만으로    앱 상태와 데이터 보호   민감 데이터는 암호화
  모든 데이터 보호        혼동                    적용

  인증 UI를 직접 구현     보안 및 UX 일관성 저하  시스템
                                                  `BiometricPrompt` 사용

  재구성마다 인증 호출    프롬프트 중복           이벤트 기반 호출

  키 무효화 예외 미처리   생체 등록 변경 후 접근  재등록·복구 정책 설계
                          불가                    

  앱 전환 화면 보호 누락  화면 스냅샷 노출        `FLAG_SECURE` 검토
  -----------------------------------------------------------------------

### 위협 모델을 먼저 정의

앱 잠금은 화면 접근을 제한하는 기능이지, 루팅·디버깅·악성코드·기기 탈취
등 모든 위협을 해결하지 않는다. 보호하려는 자산과 공격 시나리오를
정의하고 필요한 수준에 맞춰 Keystore, 서버 인증, 데이터 암호화를
조합한다.

------------------------------------------------------------------------

## 15. 테스트 및 디버깅

생체 인증은 실제 기기와 에뮬레이터의 환경 차이가 크므로 여러 상태를
테스트해야 한다.

### 테스트 시나리오

  시나리오                             기대 결과
  ------------------------------------ ---------------------------
  생체 정보 등록됨                     인증 프롬프트 표시
  생체 정보 미등록                     설정 안내
  인증 성공                            잠금 해제
  생체 정보 불일치                     잠금 유지, 재시도 가능
  사용자 취소                          잠금 유지
  인증 잠금                            대체 인증 또는 대기 안내
  앱 백그라운드 후 짧은 시간 내 복귀   설정한 정책 적용
  타임아웃 초과 후 복귀                잠금 화면 표시
  프로세스 종료 후 재실행              정책에 맞게 잠금
  생체 정보 추가 등록                  키 무효화 정책 확인
  기기 재부팅                          잠금 기준 및 키 사용 확인

### 테스트 팁

-   에뮬레이터의 생체 인증 시뮬레이션 기능을 활용한다.
-   실제 기기에서 지문/얼굴 등록 상태별로 확인한다.
-   `ProcessLifecycleOwner` 이벤트와 인증 프롬프트 표시 중 이벤트를
    구분해 로그를 확인한다.
-   잠금 타이밍은 테스트 가능한 Clock 인터페이스로 추상화하면 단위
    테스트가 쉬워진다.
-   Keystore 관련 테스트는 키 생성, 암호화, 인증 후 복호화, 키 무효화
    상황을 각각 검증한다.

### 시간 의존 로직 테스트

``` kotlin
fun interface ElapsedClock {
    fun now(): Long
}

class TestableLockPolicy(
    private val clock: ElapsedClock,
    private val timeoutMillis: Long,
) {
    private var backgroundAt: Long? = null

    fun onBackground() {
        backgroundAt = clock.now()
    }

    fun shouldLock(): Boolean {
        val start = backgroundAt ?: return false
        return clock.now() - start >= timeoutMillis
    }
}
```

실제 코드에서는 경계값(`timeout - 1`, `timeout`, `timeout + 1`)을
테스트하고, 복귀 시각을 초기화하는 정책도 명시적으로 검증한다.

------------------------------------------------------------------------

## 16. 통합 아키텍처와 구현 체크리스트

### 권장 아키텍처

``` text
Presentation
 ├─ AppLockRoute
 ├─ LockScreen
 └─ App Content
       |
       v
ViewModel / AppLockCoordinator
 ├─ AppLockState
 ├─ LockPolicy
 └─ Authentication Event
       |
       +----------------------+
       |                      |
       v                      v
BiometricAuthenticator    SecureDataRepository
       |                      |
       v                      v
BiometricPrompt           Android Keystore
                              |
                              v
                       Encrypted Storage
```

### 역할 분리

  구성 요소                  책임
  -------------------------- ------------------------------
  `AppLockCoordinator`       앱 잠금 상태와 이벤트 조정
  `AppLockPolicy`            잠금 타이밍 계산
  `BiometricAuthenticator`   시스템 생체 인증 요청
  `SecureDataRepository`     민감 데이터 저장 및 조회
  `KeystoreManager`          키 생성·조회·관리
  `AppLockRoute`             잠금 상태에 따른 화면 렌더링

### 구현 순서

1.  앱 잠금 대상과 위협 모델을 정의한다.
2.  즉시 잠금, 지연 잠금 등 잠금 타이밍을 결정한다.
3.  앱 전체 생명주기 관찰 지점을 정한다.
4.  `BiometricManager`로 인증 가능 여부를 확인한다.
5.  `BiometricPrompt`를 구현하고 성공/실패/취소를 분리한다.
6.  앱 잠금 상태 모델을 구성한다.
7.  Compose 화면과 인증 이벤트를 연결한다.
8.  민감 데이터 보호가 필요하면 Keystore 키를 설계한다.
9.  `CryptoObject`를 통해 암호화 작업과 인증을 연결한다.
10. 프로세스 재생성, 키 무효화, 인증 잠금 상황을 테스트한다.

### 최종 체크리스트

-   [ ] 생체 인증이 불가능한 기기의 대체 흐름이 정의되어 있는가?
-   [ ] 인증 성공 전 보호 화면이 노출되지 않는가?
-   [ ] 인증 실패와 취소 시 잠금이 유지되는가?
-   [ ] 인증 프롬프트 중 생명주기 이벤트를 올바르게 처리하는가?
-   [ ] 백그라운드 체류 시간 기준이 명확한가?
-   [ ] 프로세스 재생성 후에도 잠금 정책이 유지되는가?
-   [ ] 민감 데이터가 필요에 따라 Keystore 기반으로 암호화되는가?
-   [ ] 생체 등록 변경으로 키가 무효화될 때 복구 정책이 있는가?
-   [ ] 앱 전환 화면에서 민감 정보가 노출되지 않는가?
-   [ ] 실제 기기와 다양한 Android 버전에서 테스트했는가?

------------------------------------------------------------------------

## 참고 자료

-   Android Developers --- [Show a biometric authentication
    dialog](https://developer.android.com/identity/sign-in/biometric-auth)
-   Android Developers ---
    [BiometricPrompt](https://developer.android.com/reference/androidx/biometric/BiometricPrompt)
-   Android Developers ---
    [BiometricManager](https://developer.android.com/reference/androidx/biometric/BiometricManager)
-   Android Developers --- [Android Keystore
    system](https://developer.android.com/privacy-and-security/keystore)
-   Android Developers ---
    [KeyGenParameterSpec](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec)
-   Android Developers ---
    [ProcessLifecycleOwner](https://developer.android.com/reference/androidx/lifecycle/ProcessLifecycleOwner)

> API 동작과 인증기 조합은 Android 버전 및 기기 구현에 따라 달라질 수
> 있다. 실제 적용 전에는 대상 SDK와 AndroidX Biometric의 최신 공식
> 문서를 확인한다.
