# Location-Based Features

Fused Location Provider, 지오펜스, 위치 권한 및 배터리 최적화를 다루는
Android 위치 기반 기능 구현 실무 가이드입니다.

## 목차

1.  개요 및 전체 구조
2.  Android 위치 서비스 구성 요소
3.  Gradle 의존성 및 프로젝트 설정
4.  위치 권한과 개인정보 보호
5.  Fused Location Provider 기본 사용
6.  현재 위치와 마지막 위치 조회
7.  위치 업데이트와 요청 옵션
8.  백그라운드 위치 추적
9.  Geofencing API 개요 및 설정
10. 지오펜스 등록과 관리
11. 지오펜스 이벤트 수신 및 처리
12. 배터리 최적화와 위치 정확도 균형
13. Compose·ViewModel 상태 연동
14. 오류 처리 및 기기별 고려사항
15. 테스트·디버깅·성능 최적화
16. 통합 예제 및 체크리스트

------------------------------------------------------------------------

## 1. 개요 및 전체 구조

위치 기반 기능은 현재 위치 조회, 이동 경로 추적, 특정 장소의 진입·이탈
감지로 나뉜다.

  -----------------------------------------------------------------------
  기능                    주요 구성 요소          담당
  ----------------------- ----------------------- -----------------------
  현재 위치 조회          Fused Location Provider 단발성 위치 확인

  위치 업데이트           LocationRequest,        이동에 따른 위치 변화
                          LocationCallback        

  지오펜스                GeofencingClient        영역 진입·이탈·체류
                                                  감지

  이벤트 전달             PendingIntent,          시스템 이벤트 수신
                          BroadcastReceiver       

  UI 상태                 ViewModel, StateFlow    화면 상태 관리
  -----------------------------------------------------------------------

``` text
Compose UI
 ├─ 현재 위치 요청 → FusedLocationProviderClient → Location
 ├─ 위치 추적 시작 → requestLocationUpdates() → LocationCallback
 └─ 장소 등록 → GeofencingClient → PendingIntent
                                  → BroadcastReceiver
                                  → 이벤트 처리
```

위치 기능은 권한과 배터리 영향을 동반한다. 필요한 최소 수준의 위치
정보만 요청하고, 사용자가 추적 상태를 이해하고 제어할 수 있도록
설계한다.

## 2. Android 위치 서비스 구성 요소

  -----------------------------------------------------------------------
  API                     용도                    특징
  ----------------------- ----------------------- -----------------------
  Fused Location Provider 위치 조회·추적          Google Play services
                                                  기반, 전력·정확도 균형

  `LocationManager`       플랫폼 위치 제공자 직접 Google Play services가
                          사용                    없는 환경의 대안

  Geofencing API          특정 영역 진입·이탈     지속적인 앱 자체
                          감지                    폴링보다 효율적

  Activity Recognition    걷기·차량 등 활동 상태  위치 업데이트 빈도
                                                  조절에 활용 가능
  -----------------------------------------------------------------------

일반적인 앱에서는 Fused Location Provider를 우선 검토한다. Google Play
services를 사용할 수 없는 기기까지 지원해야 한다면 `LocationManager`
기반 대체 경로를 고려한다.

``` kotlin
location.latitude
location.longitude
location.accuracy
location.time
location.elapsedRealtimeNanos
location.speed
location.bearing
```

`accuracy`는 수평 위치 정확도 추정값(미터)이다. 좌표만으로 정확도를
단정하지 말고 측정 시각과 함께 확인한다.

## 3. Gradle 의존성 및 프로젝트 설정

Fused Location Provider와 Geofencing API는 Google Play services Location
라이브러리를 사용한다.

`gradle/libs.versions.toml`

``` toml
[versions]
play-services-location = "21.3.0"

[libraries]
play-services-location = { module = "com.google.android.gms:play-services-location", version.ref = "play-services-location" }
```

`app/build.gradle.kts`

``` kotlin
dependencies {
    implementation(libs.play.services.location)
}
```

버전은 예시다. 적용 시 프로젝트의 Android Gradle Plugin, Kotlin 및
Google Play services 요구사항과 함께 공식 릴리스 정보를 확인한다.

``` kotlin
val fusedLocationClient =
    LocationServices.getFusedLocationProviderClient(context)

val geofencingClient =
    LocationServices.getGeofencingClient(context)
```

클라이언트는 Repository나 기능 단위 객체에서 생성해 재사용한다.
Composable이 재구성될 때마다 새 클라이언트를 만들 필요는 없다.

## 4. 위치 권한과 개인정보 보호

### 권한 종류

  ------------------------------------------------------------------------------
  권한                           설명                    사용 예
  ------------------------------ ----------------------- -----------------------
  `ACCESS_COARSE_LOCATION`       대략적인 위치           도시·동네 수준 기능

  `ACCESS_FINE_LOCATION`         정밀 위치               정확한 현재 위치,
                                                         내비게이션

  `ACCESS_BACKGROUND_LOCATION`   백그라운드 위치 접근    화면 밖 위치 추적,
                                                         지오펜스 일부 시나리오
  ------------------------------------------------------------------------------

Manifest:

``` xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<!-- 실제로 필요한 기능에서만 선언 -->
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

Android 12 이상에서는 사용자가 정밀 위치 대신 대략적 위치만 허용할 수
있다. `ACCESS_FINE_LOCATION`과 `ACCESS_COARSE_LOCATION`을 함께 선언하고
런타임 요청도 함께 처리한다.

``` kotlin
fun hasLocationPermission(context: Context): Boolean {
    val fine = ContextCompat.checkSelfPermission(
        context, Manifest.permission.ACCESS_FINE_LOCATION
    ) == PackageManager.PERMISSION_GRANTED

    val coarse = ContextCompat.checkSelfPermission(
        context, Manifest.permission.ACCESS_COARSE_LOCATION
    ) == PackageManager.PERMISSION_GRANTED

    return fine || coarse
}
```

-   기능 사용 시점에 권한을 요청한다.
-   위치 수집 목적과 사용 범위를 설명한다.
-   백그라운드 위치는 반드시 필요한 기능에만 요청한다.
-   위치 데이터의 보관 기간과 삭제 정책을 정한다.
-   로그에 정확한 좌표나 이동 경로를 남기지 않는다.

## 5. Fused Location Provider 기본 사용

Fused Location Provider는 GPS, Wi-Fi, 셀룰러 등 이용 가능한 위치 정보를
결합해 위치를 제공한다.

  -----------------------------------------------------------------------
  API                                 특징
  ----------------------------------- -----------------------------------
  `getLastLocation()`                 캐시된 마지막 위치. 빠르지만 null
                                      또는 오래된 값일 수 있음

  `getCurrentLocation()`              현재 위치를 새로 계산하거나 적절한
                                      캐시 활용

  `requestLocationUpdates()`          지속적인 위치 업데이트
  -----------------------------------------------------------------------

한 번만 위치가 필요하면 `getCurrentLocation()`을 우선 검토한다.
`getLastLocation()` 결과는 오래되었을 수 있으므로 측정 시각을 검증한다.

``` kotlin
val locationRequest = LocationRequest.Builder(
    Priority.PRIORITY_BALANCED_POWER_ACCURACY,
    10_000L
)
    .setMinUpdateIntervalMillis(5_000L)
    .setMaxUpdateDelayMillis(30_000L)
    .build()
```

요청 간격은 보장된 호출 주기가 아니다. 시스템 상태, 센서 가용성, 다른
앱의 위치 요청에 따라 실제 전달 시점이 달라진다.

## 6. 현재 위치와 마지막 위치 조회

### 마지막 위치

``` kotlin
@SuppressLint("MissingPermission")
fun getLastLocation(
    client: FusedLocationProviderClient,
    onResult: (Location?) -> Unit,
    onError: (Exception) -> Unit
) {
    client.lastLocation
        .addOnSuccessListener(onResult)
        .addOnFailureListener(onError)
}
```

`@SuppressLint`는 권한을 실제로 확인한 호출 경로에서만 사용한다.

### 현재 위치

``` kotlin
@SuppressLint("MissingPermission")
fun getCurrentLocation(
    client: FusedLocationProviderClient,
    token: CancellationToken
) {
    val request = CurrentLocationRequest.Builder()
        .setPriority(Priority.PRIORITY_HIGH_ACCURACY)
        .setMaxUpdateAgeMillis(5_000L)
        .setDurationMillis(15_000L)
        .build()

    client.getCurrentLocation(request, token)
        .addOnSuccessListener { location ->
            // null일 수 있으므로 결과 확인
        }
        .addOnFailureListener { error ->
            // 권한, 서비스, 연결 오류 처리
        }
}
```

현재 위치를 얻지 못하면 `null`이 반환될 수 있다. 위치 서비스 꺼짐, 실내
환경, 권한 상태, 제한 시간 초과 등을 UI에서 구분해 안내한다.

### 위치 유효성 검사

``` kotlin
fun isFreshLocation(
    location: Location,
    maxAgeMillis: Long
): Boolean {
    val ageNanos = SystemClock.elapsedRealtimeNanos() -
        location.elapsedRealtimeNanos
    val ageMillis = ageNanos / 1_000_000L

    return ageMillis in 0..maxAgeMillis &&
        location.accuracy > 0f
}
```

위치 나이 계산에는 벽시계 변경의 영향을 받지 않는
`elapsedRealtimeNanos`를 사용하는 편이 안전하다.

## 7. 위치 업데이트와 요청 옵션

이동에 따라 위치를 계속 받아야 한다면 `requestLocationUpdates()`를
사용한다.

``` kotlin
private val locationCallback = object : LocationCallback() {
    override fun onLocationResult(result: LocationResult) {
        result.locations.forEach { location ->
            onLocationReceived(location)
        }
    }
}
```

### 업데이트 등록

``` kotlin
@SuppressLint("MissingPermission")
fun startLocationUpdates(
    client: FusedLocationProviderClient,
    request: LocationRequest,
    callback: LocationCallback,
    executor: Executor
) {
    client.requestLocationUpdates(request, executor, callback)
}
```

### 업데이트 중지

``` kotlin
fun stopLocationUpdates(
    client: FusedLocationProviderClient,
    callback: LocationCallback
) {
    client.removeLocationUpdates(callback)
}
```

추적이 끝났을 때 반드시 업데이트를 해제한다. 화면이 보이는 동안만 필요한
기능이라면 Lifecycle에 맞춰 시작·중지한다.

  ------------------------------------------------------------------------------------
  우선순위                             특징                    예시
  ------------------------------------ ----------------------- -----------------------
  `PRIORITY_HIGH_ACCURACY`             높은 정확도 우선, 전력  내비게이션, 운동 경로
                                       사용 증가 가능          

  `PRIORITY_BALANCED_POWER_ACCURACY`   정확도와 전력의 균형    주변 장소, 일반 위치

  `PRIORITY_LOW_POWER`                 낮은 전력 사용 우선     대략적인 위치 변화

  `PRIORITY_PASSIVE`                   다른 앱 요청으로 계산된 백그라운드 보조 감지
                                       위치를 수동 수신        
  ------------------------------------------------------------------------------------

우선순위가 결과 정확도를 보장하지 않는다. 실내·도심 환경에서는
HIGH_ACCURACY여도 GPS 품질이 낮을 수 있다.

## 8. 백그라운드 위치 추적

앱이 화면에 보이지 않는 동안에도 위치를 계속 수집해야 한다면 Android
백그라운드 위치 정책을 고려한다.

Android 10(API 29) 이상에서는 백그라운드 위치 접근을 위해
`ACCESS_BACKGROUND_LOCATION`이 별도로 필요할 수 있다.

1.  먼저 전경 위치 권한을 요청한다.
2.  백그라운드 위치가 꼭 필요한 이유를 설명한다.
3.  OS 버전에 맞는 별도 권한 요청 흐름을 제공한다.
4.  권한이 없으면 백그라운드 기능을 제한하고 대안을 안내한다.

Android 11 이상에서는 백그라운드 위치 권한을 일반 런타임 권한 팝업에서
한 번에 허용하도록 기대하면 안 된다. 설정 화면을 통한 허용 절차가 필요할
수 있다.

### 위치 Foreground Service

실시간 경로 추적처럼 사용자에게 지속적으로 보이는 작업이라면 위치 타입
Foreground Service를 검토한다.

``` xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />

<service
    android:name=".location.LocationTrackingService"
    android:exported="false"
    android:foregroundServiceType="location" />
```

Android 14 이상에서는 위치 FGS 타입 권한과 위치 권한, while-in-use
제한을 함께 확인한다. 서비스 시작은 사용자의 명확한 동작과 연결한다.

모든 백그라운드 위치 기능이 FGS를 필요로 하는 것은 아니다. 목적에 따라
Geofencing, WorkManager, FGS를 구분한다.

## 9. Geofencing API 개요 및 설정

Geofencing은 특정 좌표를 중심으로 반경을 가진 가상 영역을 등록하고
진입·이탈·체류 이벤트를 받는 기능이다.

  항목                   설명
  ---------------------- -----------------------------------
  Latitude / Longitude   지오펜스 중심 좌표
  Radius                 영역 반경(미터)
  Transition             진입·이탈·체류 이벤트
  Expiration             지오펜스 만료 시간
  Responsiveness         이벤트 전달 지연에 영향을 주는 값
  Dwell                  일정 시간 영역 안에 머무름

``` kotlin
Geofence.GEOFENCE_TRANSITION_ENTER
Geofence.GEOFENCE_TRANSITION_EXIT
Geofence.GEOFENCE_TRANSITION_DWELL
```

### Geofence 생성

``` kotlin
val geofence = Geofence.Builder()
    .setRequestId("office")
    .setCircularRegion(37.5665, 126.9780, 150f)
    .setTransitionTypes(
        Geofence.GEOFENCE_TRANSITION_ENTER or
            Geofence.GEOFENCE_TRANSITION_EXIT
    )
    .setLoiteringDelay(60_000)
    .setExpirationDuration(Geofence.NEVER_EXPIRE)
    .build()
```

지오펜스 반경은 위치 정확도와 환경에 맞춰 정한다. 너무 작은 반경은
오탐과 이벤트 누락을 일으킬 수 있다.

## 10. 지오펜스 등록과 관리

### GeofencingRequest

``` kotlin
val request = GeofencingRequest.Builder()
    .setInitialTrigger(GeofencingRequest.INITIAL_TRIGGER_ENTER)
    .addGeofence(geofence)
    .build()
```

`INITIAL_TRIGGER_ENTER`는 등록 시점에 이미 영역 안에 있는 경우 ENTER
이벤트가 발생할 수 있도록 한다.

### PendingIntent

``` kotlin
fun createGeofencePendingIntent(context: Context): PendingIntent {
    val intent = Intent(context, GeofenceBroadcastReceiver::class.java)

    return PendingIntent.getBroadcast(
        context,
        1001,
        intent,
        PendingIntent.FLAG_UPDATE_CURRENT or
            PendingIntent.FLAG_MUTABLE
    )
}
```

Geofencing API는 이벤트 정보를 PendingIntent로 전달하므로 API 요구사항에
맞게 mutable로 생성해야 한다. 다른 용도의 PendingIntent에는 무조건
mutable을 사용하지 않는다.

### 등록

``` kotlin
@SuppressLint("MissingPermission")
fun addGeofence(
    client: GeofencingClient,
    request: GeofencingRequest,
    pendingIntent: PendingIntent
) {
    client.addGeofences(request, pendingIntent)
        .addOnSuccessListener {
            // 등록 성공 상태 저장
        }
        .addOnFailureListener { error ->
            // 권한 및 등록 오류 처리
        }
}
```

### 삭제

``` kotlin
client.removeGeofences(pendingIntent)
```

지오펜스는 앱에서 관리하는 ID와 함께 저장한다. 사용자가 장소를
삭제하거나 기능을 끄면 관련 지오펜스도 제거한다.

## 11. 지오펜스 이벤트 수신 및 처리

``` kotlin
class GeofenceBroadcastReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val event = GeofencingEvent.fromIntent(intent) ?: return

        if (event.hasError()) {
            Log.w("Geofence", "Error: ${event.errorCode}")
            return
        }

        val transition = event.geofenceTransition
        val ids = event.triggeringGeofences.orEmpty()
            .map { it.requestId }

        when (transition) {
            Geofence.GEOFENCE_TRANSITION_ENTER ->
                handleEnter(context, ids)

            Geofence.GEOFENCE_TRANSITION_EXIT ->
                handleExit(context, ids)

            Geofence.GEOFENCE_TRANSITION_DWELL ->
                handleDwell(context, ids)
        }
    }
}
```

Manifest:

``` xml
<receiver
    android:name=".location.GeofenceBroadcastReceiver"
    android:enabled="true"
    android:exported="false" />
```

Receiver에서는 무거운 네트워크 요청이나 긴 파일 작업을 직접 수행하지
않는다. 필요한 이벤트만 추출하고 후속 처리는 WorkManager 등으로 넘긴다.

### 이벤트 처리 원칙

-   중복 이벤트를 고려해 멱등적으로 처리한다.
-   이벤트 시각과 지오펜스 ID를 기록한다.
-   경계를 통과한 정확한 순간에 이벤트가 발생한다고 단정하지 않는다.
-   네트워크 전송은 재시도 가능한 작업으로 분리한다.
-   지오펜스 등록 상태와 앱 내부 저장 상태가 어긋나지 않도록 복구 전략을
    둔다.

## 12. 배터리 최적화와 위치 정확도 균형

위치 기능의 배터리 사용량은 정확도, 요청 빈도, 센서, 실행 시간, 네트워크
환경에 영향을 받는다.

  사용 사례              권장 전략
  ---------------------- ----------------------------------------
  현재 위치 한 번 조회   `getCurrentLocation()`
  일반적인 주변 장소     Balanced power
  내비게이션·운동 경로   High accuracy, 필요한 동안만
  이동 여부 감지         Passive 또는 낮은 빈도
  장소 진입·이탈         Geofencing
  주기적 서버 동기화     WorkManager, 불필요한 위치 재조회 방지

### 업데이트 간격 조절

``` kotlin
val request = LocationRequest.Builder(
    Priority.PRIORITY_BALANCED_POWER_ACCURACY,
    60_000L
)
    .setMinUpdateIntervalMillis(30_000L)
    .setMaxUpdateDelayMillis(120_000L)
    .build()
```

간격이 길수록 전력 사용을 줄이는 데 도움이 될 수 있지만 반응은 느려질 수
있다. 실제 호출 간격은 시스템이 결정하므로 고정 타이머처럼 가정하지
않는다.

`setMaxUpdateDelayMillis()`를 사용하면 여러 위치 결과를 묶어서 전달할 수
있다. 즉시 반응이 필요하지 않은 기록 기능에서 활용할 수 있다.

### 불필요한 추적 중지

-   화면에 표시할 때만 필요한 위치는 화면 이탈 시 해제한다.
-   사용자가 추적을 종료하면 즉시 업데이트를 중지한다.
-   지오펜스로 대체할 수 있는 기능은 지속적인 위치 폴링을 피한다.
-   위치가 바뀌지 않았는데 UI나 서버에 반복 전달하지 않는다.
-   정확도와 이동 거리를 기준으로 업데이트를 필터링한다.

## 13. Compose·ViewModel 상태 연동

위치 클라이언트를 Composable 안에서 직접 관리하기보다 Repository로
추상화한다.

``` kotlin
data class LocationUiState(
    val latitude: Double? = null,
    val longitude: Double? = null,
    val accuracyMeters: Float? = null,
    val isLoading: Boolean = false,
    val isTracking: Boolean = false,
    val errorMessage: String? = null
)
```

### Repository 계약

``` kotlin
interface LocationRepository {
    suspend fun getCurrentLocation(): Location?
    fun locationUpdates(): Flow<Location>
    suspend fun stopLocationUpdates()
}
```

### Callback을 Flow로 변환

``` kotlin
@SuppressLint("MissingPermission")
fun locationUpdates(
    client: FusedLocationProviderClient,
    request: LocationRequest
): Flow<Location> = callbackFlow {
    val callback = object : LocationCallback() {
        override fun onLocationResult(result: LocationResult) {
            result.locations.forEach { trySend(it) }
        }
    }

    client.requestLocationUpdates(
        request,
        callback,
        Looper.getMainLooper()
    ).addOnFailureListener { close(it) }

    awaitClose {
        client.removeLocationUpdates(callback)
    }
}
```

호출 전에 위치 권한을 확인한다. 권한 취소나 위치 서비스 비활성화도 상위
계층에서 처리한다.

### ViewModel 예시

``` kotlin
class LocationViewModel(
    private val repository: LocationRepository
) : ViewModel() {
    private val _uiState = MutableStateFlow(LocationUiState())
    val uiState = _uiState.asStateFlow()
    private var trackingJob: Job? = null

    fun startTracking() {
        if (trackingJob?.isActive == true) return

        trackingJob = viewModelScope.launch {
            _uiState.update {
                it.copy(isTracking = true, errorMessage = null)
            }

            repository.locationUpdates().collect { location ->
                _uiState.update {
                    it.copy(
                        latitude = location.latitude,
                        longitude = location.longitude,
                        accuracyMeters = location.accuracy
                    )
                }
            }
        }
    }

    fun stopTracking() {
        trackingJob?.cancel()
        trackingJob = null
        viewModelScope.launch {
            repository.stopLocationUpdates()
            _uiState.update { it.copy(isTracking = false) }
        }
    }
}
```

화면 생명주기보다 오래 추적해야 한다면 ViewModel만으로 유지하지 말고
서비스 등 적절한 실행 주체로 옮긴다.

## 14. 오류 처리 및 기기별 고려사항

  상황                 원인                           대응
  -------------------- ------------------------------ ---------------------------------
  위치가 null          캐시 없음, 계산 실패           현재 위치 재요청
  권한 거부            사용자 선택                    대략적 위치 대체 또는 기능 제한
  정밀도 낮음          실내, 신호 약함                정확도 표시 및 재시도
  위치 서비스 꺼짐     시스템 설정 비활성화           설정 활성화 안내
  Play services 없음   미지원 환경                    LocationManager 대체 검토
  지오펜스 지연        절전·위치 상태                 반경과 responsiveness 조정
  이벤트 누락          권한·등록·PendingIntent 문제   등록 상태 점검
  배터리 소모          높은 빈도·정확도               요청 빈도와 우선순위 조정

### 위치 설정 확인

``` kotlin
val settingsRequest = LocationSettingsRequest.Builder()
    .addLocationRequest(locationRequest)
    .build()

val settingsClient =
    LocationServices.getSettingsClient(context)

settingsClient.checkLocationSettings(settingsRequest)
    .addOnSuccessListener {
        // 요청 조건을 만족하는 위치 설정
    }
    .addOnFailureListener { error ->
        if (error is ResolvableApiException) {
            // Activity Result API 등으로 해결 화면 표시
        }
    }
```

제조사별 절전 정책, 실내 GPS 품질, 백그라운드 제한은 실제 기기에서
검증한다. 위치 업데이트는 정확한 시간 간격을 보장하지 않는다.

## 15. 테스트·디버깅·성능 최적화

### 기능 테스트

**권한** - \[ \] 최초 권한 요청 - \[ \] 대략적 위치만 허용 - \[ \] 정밀
위치 허용 및 거부 - \[ \] 백그라운드 위치 권한 요청 - \[ \] 설정에서
권한 변경 후 앱 복귀

**현재 위치 및 추적** - \[ \] 마지막 위치가 null인 경우 - \[ \] 오래된
위치 캐시 - \[ \] 위치 서비스 꺼짐 - \[ \] 실내·실외 정확도 차이 - \[ \]
추적 시작·중지 반복 - \[ \] 화면 회전 및 백그라운드 이동

**지오펜스** - \[ \] 영역 밖에서 등록 - \[ \] 영역 안에서 등록 - \[ \]
ENTER·EXIT·DWELL 이벤트 - \[ \] 여러 지오펜스 동시 등록 - \[ \] 지오펜스
삭제 및 재등록 - \[ \] 앱 프로세스 종료 후 이벤트 수신

### 최적화

1.  필요한 정확도에 맞는 Priority를 선택한다.
2.  업데이트 간격을 실제 요구사항보다 짧게 설정하지 않는다.
3.  지오펜스로 대체 가능한 지속 추적을 줄인다.
4.  `removeLocationUpdates()`를 빠뜨리지 않는다.
5.  위치 결과를 서버에 무조건 전송하지 않는다.
6.  위치 변화량과 정확도 기준으로 중복 데이터를 필터링한다.
7.  Receiver에서 장시간 작업을 수행하지 않는다.
8.  좌표를 로그에 그대로 남기지 않는다.

개발 로그에서도 실제 위도·경도 대신 정확도와 측정 경과 시간 등 필요한
진단 정보만 남기는 편이 안전하다.

## 16. 통합 예제 및 체크리스트

### Fused Location Repository 핵심 구현

``` kotlin
class FusedLocationRepository(
    private val client: FusedLocationProviderClient
) {
    @SuppressLint("MissingPermission")
    suspend fun getCurrentLocation(): Location? {
        val request = CurrentLocationRequest.Builder()
            .setPriority(Priority.PRIORITY_BALANCED_POWER_ACCURACY)
            .setMaxUpdateAgeMillis(5_000L)
            .setDurationMillis(15_000L)
            .build()

        return suspendCancellableCoroutine { continuation ->
            val tokenSource = CancellationTokenSource()
            continuation.invokeOnCancellation { tokenSource.cancel() }

            client.getCurrentLocation(request, tokenSource.token)
                .addOnSuccessListener { location ->
                    if (continuation.isActive) {
                        continuation.resume(location)
                    }
                }
                .addOnFailureListener { error ->
                    if (continuation.isActive) {
                        continuation.resumeWithException(error)
                    }
                }
        }
    }
}
```

호출 전에 권한 확인을 수행한다. 실제 코드에서는 Google Play services
연결 실패, 권한 취소, null 결과를 UI 상태로 변환한다. 프로젝트의
kotlinx.coroutines 버전에 따라 continuation API 사용 방식을 확인한다.

### 지오펜스 구성 핵심

``` kotlin
fun buildGeofence(
    id: String,
    latitude: Double,
    longitude: Double,
    radiusMeters: Float
): Geofence {
    return Geofence.Builder()
        .setRequestId(id)
        .setCircularRegion(latitude, longitude, radiusMeters)
        .setTransitionTypes(
            Geofence.GEOFENCE_TRANSITION_ENTER or
                Geofence.GEOFENCE_TRANSITION_EXIT
        )
        .setExpirationDuration(Geofence.NEVER_EXPIRE)
        .build()
}
```

지오펜스 등록은 `GeofencingClient.addGeofences()`와 적절한
PendingIntent로 수행한다. 등록·삭제 결과를 저장소에 반영하고, 권한
변경이나 앱 데이터 초기화 시 복구 정책을 둔다.

### 최종 체크리스트

**설정 및 권한** - \[ \] Google Play services Location 의존성을
추가했다. - \[ \] 대략적·정밀 위치 권한을 함께 선언했다. - \[ \] 실제로
필요한 경우에만 백그라운드 위치 권한을 요청한다. - \[ \] Android 버전별
권한 흐름을 확인했다.

**Fused Location** - \[ \] `getLastLocation()` 결과의 유효 기간을
검사한다. - \[ \] 단발성 조회에는 `getCurrentLocation()`을 검토한다. -
\[ \] 업데이트 간격과 Priority를 목적에 맞게 설정한다. - \[ \] 추적 종료
시 `removeLocationUpdates()`를 호출한다.

**Geofencing** - \[ \] 지오펜스 ID와 반경을 관리한다. - \[ \] 필요한
Transition만 등록한다. - \[ \] PendingIntent를 API 요구사항에 맞게
생성한다. - \[ \] Receiver에서 오류와 이벤트 종류를 확인한다. - \[ \] 긴
작업은 WorkManager 등으로 넘긴다. - \[ \] 사용하지 않는 지오펜스를
삭제한다.

**배터리 및 개인정보** - \[ \] 지속적인 폴링보다 Geofencing을 우선
검토한다. - \[ \] 필요한 동안에만 높은 정확도를 사용한다. - \[ \] 위치
데이터 보관·삭제 정책을 정했다. - \[ \] 정확한 좌표를 로그에 남기지
않는다. - \[ \] 실제 기기에서 백그라운드·절전 상태를 테스트했다.

------------------------------------------------------------------------

## 참고 자료

-   [Google Play services Location
    API](https://developers.google.com/android/reference/com/google/android/gms/location/package-summary)
-   [Get the last known
    location](https://developer.android.com/develop/sensors-and-location/location/retrieve-current)
-   [Request location
    updates](https://developer.android.com/develop/sensors-and-location/location/request-updates)
-   [Geofencing
    API](https://developer.android.com/develop/sensors-and-location/location/geofencing)
-   [Request background
    location](https://developer.android.com/develop/sensors-and-location/location/permissions/background)
-   [Location
    permissions](https://developer.android.com/develop/sensors-and-location/location/permissions)
-   [Foreground service types:
    location](https://developer.android.com/develop/background-work/services/fgs/service-types#location)

> Android 위치 권한과 백그라운드 실행 정책은 OS 버전 및 targetSdk에 따라
> 달라진다. 배포 전 공식 문서의 최신 요구사항을 확인하고 Android 10 이상
> 및 최신 Android 버전의 실제 기기에서 권한·절전·지오펜스 동작을
> 검증한다.
