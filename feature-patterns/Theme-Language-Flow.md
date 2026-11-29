# 다크모드 / 테마 전환 + 앱 내 언어 변경

## 목차

1. 개요: 왜 "테마 / 언어 변경"이 복잡한가
2. 구성 요소
3. 가장 기본적인 구현
4. 상태 설계: 진실의 원천은 어디인가
5. 다크 테마 구현: 색상 체계
6. 테마 모드 저장과 적용
7. 시스템 바 / 스플래시 / Compose 밖의 요소
8. 앱 내 언어 변경: Per-app Language
9. 언어 변경 준비: 설정 파일과 빌드 옵션
10. 문자열과 포맷: 언어를 바꾼 뒤에도 올바르게 보이게
11. 언어 외에 함께 반영할 곳
12. MVI에서의 상태 관리
13. 설정 화면 UI
14. 테스트
15. 흔한 실수
16. 전체 예제 (복붙용)

<br>

# 1. 개요: 왜 "테마 / 언어 변경"이 복잡한가

둘 다 설정 화면의 라디오 버튼 몇 개로 보이지만, 값 하나가 앱 전체의 모든 화면, 리소스, 시스템 UI에 걸쳐 반영되어야 한다.

테마에서 생기는 문제는 대략 이렇다.

1. 앱이 저장한 선택(시스템 / 라이트 / 다크)과 기기의 시스템 설정이 따로 존재한다.
2. 앱을 켠 첫 프레임에서 저장된 값을 읽기 전에 그리면 화면이 깜빡인다.
3. 상태 표시줄 아이콘, 스플래시, XML 리소스, WebView처럼 Compose 바깥의 요소는 앱의 선택을 모른다.

언어에서 생기는 문제는 더 까다롭다.

1. 기기 언어와 앱 언어를 다르게 쓰려면 안드로이드가 제공하는 방식(Per-app Language)을 써야 한다. 예전의 `Locale.setDefault` + `attachBaseContext` 방식은 한계가 많다.
2. Android 13 이상은 사용자가 **시스템 설정**에서도 앱 언어를 바꿀 수 있어서, 앱 안의 값과 어긋날 수 있다.
3. 언어를 바꾸면 Activity가 재생성되고, 화면에 캐시된 문자열은 이전 언어로 남는다.

해결 원칙은 세 가지다.

- **설정의 진실의 원천은 하나**다. 테마는 앱의 DataStore, 언어는 플랫폼(`AppCompatDelegate` / `LocaleManager`)이다. 플랫폼이 이미 가지고 있는 값은 복사하지 않고 읽는다.
- 화면에는 **해석된 값**(`darkTheme`, 현재 로캘)만 내려보내고, 문자열은 UI 시점에 해석한다.
- 첫 프레임 전에 저장된 값을 읽거나, 읽을 때까지 스플래시를 유지한다.

데이터 흐름은 다음과 같다.

```text
[테마]  설정 화면 -> Intent -> ThemeRepository(DataStore) -> Flow -> MainActivity -> AppTheme(darkTheme)
[언어]  설정 화면 -> Intent -> AppCompatDelegate.setApplicationLocales() -> Activity 재생성 -> 새 언어로 다시 그림
                                       ^
                      시스템 설정(Android 13+)에서 바꿔도 같은 경로
```

<br>

# 2. 구성 요소

| 구성 요소 | 역할 |
| --- | --- |
| `ThemeMode` | 시스템 / 라이트 / 다크 3종 선택값 |
| `ThemeRepository` | 테마 모드와 다이내믹 컬러 사용 여부를 DataStore에 저장 |
| `AppTheme` | `darkTheme` 값을 받아 `ColorScheme`을 고르는 Composable |
| `ThemeViewModel` | `MainActivity`가 읽는 현재 테마 설정 (`null` = 아직 로딩 중) |
| `AppLanguage` | 앱이 지원하는 언어 목록 (시스템 기본 포함) |
| `LanguageRepository` | `AppCompatDelegate`를 감싸서 앱 언어를 읽고 쓰는 계층 |
| `UiText` | 문자열을 ViewModel이 아니라 UI에서 해석하게 하는 래퍼 |
| `AppearanceViewModel` | 설정 화면의 테마/언어 상태와 Intent 처리 |

<br>

# 3. 가장 기본적인 구현

## 3-1. 테마

```kotlin
@Composable
fun AppTheme(content: @Composable () -> Unit) {
    val darkTheme = isSystemInDarkTheme()
    MaterialTheme(
        colorScheme = if (darkTheme) darkColorScheme() else lightColorScheme(),
        content = content,
    )
}
```

시스템 설정을 따라가는 데는 이것으로 충분하다.

## 3-2. 언어 (예전 방식)

```kotlin
fun Context.setAppLocale(language: String): Context {
    val locale = Locale(language)
    Locale.setDefault(locale)
    val config = Configuration(resources.configuration).apply { setLocale(locale) }
    return createConfigurationContext(config)
}

// 모든 Activity에서
override fun attachBaseContext(newBase: Context) {
    super.attachBaseContext(newBase.setAppLocale(savedLanguage))
}
```

동작은 하지만 곧 문제가 보인다.

- 앱 선택을 "시스템 / 라이트 / 다크"로 바꾸고 싶어도 `isSystemInDarkTheme()`은 기기 설정만 읽는다.
- 모든 Activity에 `attachBaseContext` 코드를 반복해야 하고, Application, Service, WebView에는 적용되지 않거나 초기화된다.
- Android 13의 시스템 설정(앱별 언어)과 연동되지 않는다.
- 저장과 복원, 재생성을 모두 직접 구현해야 한다.

이후 챕터는 이 기본형을 보완해 나간다.

<br>

# 4. 상태 설계: 진실의 원천은 어디인가

## 4-1. 설정마다 원천이 다르다

| 설정 | 진실의 원천 | 이유 |
| --- | --- | --- |
| 테마 모드 | 앱의 DataStore (`ThemeRepository`) | 플랫폼에 "앱별 테마" 저장소가 없다 |
| 다이내믹 컬러 사용 여부 | 앱의 DataStore | 앱 자체 옵션 |
| 앱 언어 | **플랫폼** (`AppCompatDelegate` / `LocaleManager`) | Android 13+에서는 시스템 설정에서도 바뀐다. 앱 DataStore에 따로 저장하면 서로 어긋난다 |

**플랫폼이 가진 값은 복사하지 않고 읽는다.** 언어를 앱 DataStore에도 저장해 두면 사용자가 시스템 설정에서 언어를 바꿨을 때 앱 화면은 새 언어인데 설정 화면의 선택은 이전 언어로 남는 불일치가 생긴다.

## 4-2. 모델

```kotlin
enum class ThemeMode { System, Light, Dark }

fun ThemeMode.isDark(systemDark: Boolean): Boolean = when (this) {
    ThemeMode.System -> systemDark
    ThemeMode.Light -> false
    ThemeMode.Dark -> true
}

data class ThemeSettings(
    val themeMode: ThemeMode,
    val useDynamicColor: Boolean,
)
```

```kotlin
enum class AppLanguage(val tag: String?) {
    System(null),       // 기기 언어를 따름
    Korean("ko"),
    English("en"),
    Japanese("ja");     // 지원 언어를 늘릴 때는 9장의 설정 파일과 함께 맞춘다

    companion object {
        fun fromTag(tag: String?): AppLanguage =
            entries.firstOrNull { it.tag != null && it.tag == tag } ?: System
    }
}
```

`ThemeMode.isDark()`와 `AppLanguage.fromTag()`는 외부 의존이 없는 함수라서 단위 테스트가 쉽다. (14장)

<br>

# 5. 다크 테마 구현: 색상 체계

## 5-1. ColorScheme과 다이내믹 컬러

```kotlin
@Composable
fun AppTheme(
    darkTheme: Boolean,
    dynamicColor: Boolean,
    content: @Composable () -> Unit,
) {
    val context = LocalContext.current

    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S ->
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        darkTheme -> DarkColors
        else -> LightColors
    }

    CompositionLocalProvider(
        LocalIsDarkTheme provides darkTheme,
        LocalExtendedColors provides if (darkTheme) DarkExtendedColors else LightExtendedColors,
    ) {
        MaterialTheme(
            colorScheme = colorScheme,
            typography = AppTypography,
            content = content,
        )
    }
}

val LightColors = lightColorScheme(
    primary = Color(0xFF3B5BDB),
    onPrimary = Color.White,
    // ... Material Theme Builder 등으로 생성한 값
)

val DarkColors = darkColorScheme(
    primary = Color(0xFFB8C4FF),
    onPrimary = Color(0xFF0A2A9E),
    // ...
)
```

다이내믹 컬러(Material You)는 Android 12(API 31) 이상에서만 호출할 수 있다. 버전을 확인하지 않고 호출하면 크래시가 난다. 브랜드 색을 유지해야 하는 서비스라면 기본값은 꺼두고 설정에서 켜도록 한다.

## 5-2. 앱의 다크 여부를 Compose에 알리기

앱의 선택(`Dark`)이 시스템 설정(라이트)과 다를 때 `isSystemInDarkTheme()`은 **시스템 값**을 돌려준다. 직접 그리는 이미지나 일러스트가 이 값으로 분기하면 앱의 선택과 어긋난다. `AppTheme`이 결정한 값을 `CompositionLocal`로 내려보낸다.

```kotlin
val LocalIsDarkTheme = staticCompositionLocalOf { false }

// 사용
val isDark = LocalIsDarkTheme.current
Image(painterResource(if (isDark) R.drawable.banner_dark else R.drawable.banner_light), null)
```

## 5-3. 테마에 없는 색(성공/경고 등) 확장

```kotlin
@Immutable
data class ExtendedColors(
    val success: Color,
    val onSuccess: Color,
    val warning: Color,
    val onWarning: Color,
)

val LightExtendedColors = ExtendedColors(
    success = Color(0xFF2E7D32), onSuccess = Color.White,
    warning = Color(0xFFB26A00), onWarning = Color.White,
)
val DarkExtendedColors = ExtendedColors(
    success = Color(0xFF81C784), onSuccess = Color(0xFF00390A),
    warning = Color(0xFFFFB74D), onWarning = Color(0xFF452B00),
)

val LocalExtendedColors = staticCompositionLocalOf { LightExtendedColors }

val MaterialTheme.extendedColors: ExtendedColors
    @Composable get() = LocalExtendedColors.current
```

## 5-4. 다크 테마 색 설계 원칙

| 원칙 | 이유 |
| --- | --- |
| `Color.White` / `Color.Black`을 직접 쓰지 않고 `MaterialTheme.colorScheme` 토큰을 쓴다 | 테마가 바뀌면 자동으로 따라온다 |
| 배경은 순수 검정이 아니라 어두운 회색 계열 | 눈부심과 번짐을 줄이고 표면 단계(surface container)를 표현할 수 있다 |
| 다크의 primary는 라이트보다 채도를 낮추고 밝게 | 어두운 배경에서 너무 강하게 튀지 않는다 |
| 텍스트와 배경의 대비를 확인 (일반 텍스트 4.5:1 이상) | 다크에서 회색 텍스트가 흐려지기 쉽다 |
| 그림자 대신 표면의 톤으로 높이를 표현 | M3는 다크에서 높은 표면일수록 밝아지는 톤 방식을 쓴다 |
| 흰 배경이 박힌 이미지는 투명 배경으로 교체하거나 다크용 에셋을 따로 둔다 | 다크에서 흰 사각형이 떠 보인다 |

<br>

# 6. 테마 모드 저장과 적용

## 6-1. 저장소

```kotlin
interface ThemeRepository {
    val themeMode: Flow<ThemeMode>
    val useDynamicColor: Flow<Boolean>
    suspend fun setThemeMode(mode: ThemeMode)
    suspend fun setUseDynamicColor(enabled: Boolean)
}

@Singleton
class DataStoreThemeRepository @Inject constructor(
    @Named("theme") private val dataStore: DataStore<Preferences>,
) : ThemeRepository {

    override val themeMode: Flow<ThemeMode> = dataStore.data.map { prefs ->
        ThemeMode.entries.firstOrNull { it.name == prefs[KEY_MODE] } ?: ThemeMode.System
    }

    override val useDynamicColor: Flow<Boolean> = dataStore.data.map { it[KEY_DYNAMIC] ?: false }

    override suspend fun setThemeMode(mode: ThemeMode) {
        dataStore.edit { it[KEY_MODE] = mode.name }
    }

    override suspend fun setUseDynamicColor(enabled: Boolean) {
        dataStore.edit { it[KEY_DYNAMIC] = enabled }
    }

    private companion object {
        val KEY_MODE = stringPreferencesKey("theme_mode")
        val KEY_DYNAMIC = booleanPreferencesKey("use_dynamic_color")
    }
}
```

알 수 없는 값이 저장되어 있어도(버전 변경 등) `System`으로 안전하게 되돌아간다.

## 6-2. 첫 프레임 깜빡임 막기

앱을 켠 직후에는 저장된 값을 아직 읽지 못했다. 이 상태에서 시스템 테마로 한 번 그린 뒤 저장된 값(예: 다크)으로 다시 그리면 화면이 번쩍인다. 값이 `null`인 동안은 스플래시를 유지하고 아무것도 그리지 않는다.

```kotlin
@HiltViewModel
class ThemeViewModel @Inject constructor(
    repository: ThemeRepository,
) : ViewModel() {

    // null = 아직 저장소를 읽는 중
    val state: StateFlow<ThemeSettings?> = combine(
        repository.themeMode,
        repository.useDynamicColor,
    ) { mode, dynamic -> ThemeSettings(mode, dynamic) }
        .stateIn(viewModelScope, SharingStarted.Eagerly, null)
}
```

## 6-3. MainActivity

```kotlin
@AndroidEntryPoint
class MainActivity : AppCompatActivity() {   // 언어 변경(Android 13 미만)을 위해 AppCompatActivity (8장)

    private val themeViewModel: ThemeViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        val splash = installSplashScreen()
        super.onCreate(savedInstanceState)

        splash.setKeepOnScreenCondition { themeViewModel.state.value == null }

        setContent {
            val settings by themeViewModel.state.collectAsStateWithLifecycle()

            settings?.let { theme ->
                val darkTheme = theme.themeMode.isDark(isSystemInDarkTheme())

                // 상태 표시줄 / 내비게이션 바 아이콘 색을 앱의 선택에 맞춘다
                DisposableEffect(darkTheme) {
                    enableEdgeToEdge(
                        statusBarStyle = SystemBarStyle.auto(
                            lightScrim = android.graphics.Color.TRANSPARENT,
                            darkScrim = android.graphics.Color.TRANSPARENT,
                        ) { darkTheme },
                        navigationBarStyle = SystemBarStyle.auto(
                            lightScrim = LIGHT_SCRIM,
                            darkScrim = DARK_SCRIM,
                        ) { darkTheme },
                    )
                    onDispose {}
                }

                AppTheme(darkTheme = darkTheme, dynamicColor = theme.useDynamicColor) {
                    AppRoot()
                }
            }
        }
    }

    private companion object {
        val LIGHT_SCRIM = android.graphics.Color.argb(0xE6, 0xFF, 0xFF, 0xFF)
        val DARK_SCRIM = android.graphics.Color.argb(0x80, 0x1B, 0x1B, 0x16)
    }
}
```

`enableEdgeToEdge`는 `androidx.activity:activity-ktx` 1.8 이상의 확장 함수다. `DisposableEffect(darkTheme)`로 감싸서 테마가 바뀔 때마다 시스템 바 스타일을 다시 적용한다.

## 6-4. 전환 시의 동작

테마 모드를 바꾸면 DataStore 값이 바뀌고 → `ThemeViewModel.state`가 갱신되고 → `AppTheme`이 새 `ColorScheme`으로 다시 그린다. **Activity 재생성 없이 즉시** 바뀐다. 시스템 모드일 때 기기의 다크 모드를 켜고 끄면 `isSystemInDarkTheme()`이 바뀌므로 앱도 따라서 바뀐다.

<br>

# 7. 시스템 바 / 스플래시 / Compose 밖의 요소

## 7-1. Compose 상태 방식의 한계

6장의 방식은 Compose 안에서만 앱의 선택을 알고 있다. 다음 요소는 **시스템 설정(`uiMode`)** 기준으로 리소스를 고르기 때문에 앱의 선택을 모른다.

| 요소 | 상황 |
| --- | --- |
| `values-night`, `drawable-night` 리소스 | 앱이 다크를 골라도 시스템이 라이트면 라이트 리소스가 쓰인다 |
| 스플래시 화면 / `windowBackground` | XML 테마를 따르므로 시스템 설정과 다르면 한 번 어긋난 색이 보인다 |
| XML 뷰, WebView, 일부 시스템 다이얼로그 | 앱의 Compose 테마와 무관 |

## 7-2. AppCompatDelegate 방식

앱의 선택을 **Activity의 `uiMode`에 반영**하는 방식이다. XML 리소스, 스플래시, 뷰, WebView가 모두 같은 설정을 따른다.

```kotlin
fun ThemeMode.toNightMode(): Int = when (this) {
    ThemeMode.System -> AppCompatDelegate.MODE_NIGHT_FOLLOW_SYSTEM
    ThemeMode.Light -> AppCompatDelegate.MODE_NIGHT_NO
    ThemeMode.Dark -> AppCompatDelegate.MODE_NIGHT_YES
}
```

```kotlin
@HiltAndroidApp
class App : Application() {

    @Inject lateinit var themeRepository: ThemeRepository

    override fun onCreate() {
        super.onCreate()
        // 첫 Activity가 만들어지기 전에 적용해야 깜빡임이 없다.
        // 디스크를 한 번 읽는 짧은 블로킹이라 허용하되, 부담되면 SharedPreferences에 사본을 두고 읽는다.
        val mode = runBlocking { themeRepository.themeMode.first() }
        AppCompatDelegate.setDefaultNightMode(mode.toNightMode())
    }
}
```

설정에서 모드를 바꿀 때는 저장한 뒤 같은 함수를 호출한다. 모드가 바뀌면 AppCompat이 Activity를 재생성한다.

```kotlin
is AppearanceIntent.SelectTheme -> viewModelScope.launch {
    themeRepository.setThemeMode(intent.mode)
    AppCompatDelegate.setDefaultNightMode(intent.mode.toNightMode())
}
```

이 방식에서는 Compose가 이미 앱의 선택이 반영된 `uiMode`를 받으므로 `AppTheme(darkTheme = isSystemInDarkTheme(), ...)`로 충분하다. `isSystemInDarkTheme()`이 곧 앱의 선택이고, `enableEdgeToEdge()`의 기본 감지도 그대로 맞는다.

## 7-3. 어떤 방식을 쓸 것인가

| 항목 | Compose 상태 방식 (6장) | AppCompatDelegate 방식 (7-2) |
| --- | --- | --- |
| 전환 | 즉시 (Activity 재생성 없음) | Activity 재생성 (화면이 한 번 깜빡임) |
| `-night` 리소스 / XML / WebView | 앱의 선택을 따르지 않음 | 앱의 선택을 따름 |
| 스플래시 / `windowBackground` | 시스템 설정 기준 (어긋날 수 있음) | 앱의 선택과 일치 |
| `isSystemInDarkTheme()` | 시스템 값 (앱 선택은 `LocalIsDarkTheme`로) | 앱의 선택 |
| 시작 시 적용 | 저장소 로딩 동안 스플래시 대기 | `Application.onCreate`에서 동기 적용 |

- 순수 Compose이고 아이콘/일러스트가 벡터라서 색상 토큰으로 처리된다면 → **Compose 상태 방식**
- `-night` 리소스, XML 뷰, WebView가 섞여 있거나 스플래시의 색 일치가 중요하다면 → **AppCompatDelegate 방식**

한 앱에서 두 방식을 섞지 않는다. 섞으면 어느 쪽이 최종 결정권자인지 알 수 없게 된다.

## 7-4. WebView

WebView의 다크 모드는 별도 설정이 필요하다. AndroidX WebKit의 알고리즘 다크닝 설정을 쓰거나, 페이지가 `prefers-color-scheme`를 지원한다면 WebView에 앱의 다크 여부가 전달되어야 한다. 사용 중인 WebKit 버전의 문서에서 지원 여부를 확인한다.

<br>

# 8. 앱 내 언어 변경: Per-app Language

## 8-1. 권장 API

```kotlin
// 언어 설정
AppCompatDelegate.setApplicationLocales(LocaleListCompat.forLanguageTags("ko"))

// 시스템 기본으로 되돌리기
AppCompatDelegate.setApplicationLocales(LocaleListCompat.getEmptyLocaleList())

// 현재 설정 읽기 (비어 있으면 시스템 기본)
val locales = AppCompatDelegate.getApplicationLocales()
```

`AppCompatDelegate.setApplicationLocales()`는 `androidx.appcompat:appcompat` 1.6.0 이상에서 제공된다.

| Android 버전 | 동작 |
| --- | --- |
| 13 (API 33) 이상 | 플랫폼의 `LocaleManager`로 위임. 시스템 설정의 "앱 언어"와 연동되고 시스템이 저장/복원 |
| 12 이하 | AppCompat 백포트가 처리. Activity 재생성, 저장은 아래 8-3의 설정이 필요 |

## 8-2. 12 이하에서 동작하려면 AppCompatActivity가 필요

백포트는 `AppCompatActivity`를 상속한 Activity에서만 동작한다. `ComponentActivity`를 그대로 쓰는 Compose 프로젝트라면 `AppCompatActivity`로 바꾸고 테마도 AppCompat 계열로 바꾼다.

```kotlin
class MainActivity : AppCompatActivity()
```

```xml
<!-- res/values/themes.xml -->
<style name="Theme.MyApp" parent="Theme.AppCompat.DayNight.NoActionBar" />
```

`AppCompatActivity`에 AppCompat 계열이 아닌 테마(예: `android:Theme.Material.Light.NoActionBar`)를 쓰면 실행 시 "You need to use a Theme.AppCompat theme" 예외로 크래시한다.

## 8-3. 12 이하에서 앱을 다시 켜도 언어가 유지되게

백포트는 선택한 언어를 앱을 껐다 켜면 잊어버린다. 아래 서비스를 선언하면 AppCompat이 자동으로 저장하고 복원한다.

```xml
<service
    android:name="androidx.appcompat.app.AppLocalesMetadataHolderService"
    android:enabled="false"
    android:exported="false">
    <meta-data
        android:name="autoStoreLocales"
        android:value="true" />
</service>
```

이 선언이 없으면 Android 13 이상은 정상인데 12 이하에서만 앱을 재시작할 때 언어가 초기화되는 버그가 생긴다. 13 이상 기기로만 테스트하면 놓치기 쉽다.

## 8-4. LanguageRepository

`AppCompatDelegate` 호출을 한 곳에 모은다.

```kotlin
interface LanguageRepository {
    fun current(): AppLanguage
    fun set(language: AppLanguage)
}

@Singleton
class AppCompatLanguageRepository @Inject constructor() : LanguageRepository {

    override fun current(): AppLanguage {
        val locales = AppCompatDelegate.getApplicationLocales()
        if (locales.isEmpty()) return AppLanguage.System
        return AppLanguage.fromTag(locales[0]?.language)
    }

    override fun set(language: AppLanguage) {
        val locales = language.tag
            ?.let { LocaleListCompat.forLanguageTags(it) }
            ?: LocaleListCompat.getEmptyLocaleList()
        AppCompatDelegate.setApplicationLocales(locales)
    }
}
```

`current()`는 언어 코드(`ko`, `en`)만 비교한다. 같은 언어의 지역 변형(`zh-TW` / `zh-CN`)을 구분해서 지원한다면 `AppLanguage.tag`와 비교 기준을 전체 태그(`toLanguageTag()`)로 바꾼다.

## 8-5. 언어를 바꾸면 Activity가 재생성된다

언어를 바꾸면 Activity가 재생성된다. ViewModel은 살아남으므로 상태는 유지되지만, `remember`로만 들고 있던 값(스크롤 위치, 입력 중이던 텍스트)은 사라진다. 이어져야 하는 값은 `rememberSaveable`이나 ViewModel에 둔다.

<br>

# 9. 언어 변경 준비: 설정 파일과 빌드 옵션

## 9-1. 지원 언어 선언 (localeConfig)

Android 13 이상의 시스템 설정에 "앱 언어" 항목이 나타나려면 앱이 지원하는 언어를 선언해야 한다. 두 가지 방법이 있다.

**방법 1: AGP가 리소스를 보고 자동 생성 (AGP 8.1 이상)**

```kotlin
// build.gradle.kts (app)
android {
    androidResources {
        generateLocaleConfig = true
    }
}
```

```properties
# src/main/res/resources.properties
unqualifiedResLocale=ko-KR
```

`unqualifiedResLocale`은 `res/values`(한정자 없는 기본 리소스)가 어떤 언어인지 알려준다. 한국어를 기본으로 쓰는 앱이라면 `ko-KR`이다. 나머지 언어는 `values-en`, `values-ja` 같은 폴더에서 읽는다.

**방법 2: 직접 작성**

```xml
<!-- res/xml/locales_config.xml -->
<locale-config xmlns:android="http://schemas.android.com/apk/res/android">
    <locale android:name="ko" />
    <locale android:name="en" />
    <locale android:name="ja" />
</locale-config>
```

```xml
<application android:localeConfig="@xml/locales_config" ...>
```

## 9-2. 지원 언어 목록은 세 곳이 일치해야 한다

| 위치 | 내용 |
| --- | --- |
| `res/values-xx` 폴더 | 실제 번역 문자열 |
| `localeConfig` | 시스템에 알리는 지원 언어 |
| `AppLanguage` enum | 설정 화면에 보여줄 선택지 |

하나만 빠져도 시스템 설정에는 있는데 앱에는 없거나, 선택지는 있는데 번역이 없는 상태가 된다.

## 9-3. App Bundle의 언어 분할 끄기

Play에서 App Bundle(AAB)로 배포하면 기본적으로 **사용자 기기의 언어에 해당하는 리소스만** 내려받는다. 기기 언어가 한국어인 사용자가 앱 안에서 영어를 고르면 영어 리소스가 없어서 번역이 적용되지 않는다. 앱 내 언어 변경을 지원한다면 언어 분할을 끈다.

```kotlin
// build.gradle.kts (app)
android {
    bundle {
        language {
            enableSplit = false
        }
    }
}
```

<br>

# 10. 문자열과 포맷: 언어를 바꾼 뒤에도 올바르게 보이게

## 10-1. ViewModel / 싱글톤에 문자열을 캐시하지 않는다

```kotlin
// 안티패턴
class SomeViewModel @Inject constructor(@ApplicationContext context: Context) : ViewModel() {
    val title = context.getString(R.string.home_title)   // 이 시점의 언어로 고정된다
}
```

ViewModel은 Activity 재생성에서 살아남기 때문에, 언어를 바꿔도 이전 언어의 문자열이 그대로 남는다. 또한 12 이하의 AppCompat 백포트는 Activity의 Context에 설정을 적용하므로 `applicationContext`로 읽은 문자열은 앱 언어를 따르지 않을 수 있다.

## 10-2. 해결: 문자열을 UI에서 해석한다

ViewModel과 Effect는 "어떤 문자열인지"(리소스 ID와 인자)만 들고, 실제 문자열로 바꾸는 일은 Composable에서 한다.

```kotlin
sealed interface UiText {
    data class Plain(val value: String) : UiText
    data class Resource(@StringRes val id: Int, val args: List<Any> = emptyList()) : UiText

    fun asString(context: Context): String = when (this) {
        is Plain -> value
        is Resource -> context.getString(id, *args.toTypedArray())
    }
}

@Composable
fun UiText.asString(): String = asString(LocalContext.current)
```

```kotlin
// ViewModel / Effect
sealed interface HomeEffect {
    data class ShowMessage(val message: UiText) : HomeEffect
}
send(HomeEffect.ShowMessage(UiText.Resource(R.string.error_network)))

// UI
val context = LocalContext.current
snackbarHostState.showSnackbar(effect.message.asString(context))
```

이전 문서들의 `ShowMessage(val message: String)`을 `UiText`로 바꾸면 언어 변경과도 맞는다.

## 10-3. 날짜 / 숫자 / 통화는 현재 로캘로

`Locale.getDefault()`에만 의존하면 환경에 따라 앱 언어와 어긋날 수 있다. Compose의 현재 설정에서 로캘을 읽는다.

```kotlin
@Composable
fun rememberCurrentLocale(): Locale {
    val configuration = LocalConfiguration.current
    return remember(configuration) {
        ConfigurationCompat.getLocales(configuration)[0] ?: Locale.getDefault()
    }
}

@Composable
fun formatDate(date: LocalDate): String {
    val locale = rememberCurrentLocale()
    return remember(date, locale) {
        DateTimeFormatter.ofLocalizedDate(FormatStyle.MEDIUM).withLocale(locale).format(date)
    }
}

@Composable
fun formatCurrency(amount: Double): String {
    val locale = rememberCurrentLocale()
    return remember(amount, locale) { NumberFormat.getCurrencyInstance(locale).format(amount) }
}
```

## 10-4. 복수형과 문자열 길이

- 영어는 단수/복수 문장이 다르다. 한국어에 복수형이 없더라도 `plurals`를 쓰고 Compose에서는 `pluralStringResource`로 읽는다. 번역 언어가 늘어날 때 문장 조립(`count + "개"`)을 직접 하면 깨진다.
- 번역 문자열은 언어마다 길이가 크게 다르다. 버튼이나 탭의 고정 폭, 한 줄 제한은 긴 언어에서 잘린다. 폭을 고정하지 않고 `maxLines`와 줄임표를 정한다.

## 10-5. RTL 언어를 지원한다면

아랍어, 히브리어 같은 RTL 언어를 지원하려면 매니페스트에 `android:supportsRtl="true"`를 두고, 좌우 대신 `start` / `end`를 쓴다. Compose는 현재 로캘의 레이아웃 방향을 자동으로 따른다.

<br>

# 11. 언어 외에 함께 반영할 곳

| 대상 | 문제 | 처리 |
| --- | --- | --- |
| 서버 요청 | 서버가 내려주는 문구/에러 메시지가 이전 언어 | `Accept-Language` 헤더에 현재 앱 로캘 전달 |
| 알림 채널 이름/설명 | 채널은 생성할 때의 문자열이 저장되어 있음 | 언어가 바뀌면 같은 ID로 `createNotificationChannel`을 다시 호출해 이름과 설명을 갱신 |
| 이미 표시된 알림, 위젯 | 다시 그려지기 전까지 이전 언어 | 언어 변경 시 갱신 |
| WebView | 페이지 언어는 `Accept-Language`에 의존 | 요청 헤더에 현재 로캘 전달 |
| TTS, 음성 인식 | 별도로 로캘을 지정해야 함 | 현재 앱 로캘을 전달 |
| Application / Service Context의 문자열 | 앱 언어를 따르지 않을 수 있음 | `UiText`로 UI에서 해석 |

## 11-1. Accept-Language 헤더

```kotlin
class LanguageInterceptor @Inject constructor() : Interceptor {

    override fun intercept(chain: Interceptor.Chain): Response {
        val appLocales = AppCompatDelegate.getApplicationLocales()
        val tag = if (appLocales.isEmpty()) {
            Locale.getDefault().toLanguageTag()   // 시스템 기본
        } else {
            appLocales.toLanguageTags()
        }

        return chain.proceed(
            chain.request().newBuilder()
                .header("Accept-Language", tag)
                .build()
        )
    }
}
```

요청마다 현재 값을 읽기 때문에 언어를 바꾼 직후의 요청부터 바로 반영된다.

<br>

# 12. MVI에서의 상태 관리

## 12-1. 무엇을 어디에 두는가

| 종류 | 위치 | 이유 |
| --- | --- | --- |
| 테마 모드, 다이내믹 컬러 | DataStore → `UiState`로 파생 | 원천은 저장소 하나 |
| 앱 언어 | 플랫폼이 원천. `UiState`는 읽은 값을 보여줄 뿐 | 시스템 설정에서도 바뀐다 |
| 다이내믹 컬러 지원 여부 | `UiState` (SDK 버전으로 계산) | UI가 스위치 표시 여부를 결정하는 근거 |
| 테마/언어 반영 | 별도 Effect 없음 | 테마는 상태 변화로, 언어는 Activity 재생성으로 반영 |

## 12-2. 계약

```kotlin
data class AppearanceState(
    val themeMode: ThemeMode = ThemeMode.System,
    val useDynamicColor: Boolean = false,
    val dynamicColorSupported: Boolean = Build.VERSION.SDK_INT >= Build.VERSION_CODES.S,
    val language: AppLanguage = AppLanguage.System,
)

sealed interface AppearanceIntent {
    data class SelectTheme(val mode: ThemeMode) : AppearanceIntent
    data class ToggleDynamicColor(val enabled: Boolean) : AppearanceIntent
    data class SelectLanguage(val language: AppLanguage) : AppearanceIntent
    data object RefreshLanguage : AppearanceIntent      // 화면에 돌아올 때 플랫폼 값을 다시 읽기
}
```

## 12-3. ViewModel

```kotlin
@HiltViewModel
class AppearanceViewModel @Inject constructor(
    private val themeRepository: ThemeRepository,
    private val languageRepository: LanguageRepository,
) : ViewModel() {

    private val language = MutableStateFlow(languageRepository.current())

    val state: StateFlow<AppearanceState> = combine(
        themeRepository.themeMode,
        themeRepository.useDynamicColor,
        language,
    ) { mode, dynamic, lang ->
        AppearanceState(themeMode = mode, useDynamicColor = dynamic, language = lang)
    }.stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = AppearanceState(language = language.value),
    )

    fun onIntent(intent: AppearanceIntent) {
        when (intent) {
            is AppearanceIntent.SelectTheme ->
                viewModelScope.launch { themeRepository.setThemeMode(intent.mode) }

            is AppearanceIntent.ToggleDynamicColor ->
                viewModelScope.launch { themeRepository.setUseDynamicColor(intent.enabled) }

            is AppearanceIntent.SelectLanguage -> {
                languageRepository.set(intent.language)   // Activity가 재생성된다
                language.value = intent.language
            }

            AppearanceIntent.RefreshLanguage ->
                language.value = languageRepository.current()
        }
    }
}
```

`RefreshLanguage`가 필요한 이유는 ViewModel이 Activity 재생성에서 살아남기 때문이다. Android 13 이상에서 사용자가 시스템 설정으로 앱 언어를 바꾸고 돌아오면, ViewModel이 들고 있는 `language`는 이전 값이다. 화면이 보일 때마다 플랫폼에서 다시 읽는다.

7-2의 AppCompatDelegate 방식을 쓴다면 `SelectTheme` 처리에 `AppCompatDelegate.setDefaultNightMode(...)` 호출을 함께 넣는다.

<br>

# 13. 설정 화면 UI

```kotlin
@Composable
fun AppearanceSettingsScreen(viewModel: AppearanceViewModel = hiltViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    // 시스템 설정에서 언어를 바꾸고 돌아온 경우를 반영
    LifecycleEventEffect(Lifecycle.Event.ON_RESUME) {
        viewModel.onIntent(AppearanceIntent.RefreshLanguage)
    }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .verticalScroll(rememberScrollState())
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp),
    ) {
        SectionTitle(stringResource(R.string.settings_theme))

        Column(Modifier.selectableGroup()) {
            ThemeMode.entries.forEach { mode ->
                RadioRow(
                    label = stringResource(mode.labelRes()),
                    selected = state.themeMode == mode,
                    onClick = { viewModel.onIntent(AppearanceIntent.SelectTheme(mode)) },
                )
            }
        }

        if (state.dynamicColorSupported) {
            SwitchRow(
                label = stringResource(R.string.settings_dynamic_color),
                checked = state.useDynamicColor,
                onCheckedChange = { viewModel.onIntent(AppearanceIntent.ToggleDynamicColor(it)) },
            )
        }

        HorizontalDivider(Modifier.padding(vertical = 8.dp))

        SectionTitle(stringResource(R.string.settings_language))

        Column(Modifier.selectableGroup()) {
            AppLanguage.entries.forEach { language ->
                RadioRow(
                    label = language.displayName(),
                    selected = state.language == language,
                    onClick = { viewModel.onIntent(AppearanceIntent.SelectLanguage(language)) },
                )
            }
        }
    }
}

@StringRes
private fun ThemeMode.labelRes(): Int = when (this) {
    ThemeMode.System -> R.string.theme_system
    ThemeMode.Light -> R.string.theme_light
    ThemeMode.Dark -> R.string.theme_dark
}

/** 언어는 현재 앱 언어가 아니라 그 언어 자신의 이름으로 보여준다 */
@Composable
private fun AppLanguage.displayName(): String {
    val tag = tag ?: return stringResource(R.string.language_system)
    val locale = Locale.forLanguageTag(tag)
    return locale.getDisplayName(locale).replaceFirstChar { c -> c.titlecase(locale) }
}

@Composable
private fun SectionTitle(text: String) {
    Text(text, style = MaterialTheme.typography.titleSmall, color = MaterialTheme.colorScheme.primary)
}

@Composable
private fun RadioRow(label: String, selected: Boolean, onClick: () -> Unit) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .selectable(selected = selected, onClick = onClick, role = Role.RadioButton)
            .padding(vertical = 12.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        RadioButton(selected = selected, onClick = null)   // 행 전체가 클릭 대상이므로 버튼은 표시용
        Spacer(Modifier.width(16.dp))
        Text(label)
    }
}

@Composable
private fun SwitchRow(label: String, checked: Boolean, onCheckedChange: (Boolean) -> Unit) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .toggleable(value = checked, onValueChange = onCheckedChange, role = Role.Switch)
            .padding(vertical = 12.dp),
        verticalAlignment = Alignment.CenterVertically,
        horizontalArrangement = Arrangement.SpaceBetween,
    ) {
        Text(label)
        Switch(checked = checked, onCheckedChange = null)
    }
}
```

## 13-1. 언어 이름은 자기 언어로 표시한다

"한국어 / English / 日本語"처럼 각 언어를 자신의 이름으로 보여줘야 한다. 현재 앱 언어로 표시하면 사용자가 모르는 언어로 바뀌었을 때 되돌아갈 방법을 찾지 못한다. "시스템 기본값"만 현재 앱 언어의 문자열 리소스를 쓴다.

## 13-2. 접근성

- `selectableGroup()`과 `Role.RadioButton`을 쓰면 스크린 리더가 "라디오 버튼, 3개 중 1번째"처럼 그룹 정보를 읽어준다.
- 클릭 영역은 라디오 버튼이 아니라 행 전체로 잡아 터치 영역을 넓힌다.

<br>

# 14. 테스트

## 14-1. 순수 함수 테스트

```kotlin
class ThemeModeTest {
    @Test fun 시스템_모드는_시스템_값을_따른다() {
        assertTrue(ThemeMode.System.isDark(systemDark = true))
        assertFalse(ThemeMode.System.isDark(systemDark = false))
    }

    @Test fun 라이트_모드는_항상_밝다() = assertFalse(ThemeMode.Light.isDark(systemDark = true))

    @Test fun 다크_모드는_항상_어둡다() = assertTrue(ThemeMode.Dark.isDark(systemDark = false))
}

class AppLanguageTest {
    @Test fun 태그로_언어를_찾는다() = assertEquals(AppLanguage.Korean, AppLanguage.fromTag("ko"))

    @Test fun 태그가_없으면_시스템_기본() = assertEquals(AppLanguage.System, AppLanguage.fromTag(null))

    @Test fun 지원하지_않는_태그는_시스템_기본() = assertEquals(AppLanguage.System, AppLanguage.fromTag("xx"))
}
```

## 14-2. 저장소: 실제 DataStore로 테스트

DataStore를 생성자로 받으면 JUnit의 임시 폴더로 만들어서 테스트할 수 있다.

```kotlin
class DataStoreThemeRepositoryTest {

    @get:Rule val tmpFolder = TemporaryFolder()

    private fun createRepository(scope: CoroutineScope) = DataStoreThemeRepository(
        PreferenceDataStoreFactory.create(scope = scope) { tmpFolder.newFile("theme.preferences_pb") }
    )

    @Test
    fun 저장하지_않았으면_시스템_모드() = runTest {
        val repository = createRepository(backgroundScope)
        assertEquals(ThemeMode.System, repository.themeMode.first())
    }

    @Test
    fun 저장한_모드를_다시_읽는다() = runTest {
        val repository = createRepository(backgroundScope)
        repository.setThemeMode(ThemeMode.Dark)
        assertEquals(ThemeMode.Dark, repository.themeMode.first())
    }
}
```

## 14-3. ViewModel: Fake로 검증

```kotlin
class FakeThemeRepository : ThemeRepository {
    private val mode = MutableStateFlow(ThemeMode.System)
    private val dynamic = MutableStateFlow(false)
    override val themeMode: Flow<ThemeMode> = mode
    override val useDynamicColor: Flow<Boolean> = dynamic
    override suspend fun setThemeMode(mode: ThemeMode) { this.mode.value = mode }
    override suspend fun setUseDynamicColor(enabled: Boolean) { dynamic.value = enabled }
}

class FakeLanguageRepository(var language: AppLanguage = AppLanguage.System) : LanguageRepository {
    override fun current() = language
    override fun set(language: AppLanguage) { this.language = language }
}
```

```kotlin
@Test
fun 언어를_선택하면_저장소에_반영되고_상태가_바뀐다() = runTest {
    val languages = FakeLanguageRepository()
    val vm = AppearanceViewModel(FakeThemeRepository(), languages)
    backgroundScope.launch { vm.state.collect {} }

    vm.onIntent(AppearanceIntent.SelectLanguage(AppLanguage.English))

    assertEquals(AppLanguage.English, languages.language)
    assertEquals(AppLanguage.English, vm.state.value.language)
}

@Test
fun 시스템_설정에서_언어가_바뀌면_RefreshLanguage로_따라간다() = runTest {
    val languages = FakeLanguageRepository(AppLanguage.Korean)
    val vm = AppearanceViewModel(FakeThemeRepository(), languages)
    backgroundScope.launch { vm.state.collect {} }

    languages.language = AppLanguage.Japanese   // 시스템 설정에서 바꾼 상황
    vm.onIntent(AppearanceIntent.RefreshLanguage)

    assertEquals(AppLanguage.Japanese, vm.state.value.language)
}

@Test
fun 테마를_선택하면_상태에_반영된다() = runTest {
    val vm = AppearanceViewModel(FakeThemeRepository(), FakeLanguageRepository())
    backgroundScope.launch { vm.state.collect {} }

    vm.onIntent(AppearanceIntent.SelectTheme(ThemeMode.Dark))

    assertEquals(ThemeMode.Dark, vm.state.value.themeMode)
}
```

`viewModelScope`를 쓰므로 `Dispatchers.setMain(UnconfinedTestDispatcher())`를 테스트 규칙으로 설정한다.

## 14-4. UI: 프리뷰와 스크린샷으로 조합 확인

테마 × 언어 × 글자 크기 조합은 눈으로 확인하는 편이 빠르다.

```kotlin
@Preview(name = "라이트", uiMode = Configuration.UI_MODE_NIGHT_NO)
@Preview(name = "다크", uiMode = Configuration.UI_MODE_NIGHT_YES)
@Preview(name = "영어", locale = "en")
@Preview(name = "아랍어(RTL)", locale = "ar")
@Preview(name = "큰 글자", fontScale = 1.5f)
annotation class AppPreviews
```

스크린샷 테스트(Paparazzi, Roborazzi 등)에 같은 조합을 넣으면 다크에서 색이 깨지거나 번역 문자열이 잘리는 회귀를 잡을 수 있다.

## 14-5. 수동 확인 체크리스트

- 시스템 모드에서 기기의 다크 모드를 켜고 끄면 앱이 즉시 따라간다.
- 앱에서 다크를 선택하면 기기 설정이 라이트여도 앱은 다크이고, 앱을 완전히 종료했다 켜도 유지된다.
- 앱을 켤 때 라이트 화면이 잠깐 보였다가 다크로 바뀌지 않는다.
- 상태 표시줄과 내비게이션 바의 아이콘이 배경과 구분된다.
- 언어를 바꾸면 화면이 새 언어로 바뀌고, 앱을 종료했다 켜도 유지된다. (**Android 12 이하와 13 이상 모두**)
- Android 13 이상에서 시스템 설정의 "앱 언어"에 앱이 나타나고, 거기서 바꾼 언어가 앱 설정 화면의 선택에도 반영된다.
- 기기 언어와 다른 언어를 골라도 번역이 적용된다. (**Play 스토어에서 설치한 빌드로 확인**: 언어 분할 문제)
- 언어를 바꾼 뒤 스낵바/에러 메시지/알림이 새 언어로 나온다.
- 날짜, 숫자, 통화 형식이 선택한 언어에 맞는다.
- 설정 화면에서 언어를 바꿔도 설정 화면의 스크롤 위치가 유지된다.

<br>

# 15. 흔한 실수

## 15-1. 직접 그리는 이미지에 `isSystemInDarkTheme()` 사용

Compose 상태 방식에서 이 값은 **시스템**의 다크 여부다. 앱의 선택과 다르면 이미지가 어긋난다. `AppTheme`이 내려주는 `LocalIsDarkTheme`을 쓴다.

## 15-2. Compose 상태 방식에서 `-night` 리소스를 기대

`drawable-night`, `values-night`는 시스템 설정으로 선택된다. 앱에서 다크를 골라도 시스템이 라이트면 라이트 리소스가 쓰인다. 이런 리소스가 필요하다면 AppCompatDelegate 방식으로 간다.

## 15-3. 색을 직접 지정

`Color.White`, `Color.Black`, 고정 HEX를 컴포넌트 안에 쓰면 다크에서 깨진다. `MaterialTheme.colorScheme` 토큰이나 `extendedColors`를 쓴다.

## 15-4. 저장된 테마를 읽기 전에 그림

시스템 테마로 한 번 그린 뒤 저장된 테마로 다시 그리면 화면이 번쩍인다. 값이 `null`인 동안 스플래시를 유지한다.

## 15-5. 다이내믹 컬러를 API 31 미만에서 호출

`dynamicDarkColorScheme`은 Android 12 이상에서만 쓸 수 있다. SDK 버전을 확인하고, 미지원 기기에서는 설정의 스위치도 숨긴다.

## 15-6. 시스템 바 아이콘 색을 갱신하지 않음

다크로 바뀌었는데 상태 표시줄 아이콘이 어두운 색 그대로면 보이지 않는다. 테마가 바뀔 때마다 `enableEdgeToEdge`를 다시 적용한다.

## 15-7. 두 가지 테마 방식을 섞음

Compose 상태 방식과 `AppCompatDelegate.setDefaultNightMode`를 같이 쓰면 어느 쪽이 최종 값인지 알 수 없어진다. 한 방식을 정하고 일관되게 쓴다.

## 15-8. `ComponentActivity`로 앱 언어 변경을 시도

Android 12 이하에서는 동작하지 않는다. `AppCompatActivity`와 AppCompat 계열 테마를 쓴다.

## 15-9. AppCompat 계열이 아닌 테마

`AppCompatActivity`에 프레임워크 테마를 쓰면 "You need to use a Theme.AppCompat theme" 예외로 크래시한다.

## 15-10. 자동 저장 서비스 선언 누락

`AppLocalesMetadataHolderService`를 선언하지 않으면 Android 12 이하에서 앱을 재시작할 때 언어가 초기화된다. 13 이상 기기로만 테스트하면 발견하지 못한다.

## 15-11. localeConfig 누락

Android 13 이상의 시스템 설정에 앱 언어 항목이 나타나지 않는다. `generateLocaleConfig` 또는 `android:localeConfig`를 설정한다.

## 15-12. App Bundle의 언어 분할을 그대로 둠

기기 언어와 다른 언어를 앱에서 고르면 번역 리소스가 없어서 적용되지 않는다. `enableSplit = false`로 끈다.

## 15-13. 언어를 앱 DataStore에도 저장

시스템 설정에서 바꾼 값과 어긋난다. 플랫폼(`AppCompatDelegate`)에서만 읽고 쓴다.

## 15-14. ViewModel / 싱글톤에 문자열 캐시

Activity가 재생성되어도 ViewModel은 이전 언어의 문자열을 들고 있다. 리소스 ID(`UiText`)를 들고 UI에서 해석한다.

## 15-15. `Locale.getDefault()`에만 의존해 포맷

앱 언어와 어긋난 형식이 나올 수 있다. `LocalConfiguration`에서 현재 로캘을 읽어 날짜, 숫자, 통화에 전달한다.

## 15-16. 언어 이름을 현재 앱 언어로 표시

사용자가 모르는 언어로 바뀌면 되돌릴 수 없다. 각 언어를 자기 언어의 이름으로 보여준다.

## 15-17. 지원 언어 목록이 어긋남

`res/values-xx`, `localeConfig`, `AppLanguage` 세 곳이 일치하지 않으면 번역이 없는 언어를 고르거나 시스템 설정에서 사라진다.

## 15-18. 언어 변경 후 화면 상태 유실

언어를 바꾸면 Activity가 재생성된다. `remember`로만 든 값(스크롤, 입력 텍스트)은 사라지므로 `rememberSaveable`이나 ViewModel에 둔다.

## 15-19. 서버와 알림 채널을 놓침

앱 UI는 새 언어인데 서버 에러 메시지나 알림 채널 이름이 이전 언어로 남는다. `Accept-Language` 헤더와 알림 채널 갱신을 함께 처리한다.

<br>

# 16. 전체 예제 (복붙용)

## 16-1. 모델 / 계약

```kotlin
enum class ThemeMode { System, Light, Dark }

data class ThemeSettings(val themeMode: ThemeMode, val useDynamicColor: Boolean)

enum class AppLanguage(val tag: String?) {
    System(null), Korean("ko"), English("en"), Japanese("ja");

    companion object {
        fun fromTag(tag: String?): AppLanguage =
            entries.firstOrNull { it.tag != null && it.tag == tag } ?: System
    }
}

fun ThemeMode.isDark(systemDark: Boolean): Boolean = when (this) {
    ThemeMode.System -> systemDark
    ThemeMode.Light -> false
    ThemeMode.Dark -> true
}

// AppearanceState, AppearanceIntent -> 12-2
```

## 16-2. 코드 위치

| 코드 | 위치 |
| --- | --- |
| `AppTheme`, `ColorScheme`, `LocalIsDarkTheme`, `ExtendedColors` | 5장 |
| `ThemeRepository`, `DataStoreThemeRepository`, `ThemeViewModel` | 6장 |
| `MainActivity` | 6-3 |
| AppCompatDelegate 방식 (`App`, `toNightMode()`) | 7-2 |
| `LanguageRepository`, `AppCompatLanguageRepository` | 8-4 |
| `UiText`, `rememberCurrentLocale()` | 10장 |
| `LanguageInterceptor` | 11-1 |
| `AppearanceViewModel` | 12-3 |
| `AppearanceSettingsScreen` | 13장 |

## 16-3. Hilt 모듈

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class AppearanceBindsModule {

    @Binds
    abstract fun bindThemeRepository(impl: DataStoreThemeRepository): ThemeRepository

    @Binds
    abstract fun bindLanguageRepository(impl: AppCompatLanguageRepository): LanguageRepository
}

@Module
@InstallIn(SingletonComponent::class)
object AppearanceProvidesModule {

    @Provides
    @Singleton
    @Named("theme")
    fun provideThemeDataStore(@ApplicationContext context: Context): DataStore<Preferences> =
        PreferenceDataStoreFactory.create { context.preferencesDataStoreFile("theme") }
}
```

## 16-4. 매니페스트

```xml
<application
    android:supportsRtl="true"
    android:theme="@style/Theme.MyApp"
    android:localeConfig="@xml/locales_config" ...>   <!-- generateLocaleConfig를 쓰면 생략 -->

    <activity
        android:name=".MainActivity"
        android:exported="true" ...>
        ...
    </activity>

    <!-- Android 12 이하에서 언어 선택을 저장/복원 -->
    <service
        android:name="androidx.appcompat.app.AppLocalesMetadataHolderService"
        android:enabled="false"
        android:exported="false">
        <meta-data android:name="autoStoreLocales" android:value="true" />
    </service>
</application>
```

```xml
<!-- res/values/themes.xml (AppCompat 계열 테마) -->
<style name="Theme.MyApp" parent="Theme.AppCompat.DayNight.NoActionBar" />
```

## 16-5. Gradle

```kotlin
// build.gradle.kts (app)
android {
    androidResources {
        generateLocaleConfig = true          // 방법 1을 쓸 때. 방법 2(직접 작성)라면 제거
    }
    bundle {
        language {
            enableSplit = false              // 앱 내 언어 변경을 위해 모든 언어를 함께 배포
        }
    }
}

dependencies {
    implementation("androidx.appcompat:appcompat:<1.6.0 이상>")
    implementation("androidx.activity:activity-ktx:<1.8.0 이상>")       // enableEdgeToEdge
    implementation("androidx.datastore:datastore-preferences:<최신 버전>")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:<최신 버전>")
    implementation("androidx.core:core-splashscreen:<최신 버전>")
    implementation("androidx.hilt:hilt-navigation-compose:<최신 버전>")

    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:<최신 버전>")
}
```

```properties
# src/main/res/resources.properties  (generateLocaleConfig 사용 시)
unqualifiedResLocale=ko-KR
```

`AppLanguage.entries`는 Kotlin 1.9 이상에서 사용할 수 있다. 낮은 버전이라면 `values()`로 바꾼다.

<br>

# 정리

1. 테마와 언어는 값 하나가 앱 전체에 걸쳐 반영되어야 하는 설정이다. **진실의 원천을 하나로** 둔다. 테마는 앱의 DataStore, 언어는 플랫폼(`AppCompatDelegate` / `LocaleManager`)이고, 플랫폼이 가진 값은 복사하지 않고 읽는다.
2. 테마는 `ThemeMode`(시스템 / 라이트 / 다크)를 저장하고 `isDark(systemDark)`로 최종 `darkTheme`을 계산한다. `AppTheme`이 `ColorScheme`을 고르고, 다이내믹 컬러는 API 31 이상에서만 호출한다. 직접 그리는 에셋은 `isSystemInDarkTheme()`이 아니라 `AppTheme`이 내려주는 `LocalIsDarkTheme`을 쓴다.
3. 저장된 테마를 읽기 전에 그리면 화면이 깜빡이므로, 값이 `null`인 동안은 스플래시를 유지한다. 테마가 바뀔 때마다 `enableEdgeToEdge`로 상태 표시줄 / 내비게이션 바 스타일을 다시 적용한다.
4. 테마 적용 방식은 둘 중 하나만 고른다. Compose 상태 방식은 즉시 전환되지만 `-night` 리소스, XML, WebView, 스플래시는 앱의 선택을 따르지 않는다. `AppCompatDelegate.setDefaultNightMode` 방식은 Activity가 재생성되지만 이들이 모두 일치한다.
5. 앱 내 언어 변경은 `AppCompatDelegate.setApplicationLocales()`가 표준이다. Android 13 이상은 플랫폼 `LocaleManager`와 연동되어 시스템 설정에서도 바뀌고, 12 이하는 AppCompat 백포트가 처리하므로 `AppCompatActivity`, AppCompat 계열 테마, 자동 저장 서비스 선언이 필요하다.
6. 지원 언어는 `res/values-xx`, `localeConfig`, `AppLanguage`의 세 곳을 일치시킨다. App Bundle은 기기 언어 외의 리소스를 내려주지 않으므로 `enableSplit = false`로 언어 분할을 끈다.
7. 언어를 바꾸면 Activity가 재생성되고 ViewModel은 살아남는다. ViewModel이나 싱글톤에 문자열을 캐시하지 말고 `UiText`(리소스 ID + 인자)를 들고 UI에서 해석한다. 날짜, 숫자, 통화는 `Locale.getDefault()`가 아니라 `LocalConfiguration`의 현재 로캘을 쓴다.
8. 시스템 설정에서 언어를 바꿀 수 있으므로 설정 화면은 `ON_RESUME`마다 플랫폼 값을 다시 읽는다. 언어 이름은 현재 앱 언어가 아니라 각 언어 자신의 이름으로 보여준다.
9. 앱 UI 밖의 언어 반영 지점도 챙긴다. 서버에는 `Accept-Language`를 보내고, 알림 채널 이름은 같은 ID로 다시 생성해 갱신하며, WebView와 TTS에도 현재 로캘을 전달한다.
10. 흔한 실수는 `isSystemInDarkTheme()`를 앱 선택과 혼용, Compose 방식에서 `-night` 리소스 기대, 색 하드코딩, 저장값 로딩 전 그리기, `ComponentActivity`로 언어 변경 시도, 비-AppCompat 테마, 자동 저장 서비스와 `localeConfig` 누락, 언어 분할 미해제, 언어의 이중 저장, 문자열 캐시, 지원 언어 목록 불일치다.
