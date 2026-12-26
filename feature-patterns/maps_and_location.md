# Maps & Location

Jetpack Compose와 Google Maps Compose를 이용한 지도 화면, 마커
클러스터링, 카메라 제어 실무 가이드입니다.

## 목차

1.  개요
2.  아키텍처
3.  의존성 설정
4.  API 키 설정
5.  기본 지도
6.  지도 속성
7.  마커 표시
8.  클러스터링
9.  카메라 제어
10. 카메라 이벤트
11. 현재 위치와 권한
12. 지도와 목록 연동
13. 성능 최적화
14. 예외 처리
15. 테스트
16. 전체 예제 및 체크리스트

------------------------------------------------------------------------

## 1. 개요

지도 화면은 지도 렌더링뿐 아니라 장소 데이터, 마커, 카메라, 사용자
제스처, 위치 권한을 함께 다루는 복합 UI다.

주요 고려 사항: - 마커 겹침으로 장소 선택이 어려워지는 문제 - 카메라
이동과 화면 상태의 동기화 - 카메라 이동 중 중복 네트워크 요청 - 지도와
하단 목록의 선택 상태 일치 - 위치 권한 거부 및 위치 조회 실패 - 다수
마커 렌더링에 따른 성능 저하

## 2. 아키텍처

  구성                역할
  ------------------- ---------------------------------
  Map UI              지도 렌더링 및 제스처
  Camera State        중심 좌표, 확대 수준, 이동 상태
  Marker Data         장소 정보
  Cluster Manager     가까운 마커 그룹화
  Location Provider   현재 위치
  ViewModel           장소 목록, 선택 상태
  Overlay UI          검색, 필터, 하단 목록

``` text
Repository
    |
    v
ViewModel ----> 장소 목록 / 선택 ID
    |
    v
Compose Screen
    +---- GoogleMap
    |       +---- Markers
    |       +---- Clusters
    |       +---- Camera
    +---- Overlay UI
            +---- 검색 / 필터 / 상세 카드
```

ViewModel은 장소 데이터와 사용자 의도를 관리하고, 지도 카메라처럼 UI에
종속된 객체는 Composable에서 관리하는 편이 좋다.

## 3. 의존성 설정

``` kotlin
dependencies {
    implementation("com.google.maps.android:maps-compose:<maps-compose-version>")
    implementation("com.google.android.gms:play-services-maps:<maps-sdk-version>")
    implementation("com.google.android.gms:play-services-location:<location-version>")
}
```

현재 위치 기능을 사용하지 않으면 Location 라이브러리는 생략할 수 있다.
Maps Compose의 클러스터링 API는 버전에 따라 패키지와 시그니처가 달라질
수 있으므로 적용 버전의 공식 문서를 확인한다.

### Version Catalog

``` toml
[versions]
maps-compose = "<maps-compose-version>"
maps-sdk = "<maps-sdk-version>"
location = "<location-version>"

[libraries]
maps-compose = { module = "com.google.maps.android:maps-compose", version.ref = "maps-compose" }
maps-sdk = { module = "com.google.android.gms:play-services-maps", version.ref = "maps-sdk" }
location = { module = "com.google.android.gms:play-services-location", version.ref = "location" }
```

## 4. API 키 설정

Google Cloud Console에서 프로젝트를 선택하고 Maps SDK for Android를
활성화한 뒤 API 키를 발급한다.

1.  Google Cloud 프로젝트 생성 또는 선택
2.  Maps SDK for Android 활성화
3.  API 키 발급
4.  패키지명과 SHA-1 지문으로 앱 제한 설정
5.  API 제한 설정
6.  개발·스테이징·운영 키 분리

`AndroidManifest.xml`:

``` xml
<application ...>
    <meta-data
        android:name="com.google.android.geo.API_KEY"
        android:value="${MAPS_API_KEY}" />
</application>
```

Gradle placeholder나 CI 환경 변수를 통해 주입한다. 키를 소스 코드나 Git
저장소에 직접 커밋하지 않는다. 지도가 표시되지 않으면 API 활성화, 키
제한, 결제 계정, 네트워크 상태를 확인한다.

## 5. 기본 지도

``` kotlin
@Composable
fun BasicMapScreen() {
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(
            LatLng(37.5665, 126.9780),
            12f
        )
    }

    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraPositionState
    )
}
```

서울 시청 주변을 초기 위치로 표시하는 예제다.

  API                             역할
  ------------------------------- -------------------------------
  `GoogleMap`                     지도 표시
  `rememberCameraPositionState`   카메라 상태 유지
  `CameraPosition`                중심 좌표, 확대, 기울기, 방향
  `LatLng`                        위도·경도
  `MapProperties`                 지도 유형, 확대 제한
  `MapUiSettings`                 기본 컨트롤 설정

## 6. 지도 속성

``` kotlin
@Composable
fun ConfigurableMap() {
    val cameraState = rememberCameraPositionState()

    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraState,
        properties = MapProperties(
            mapType = MapType.NORMAL,
            minZoomPreference = 5f,
            maxZoomPreference = 18f
        ),
        uiSettings = MapUiSettings(
            zoomControlsEnabled = false,
            compassEnabled = true,
            myLocationButtonEnabled = false,
            mapToolbarEnabled = false
        )
    )
}
```

`isMyLocationEnabled`를 true로 설정하기 전에는 위치 권한을 확인해야
한다. 권한 확인 없이 활성화하면 런타임 예외가 발생할 수 있다.

## 7. 마커 표시

``` kotlin
data class Place(
    val id: String,
    val name: String,
    val latitude: Double,
    val longitude: Double
) {
    val position: LatLng
        get() = LatLng(latitude, longitude)
}
```

``` kotlin
@Composable
fun PlaceMarkers(
    places: List<Place>,
    selectedId: String?,
    onSelected: (Place) -> Unit
) {
    places.forEach { place ->
        key(place.id) {
            Marker(
                state = rememberUpdatedMarkerState(place.position),
                title = place.name,
                snippet = if (place.id == selectedId) "선택된 장소" else null,
                zIndex = if (place.id == selectedId) 1f else 0f,
                onClick = {
                    onSelected(place)
                    true
                }
            )
        }
    }
}
```

마커 클릭 시 선택 ID를 갱신하고 선택 마커의 아이콘, zIndex, 상세 카드
등을 함께 변경한다. 선택 여부를 색상만으로 구분하지 말고 아이콘 모양이나
크기도 함께 활용한다.

## 8. 마커 클러스터링

장소가 많으면 마커가 서로 겹쳐 개별 선택이 어려워진다. 클러스터링은
가까운 마커를 그룹으로 묶고 지도 확대 수준에 따라 개별 마커로 분리하는
방식이다.

### ClusterItem 모델

``` kotlin
data class PlaceClusterItem(
    val place: Place
) : ClusterItem {
    override fun getPosition(): LatLng = place.position
    override fun getTitle(): String = place.name
    override fun getSnippet(): String = "장소 정보"
    override fun getZIndex(): Float = 0f
}
```

### Clustering 예시

``` kotlin
@Composable
fun PlaceClustering(
    places: List<Place>,
    onPlaceClick: (Place) -> Unit
) {
    val items = remember(places) {
        places.map(::PlaceClusterItem)
    }

    Clustering(
        items = items,
        onClusterItemClick = { item ->
            onPlaceClick(item.place)
            true
        }
    )
}
```

위 코드는 Maps Compose 클러스터링 API를 사용하는 개념 예시다.
`ClusterItem` 구현 방식, import, `Clustering` 콜백 시그니처는 버전에
따라 달라질 수 있으므로 프로젝트에서 사용하는 버전의 공식 문서를
기준으로 조정한다.

### 클러스터 클릭

클러스터를 클릭하면 그룹에 속한 장소가 잘 보이도록 카메라를 확대하거나
영역에 맞춘다.

``` kotlin
val bounds = LatLngBounds.builder().apply {
    cluster.items.forEach { item ->
        include(item.position)
    }
}.build()
```

계산한 bounds를 `CameraUpdateFactory.newLatLngBounds()`에 전달한다.
카메라 애니메이션은 코루틴 스코프에서 실행하고 지도 크기와 padding을
반영한다.

클러스터 UI에는 그룹 개수, 선택된 장소 포함 여부, 확대 수준을 반영한다.
숫자와 아이콘의 대비 및 터치 영역도 확보한다.

## 9. 카메라 제어

`CameraPosition`의 주요 속성:

  속성        의미
  ----------- ------------------
  `target`    카메라 중심 좌표
  `zoom`      확대 수준
  `tilt`      지도 기울기
  `bearing`   지도 회전 방향

### 특정 좌표로 이동

``` kotlin
@Composable
fun MoveCamera(target: LatLng) {
    val cameraState = rememberCameraPositionState()

    LaunchedEffect(target) {
        cameraState.animate(
            update = CameraUpdateFactory.newLatLngZoom(target, 15f),
            durationMs = 700
        )
    }

    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraState
    )
}
```

`animate()`는 suspend 함수이므로 `LaunchedEffect` 또는 코루틴 스코프에서
호출한다.

``` kotlin
// 즉시 이동
cameraState.move(
    CameraUpdateFactory.newLatLng(target)
)

// 부드러운 이동
cameraState.animate(
    CameraUpdateFactory.newLatLngZoom(target, 15f)
)
```

  방식          특징            사용 사례
  ------------- --------------- ----------------------
  `move()`      즉시 변경       초기화, 명시적 리셋
  `animate()`   부드러운 이동   장소 선택, 검색 결과

### 여러 장소가 보이도록 영역 맞추기

``` kotlin
fun createBounds(places: List<Place>): LatLngBounds =
    LatLngBounds.builder().apply {
        places.forEach { include(it.position) }
    }.build()
```

``` kotlin
cameraState.animate(
    CameraUpdateFactory.newLatLngBounds(
        createBounds(places),
        80
    )
)
```

장소가 0개 또는 1개일 때는 별도 처리한다. 지도 레이아웃이 준비되기 전
bounds 이동을 실행하지 않도록 한다.

## 10. 카메라 이벤트

카메라 이동이 끝난 시점에 중심 좌표와 확대 수준을 확인하면 주변 장소
검색에 활용할 수 있다.

``` kotlin
LaunchedEffect(cameraPositionState) {
    snapshotFlow { cameraPositionState.isMoving }
        .distinctUntilChanged()
        .filter { moving -> !moving }
        .collect {
            val position = cameraPositionState.position
            onCameraIdle(position.target, position.zoom)
        }
}
```

초기 진입 시에도 idle 상태가 관찰될 수 있으므로 초기 이벤트를 무시할지
결정한다.

주변 장소 검색 시에는 다음을 고려한다.

-   카메라가 멈춘 뒤 debounce 적용
-   동일 검색 영역 중복 요청 방지
-   이전 검색 요청 취소
-   확대 수준에 따른 검색 반경 조정
-   네트워크 오류 및 로딩 상태 처리

카메라가 움직일 때마다 API를 호출하지 말고 이동이 끝난 시점에 요청하는
것이 효율적이다.

## 11. 현재 위치와 권한

Manifest 권한:

``` xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

대략적인 위치만으로 충분하다면 `ACCESS_COARSE_LOCATION`을 우선 고려한다.

### 권한 확인

``` kotlin
fun hasLocationPermission(context: Context): Boolean {
    val fine = ContextCompat.checkSelfPermission(
        context,
        Manifest.permission.ACCESS_FINE_LOCATION
    ) == PackageManager.PERMISSION_GRANTED

    val coarse = ContextCompat.checkSelfPermission(
        context,
        Manifest.permission.ACCESS_COARSE_LOCATION
    ) == PackageManager.PERMISSION_GRANTED

    return fine || coarse
}
```

### Compose 권한 요청

``` kotlin
@Composable
fun LocationPermissionButton(
    onResult: (Boolean) -> Unit
) {
    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { result ->
        onResult(result.values.any { it })
    }

    Button(onClick = {
        launcher.launch(
            arrayOf(
                Manifest.permission.ACCESS_FINE_LOCATION,
                Manifest.permission.ACCESS_COARSE_LOCATION
            )
        )
    }) {
        Text("현재 위치 사용")
    }
}
```

권한이 확인된 경우에만 내 위치 레이어를 활성화한다.

``` kotlin
GoogleMap(
    properties = MapProperties(
        isMyLocationEnabled = hasPermission
    ),
    uiSettings = MapUiSettings(
        myLocationButtonEnabled = hasPermission
    )
)
```

권한 허용이 실제 위치 확보를 보장하지는 않는다. 위치 서비스가 꺼져
있거나 조회에 실패할 수 있으므로 위치 데이터 상태를 별도로 관리한다.

현재 위치가 준비되면 다음과 같이 이동할 수 있다.

``` kotlin
LaunchedEffect(currentLocation) {
    currentLocation?.let { location ->
        cameraPositionState.animate(
            CameraUpdateFactory.newLatLngZoom(
                LatLng(location.latitude, location.longitude),
                15f
            )
        )
    }
}
```

위치 조회는 Fused Location Provider 등 위치 제공 API에서 수행하고, 지도
UI는 좌표를 표시하는 역할에 집중한다.

## 12. 지도와 목록 연동

지도와 하단 목록은 동일한 선택 상태를 공유해야 한다.

``` text
마커 클릭 -> selectedPlaceId 변경
           -> 선택 마커 스타일 변경
           -> 하단 장소 카드 갱신

목록 클릭 -> selectedPlaceId 변경
           -> 지도 카메라 이동
           -> 선택 마커 스타일 변경
```

``` kotlin
data class MapUiState(
    val places: List<Place> = emptyList(),
    val selectedPlaceId: String? = null,
    val isLoading: Boolean = false,
    val errorMessage: String? = null
)
```

``` kotlin
class MapViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(MapUiState())
    val uiState = _uiState.asStateFlow()

    fun selectPlace(id: String?) {
        _uiState.update { it.copy(selectedPlaceId = id) }
    }
}
```

선택 상태는 장소 객체 전체보다 ID로 관리하는 것이 좋다. 서버에서 장소가
갱신되어도 선택 대상을 안정적으로 식별할 수 있다.

목록 클릭 시 `rememberCoroutineScope`로 카메라 이동을 실행할 수 있다.

``` kotlin
val scope = rememberCoroutineScope()

scope.launch {
    cameraPositionState.animate(
        CameraUpdateFactory.newLatLngZoom(place.position, 15f)
    )
}
```

## 13. 성능 최적화

1.  마커 데이터가 바뀌지 않으면 새 목록을 반복 생성하지 않는다.
2.  장소 ID를 기준으로 안정적인 key를 사용한다.
3.  화면에 필요한 범위의 데이터만 가져온다.
4.  마커가 많으면 클러스터링을 적용한다.
5.  카메라 이벤트에서 과도한 네트워크 요청을 발생시키지 않는다.
6.  지도 위 Compose 오버레이를 지나치게 복잡하게 만들지 않는다.
7.  커스텀 마커 이미지의 크기와 개수를 관리한다.

### 지도 영역 기반 조회

``` kotlin
data class MapViewport(
    val northEast: LatLng,
    val southWest: LatLng,
    val zoom: Float
)
```

카메라가 멈춘 뒤 viewport를 서버에 전달하면 현재 지도에 필요한 범위의
데이터만 조회할 수 있다.

### 마커 목록 안정화

``` kotlin
val clusterItems = remember(places) {
    places.map(::PlaceClusterItem)
}
```

`places`가 매 recomposition마다 새 인스턴스로 만들어지면 `remember`의
효과가 줄어든다. ViewModel에서 안정적인 상태를 제공하고 데이터가 실제로
바뀔 때 갱신한다.

## 14. 예외 처리

  상황                 권장 처리
  -------------------- --------------------------------------
  API 키 오류          설정 오류 안내 및 로그 확인
  네트워크 연결 없음   지도 타일 오류 가능성 안내
  위치 권한 거부       지도는 표시하고 위치 기능만 비활성화
  위치 서비스 꺼짐     위치 설정 안내
  위치 조회 실패       기본 카메라 위치 유지
  장소 데이터 없음     빈 상태 UI
  잘못된 좌표          마커 제외 및 로깅
  마커 과다            클러스터링 또는 영역별 조회

``` kotlin
fun Place.hasValidCoordinates(): Boolean {
    return latitude in -90.0..90.0 &&
        longitude in -180.0..180.0
}
```

권한이 거부되더라도 지도 자체를 사용할 수 있다면 지도 표시를 막지
않는다. 현재 위치 기능만 비활성화하고 필요한 시점에 권한 이유를
설명한다.

## 15. 테스트와 디버깅

  시나리오           기대 결과
  ------------------ --------------------------------------
  지도 첫 진입       초기 위치 표시
  마커 클릭          장소 선택 상태 반영
  클러스터 클릭      그룹 내 장소가 잘 보이도록 확대
  목록 항목 클릭     해당 장소로 카메라 이동
  지도 드래그        이동 후 필요한 데이터 갱신
  위치 권한 거부     지도는 표시되고 위치 기능만 비활성화
  위치 서비스 꺼짐   안내 메시지 표시
  장소 목록 없음     빈 상태 표시
  잘못된 좌표        해당 마커 제외
  네트워크 끊김      앱이 비정상 종료되지 않음

디버깅 시 Logcat의 Maps SDK 오류, API 키 제한, SHA-1 지문,
에뮬레이터·실기기 위치 서비스, 카메라 좌표 및 마커 개수를 확인한다.

## 16. 전체 예제 및 체크리스트

``` kotlin
@Composable
fun PlaceMapScreen(
    places: List<Place>,
    selectedPlaceId: String?,
    onPlaceSelected: (String) -> Unit
) {
    val cameraState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(
            LatLng(37.5665, 126.9780),
            12f
        )
    }

    val clusterItems = remember(places) {
        places
            .filter { it.hasValidCoordinates() }
            .map(::PlaceClusterItem)
    }

    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraState
    ) {
        Clustering(
            items = clusterItems,
            onClusterItemClick = { item ->
                onPlaceSelected(item.place.id)
                true
            }
        )
    }

    val selectedPlace = places.firstOrNull {
        it.id == selectedPlaceId
    }

    LaunchedEffect(selectedPlace?.id) {
        selectedPlace?.let { place ->
            cameraState.animate(
                CameraUpdateFactory.newLatLngZoom(place.position, 15f)
            )
        }
    }
}
```

이 예제는 지도, 클러스터, 선택 상태 및 카메라 이동의 기본 연결을
보여준다. 실제 서비스에서는 선택 마커의 시각적 표현, 클러스터 클릭 확대,
지도 영역 기반 조회, 로딩 및 오류 UI를 추가한다.

### 체크리스트

**설정** - \[ \] Maps Compose 및 Maps SDK 의존성을 추가했다. - \[ \]
Google Cloud에서 Maps SDK for Android를 활성화했다. - \[ \] API 키를
환경별로 분리하고 앱 제한을 설정했다. - \[ \] 운영 키를 저장소에
커밋하지 않았다.

**지도 UI** - \[ \] 초기 카메라 위치와 확대 수준을 정의했다. - \[ \]
지도 컨트롤 노출 여부를 결정했다. - \[ \] 지도 위 오버레이와 제스처
영역을 정리했다. - \[ \] 로딩 및 오류 상태를 처리했다.

**마커와 클러스터** - \[ \] 마커 데이터에 안정적인 ID가 있다. - \[ \]
잘못된 좌표를 필터링한다. - \[ \] 마커 클릭 시 선택 상태가 갱신된다. -
\[ \] 마커가 많은 화면에 클러스터링을 적용했다. - \[ \] 클러스터 클릭 시
적절한 확대 동작을 제공한다.

**카메라** - \[ \] `CameraPositionState`를 화면에서 관리한다. - \[ \]
`move`와 `animate`의 목적을 구분했다. - \[ \] 여러 장소를 표시할 때
bounds 이동을 고려했다. - \[ \] 카메라 idle 시점에 주변 데이터를
조회한다. - \[ \] 중복 요청과 불필요한 이동을 방지한다.

**위치 및 검증** - \[ \] 필요한 위치 권한만 요청한다. - \[ \] 권한 거부
상태에서도 지도 사용이 가능하다. - \[ \] 위치 서비스 비활성화와 조회
실패를 처리한다. - \[ \] 실제 기기에서 마커·클러스터·카메라 성능을
확인했다.

------------------------------------------------------------------------

## 정리

1.  **Maps Compose**로 지도와 마커를 선언형으로 구성한다.
2.  **Cluster API**로 밀집된 마커를 그룹화한다.
3.  **CameraPositionState**로 카메라 위치와 애니메이션을 제어한다.
4.  **카메라 idle 이벤트**를 기준으로 주변 장소 데이터를 조회한다.
5.  **ViewModel**은 장소와 선택 상태를 관리하고 카메라 동작은 UI
    계층에서 수행한다.
6.  권한 거부, 네트워크 오류, 잘못된 좌표를 고려해 예외 상황을 처리한다.

장소가 많은 화면에서는 클러스터링과 영역 기반 데이터 조회를 함께
적용하고, 지도와 목록이 동일한 선택 상태를 공유하도록 설계하는 것이
중요하다.
