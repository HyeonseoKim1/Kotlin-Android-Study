# Image Loading & Caching

> Jetpack Compose에서 Coil을 활용해 이미지 로딩, 메모리·디스크 캐시,
> 프리페치를 설계하는 실무 가이드입니다.

## 목차

1.  개요
2.  이미지 로딩 구조
3.  Coil 의존성 설정
4.  ImageLoader 구성
5.  AsyncImage 기본 사용
6.  로딩·성공·실패 상태 처리
7.  이미지 크기와 메모리 사용량
8.  메모리 캐시
9.  디스크 캐시
10. 캐시 정책과 키 설계
11. LazyList 이미지 최적화
12. 이미지 프리페치
13. 썸네일과 원본 이미지 전략
14. 성능 측정과 디버깅
15. 흔한 실수와 주의사항
16. 실무 적용 예제 및 체크리스트

------------------------------------------------------------------------

## 1. 개요

이미지는 네트워크 요청, 디코딩, 메모리 점유가 함께 발생하는 리소스다.
특히 목록 화면에서 이미지가 많거나 빠르게 스크롤하면 다음 문제가 생길 수
있다.

-   이미지가 늦게 나타나거나 깜빡인다.
-   화면 재진입 때 같은 이미지를 다시 다운로드한다.
-   스크롤 중 프레임 드롭이 발생한다.
-   작은 영역에 큰 원본 이미지를 디코딩해 메모리를 낭비한다.
-   화면 이동 때 불필요한 네트워크 요청이 반복된다.

최적화의 핵심은 라이브러리 적용 자체가 아니라 이미지 크기, 캐시 정책,
요청 시점, 목록 구조를 함께 설계하는 것이다.

## 2. 이미지 로딩 구조

일반적인 이미지 로딩 흐름은 다음과 같다.

1.  Compose UI가 이미지 요청을 생성한다.
2.  Coil이 메모리 캐시를 확인한다.
3.  메모리 캐시에 없으면 디스크 캐시를 확인한다.
4.  디스크 캐시에도 없으면 네트워크에서 데이터를 가져온다.
5.  이미지를 디코딩하고 필요한 크기로 변환한다.
6.  결과를 캐시에 저장하고 UI에 표시한다.

``` text
Compose UI
    |
    v
ImageRequest
    |
    v
Memory Cache ---- hit ----> Display
    |
   miss
    v
Disk Cache ------ hit ----> Decode / Display
    |
   miss
    v
Network
    |
    v
Decode / Transform
    |
    +----> Memory Cache
    |
    +----> Disk Cache
    |
    v
Display
```

위 흐름은 기본적인 이해를 위한 개념도다. 요청 옵션과 네트워크 캐시
정책에 따라 실제 경로는 달라질 수 있다.

  -----------------------------------------------------------------------
  구분              저장 위치         특징              앱 재시작 후
  ----------------- ----------------- ----------------- -----------------
  메모리 캐시       RAM               접근 속도가 빠름  일반적으로
                                                        유지되지 않음

  디스크 캐시       내부 저장소       메모리보다        유지될 수 있음
                                      느리지만 용량이   
                                      큼                

  HTTP 캐시         네트워크          서버 응답 헤더와  정책에 따라 유지
                    스택/디스크       검증 정책의 영향  
  -----------------------------------------------------------------------

Coil의 메모리·디스크 캐시와 HTTP 캐시는 서로 다른 계층이다. 서버의
`Cache-Control`, `ETag` 등의 응답 정책도 네트워크 재사용에 영향을 준다.

## 3. Coil 의존성 설정

아래 예시는 Coil 3 계열 기준이다. 프로젝트에서는 사용하는 Coil 버전을
모든 Coil 모듈에 동일하게 맞춘다.

``` kotlin
dependencies {
    implementation("io.coil-kt.coil3:coil-compose:<coil-version>")
    implementation("io.coil-kt.coil3:coil-network-okhttp:<coil-version>")
}
```

Coil 3에서는 네트워크 모듈을 별도로 추가해야 HTTP 요청을 처리할 수 있다.
OkHttp 외 다른 네트워크 엔진을 사용한다면 해당 엔진에 맞는 모듈을
선택한다.

### Version Catalog 예시

``` toml
[versions]
coil = "<coil-version>"

[libraries]
coil-compose = {
    module = "io.coil-kt.coil3:coil-compose",
    version.ref = "coil"
}
coil-network-okhttp = {
    module = "io.coil-kt.coil3:coil-network-okhttp",
    version.ref = "coil"
}
```

``` kotlin
dependencies {
    implementation(libs.coil.compose)
    implementation(libs.coil.network.okhttp)
}
```

실제 버전은 프로젝트의 Kotlin, Compose, Android Gradle Plugin 호환성과
Coil 릴리스 정보를 확인해 결정한다.

## 4. ImageLoader 구성

`ImageLoader`는 이미지 요청을 실행하고 캐시를 관리하는 핵심 객체다. 공통
캐시 크기와 요청 정책을 관리하려면 앱 전역에서 하나의 로더를 공유하는
구성이 유용하다.

``` kotlin
class App : Application() {

    override fun onCreate() {
        super.onCreate()

        val imageLoader = ImageLoader.Builder(this)
            .memoryCache {
                MemoryCache.Builder(this)
                    .maxSizePercent(0.25)
                    .build()
            }
            .diskCache {
                DiskCache.Builder()
                    .directory(cacheDir.resolve("image_cache"))
                    .maxSizePercent(0.02)
                    .build()
            }
            .build()

        SingletonImageLoader.setSafe { imageLoader }
    }
}
```

`SingletonImageLoader.setSafe`는 이미 설정된 싱글턴 로더를 덮어쓰지 않는
방식이다. 로더 초기화 시점과 테스트 환경에서의 교체 정책도 고려한다.

### Application 등록

``` xml
<application
    android:name=".App"
    ... >
</application>
```

  -----------------------------------------------------------------------
  설정                    의미                    고려 사항
  ----------------------- ----------------------- -----------------------
  `maxSizePercent`        캐시 최대 사용 비율     저사양 기기와 앱의
                                                  메모리 사용량

  `maxSizeBytes`          캐시 최대 크기          예측 가능한 상한이
                                                  필요할 때

  `directory`             디스크 캐시 경로        앱 캐시 디렉터리 권장

  `ImageLoader` 개수      요청·캐시 관리 단위     일반적으로 앱 전역 공유
  -----------------------------------------------------------------------

캐시 크기를 무조건 크게 설정하는 것은 좋지 않다. 이미지가 많은 화면인지,
앱이 다른 메모리 집약 기능을 사용하는지, 저사양 기기를 지원해야 하는지에
따라 조정한다.

## 5. AsyncImage 기본 사용

Compose에서는 `AsyncImage`를 사용하는 것이 가장 간단하다.

``` kotlin
@Composable
fun ProfileImage(
    imageUrl: String,
    modifier: Modifier = Modifier
) {
    AsyncImage(
        model = imageUrl,
        contentDescription = "프로필 이미지",
        contentScale = ContentScale.Crop,
        modifier = modifier
            .size(64.dp)
            .clip(CircleShape)
    )
}
```

  속성                   설명
  ---------------------- ----------------------------------
  `model`                URL, 리소스 또는 `ImageRequest`
  `contentDescription`   접근성 설명
  `contentScale`         이미지가 영역에 배치되는 방식
  `placeholder`          로딩 중 표시할 이미지
  `error`                로딩 실패 시 표시할 이미지
  `fallback`             모델이 null인 경우 표시할 이미지
  `onLoading`            로딩 상태 콜백
  `onSuccess`            성공 상태 콜백
  `onError`              실패 상태 콜백

장식 목적의 이미지라면 `contentDescription = null`을 사용한다. 의미가
있는 이미지라면 내용을 설명하는 문구를 제공한다.

## 6. 로딩·성공·실패 상태 처리

네트워크 이미지에는 로딩과 실패가 발생할 수 있으므로 상태별 UI를
정의한다.

### Placeholder와 error

``` kotlin
@Composable
fun ContentThumbnail(
    imageUrl: String?,
    modifier: Modifier = Modifier
) {
    AsyncImage(
        model = imageUrl,
        contentDescription = null,
        placeholder = painterResource(R.drawable.image_placeholder),
        error = painterResource(R.drawable.image_error),
        fallback = painterResource(R.drawable.image_placeholder),
        contentScale = ContentScale.Crop,
        modifier = modifier
            .fillMaxWidth()
            .aspectRatio(16f / 9f)
            .clip(RoundedCornerShape(12.dp))
    )
}
```

### 상태별 UI 구성

``` kotlin
@Composable
fun NetworkImage(
    imageUrl: String,
    modifier: Modifier = Modifier
) {
    SubcomposeAsyncImage(
        model = imageUrl,
        contentDescription = null,
        modifier = modifier,
        contentScale = ContentScale.Crop
    ) {
        when (painter.state) {
            is AsyncImagePainter.State.Loading -> {
                Box(
                    modifier = Modifier.fillMaxSize(),
                    contentAlignment = Alignment.Center
                ) {
                    CircularProgressIndicator()
                }
            }

            is AsyncImagePainter.State.Error -> {
                Image(
                    painter = painterResource(R.drawable.image_error),
                    contentDescription = "이미지를 불러오지 못했습니다."
                )
            }

            else -> SubcomposeAsyncImageContent()
        }
    }
}
```

`SubcomposeAsyncImage`는 상태별 콘텐츠를 유연하게 구성할 수 있지만 일반
`AsyncImage`보다 서브컴포지션 비용이 추가될 수 있다. 모든 이미지에
적용하기보다는 상태 UI가 꼭 필요한 곳에 사용한다.

## 7. 이미지 크기와 메모리 사용량

이미지 성능에서 중요한 요소는 원본 파일 용량뿐 아니라 디코딩 후 비트맵의
크기다.

예를 들어 4000 × 3000 크기의 ARGB 이미지가 메모리에 올라오면 대략 다음과
같은 메모리를 사용할 수 있다.

``` text
4000 × 3000 × 4 bytes
= 48,000,000 bytes
≈ 45.8 MiB
```

실제 사용량은 디코딩 형식과 구현에 따라 달라질 수 있지만, 작은 UI 영역에
큰 이미지를 그대로 디코딩하면 메모리 낭비가 커진다.

### 표시 크기에 맞춰 요청하기

``` kotlin
@Composable
fun ArticleImage(imageUrl: String) {
    val context = LocalContext.current

    val request = remember(imageUrl) {
        ImageRequest.Builder(context)
            .data(imageUrl)
            .size(720, 480)
            .crossfade(true)
            .build()
    }

    AsyncImage(
        model = request,
        contentDescription = null,
        contentScale = ContentScale.Crop,
        modifier = Modifier
            .fillMaxWidth()
            .height(180.dp)
    )
}
```

`size()` 값은 픽셀 단위다. 화면 밀도와 실제 표시 크기를 고려해 요청
크기를 정한다. Coil이 UI의 크기 제약을 기반으로 크기를 결정하도록 맡기는
것도 좋은 기본 전략이다.

-   목록 썸네일: 목록에서 표시하는 크기에 맞는 이미지
-   상세 화면: 상세 화면에 필요한 해상도
-   프로필 이미지: 작은 정사각형 또는 원형 썸네일
-   확대 보기: 확대 동작이 있을 때만 더 큰 원본 요청

서버가 썸네일 URL이나 이미지 리사이즈 파라미터를 제공한다면 함께
활용한다.

## 8. 메모리 캐시

메모리 캐시는 디코딩된 이미지를 RAM에 보관해 같은 이미지를 빠르게 다시
표시하기 위한 캐시다.

-   접근 속도가 빠르다.
-   화면 이동이나 목록 재진입 시 표시가 빨라질 수 있다.
-   메모리 압박이 발생하면 캐시 항목이 제거될 수 있다.
-   앱 프로세스가 종료되면 일반적으로 유지되지 않는다.

``` kotlin
val imageLoader = ImageLoader.Builder(context)
    .memoryCache {
        MemoryCache.Builder(context)
            .maxSizeBytes(50 * 1024 * 1024)
            .build()
    }
    .build()
```

기기 메모리의 일정 비율을 사용하도록 설정할 수도 있다.

``` kotlin
.memoryCache {
    MemoryCache.Builder(context)
        .maxSizePercent(0.20)
        .build()
}
```

특정 요청에서 메모리 캐시를 비활성화하려면 다음과 같이 설정한다.

``` kotlin
val request = ImageRequest.Builder(context)
    .data(imageUrl)
    .memoryCachePolicy(CachePolicy.DISABLED)
    .build()
```

일반적인 목록 이미지에는 메모리 캐시를 유지하는 편이 유리하다. 매번 최신
데이터가 반드시 필요한 특수 사례에서만 비활성화를 검토한다.

## 9. 디스크 캐시

디스크 캐시는 이미지 데이터를 앱 내부 저장소에 보관해 앱 재실행 후에도
재사용할 수 있도록 돕는다.

-   메모리 캐시보다 느리지만 더 많은 데이터를 보관할 수 있다.
-   앱 프로세스가 종료되어도 캐시가 남을 수 있다.
-   저장 공간이 부족하거나 캐시 용량을 초과하면 항목이 제거될 수 있다.
-   영구 저장소가 아니므로 캐시가 항상 존재한다고 가정하면 안 된다.

``` kotlin
val imageLoader = ImageLoader.Builder(context)
    .diskCache {
        DiskCache.Builder()
            .directory(context.cacheDir.resolve("images"))
            .maxSizeBytes(200L * 1024 * 1024)
            .build()
    }
    .build()
```

요청별 디스크 캐시 정책은 다음과 같이 지정할 수 있다.

``` kotlin
val request = ImageRequest.Builder(context)
    .data(imageUrl)
    .diskCachePolicy(CachePolicy.ENABLED)
    .build()
```

  정책             읽기   쓰기
  -------------- ------ ------
  `ENABLED`        허용   허용
  `READ_ONLY`      허용   차단
  `WRITE_ONLY`     차단   허용
  `DISABLED`       차단   차단

메모리 캐시에도 유사한 정책을 적용할 수 있다. 이미지의 성격과 최신성
요구사항에 맞게 선택한다.

## 10. 캐시 정책과 키 설계

캐시가 제대로 동작하려면 동일한 이미지가 일관된 키로 식별되어야 한다.

일반적으로 요청 데이터(URL 등)를 기반으로 캐시가 식별된다. 동일 URL이
항상 동일 이미지를 반환한다면 기본 동작만으로 충분할 수 있다. 반대로
URL은 그대로인데 이미지 내용이 바뀐다면 오래된 이미지가 표시될 수 있다.

### 캐시 키 직접 지정

``` kotlin
val request = ImageRequest.Builder(context)
    .data(imageUrl)
    .memoryCacheKey("profile:$userId:$imageVersion")
    .diskCacheKey("profile:$userId:$imageVersion")
    .build()
```

다음 상황에서 버전 기반 키를 고려한다.

-   사용자가 프로필 이미지를 변경한다.
-   같은 경로의 이미지 파일이 서버에서 교체된다.
-   콘텐츠 이미지가 수정될 수 있다.
-   사용자나 테넌트에 따라 이미지가 달라진다.

### URL 버전 관리

``` text
/images/profile/123?v=1
/images/profile/123?v=2
```

이미지 변경 시 URL 또는 버전 값이 달라지도록 설계하면 오래된 캐시를
자연스럽게 회피할 수 있다.

인증이 필요한 이미지라면 사용자 전환 시 캐시가 다른 사용자에게 노출되지
않도록 주의한다. URL이나 캐시 키에 비밀 토큰을 무분별하게 넣지 말고
로그에도 민감한 값을 남기지 않는다.

## 11. LazyList 이미지 최적화

`LazyColumn`과 `LazyVerticalGrid`에서는 화면에 보이는 항목과 가까운
항목을 효율적으로 로딩해야 한다.

``` kotlin
@Composable
fun PhotoList(photos: List<Photo>) {
    LazyColumn {
        items(
            items = photos,
            key = { it.id }
        ) { photo ->
            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(12.dp),
                verticalAlignment = Alignment.CenterVertically
            ) {
                AsyncImage(
                    model = photo.thumbnailUrl,
                    contentDescription = null,
                    contentScale = ContentScale.Crop,
                    modifier = Modifier
                        .size(72.dp)
                        .clip(RoundedCornerShape(8.dp))
                )

                Text(
                    text = photo.title,
                    modifier = Modifier.padding(start = 12.dp)
                )
            }
        }
    }
}
```

``` kotlin
data class Photo(
    val id: String,
    val title: String,
    val thumbnailUrl: String
)
```

최적화 포인트:

1.  `items`에 안정적인 `key`를 지정한다.
2.  목록에는 원본보다 썸네일 URL을 우선 사용한다.
3.  이미지 영역의 크기를 미리 확보해 레이아웃 변화를 줄인다.
4.  스크롤 중 불필요한 애니메이션을 남발하지 않는다.
5.  동일 URL과 요청 옵션을 일관되게 유지한다.
6.  아이템마다 별도의 `ImageLoader`를 만들지 않는다.

## 12. 이미지 프리페치

프리페치는 사용자가 실제로 이미지를 보기 전에 미리 요청해 캐시에
준비하는 방식이다. 사용자가 목록을 아래로 스크롤할 가능성이 높다면 현재
보이는 항목 다음의 이미지를 미리 로딩할 수 있다.

### ImageLoader로 프리페치

``` kotlin
suspend fun prefetchImage(
    imageLoader: ImageLoader,
    context: Context,
    imageUrl: String
) {
    val request = ImageRequest.Builder(context)
        .data(imageUrl)
        .size(360, 240)
        .memoryCachePolicy(CachePolicy.ENABLED)
        .diskCachePolicy(CachePolicy.ENABLED)
        .build()

    imageLoader.execute(request)
}
```

`execute()`는 요청 결과가 반환될 때까지 suspend되므로 호출 위치와 동시
실행 수를 관리해야 한다. 프리페치는 메인 스레드를 막지 않는 코루틴에서
수행한다.

### 여러 이미지 프리페치

``` kotlin
suspend fun prefetchImages(
    imageLoader: ImageLoader,
    context: Context,
    urls: List<String>
) = coroutineScope {
    urls
        .distinct()
        .take(5)
        .map { url ->
            async(Dispatchers.IO) {
                val request = ImageRequest.Builder(context)
                    .data(url)
                    .size(360, 240)
                    .build()

                imageLoader.execute(request)
            }
        }
        .awaitAll()
}
```

동시에 너무 많은 요청을 보내면 네트워크와 디스크 I/O가 증가할 수 있다.
실제 앱에서는 동시 요청 수와 프리페치 대상 개수를 제한한다.

### LazyList에서 다음 항목 프리페치

``` kotlin
@Composable
fun PrefetchingPhotoList(
    photos: List<Photo>,
    imageLoader: ImageLoader
) {
    val listState = rememberLazyListState()
    val context = LocalContext.current

    LaunchedEffect(listState, photos) {
        snapshotFlow {
            listState.layoutInfo.visibleItemsInfo.lastOrNull()?.index
        }
            .filterNotNull()
            .distinctUntilChanged()
            .collect { lastVisibleIndex ->
                val nextPhotos = photos
                    .drop(lastVisibleIndex + 1)
                    .take(3)

                nextPhotos.forEach { photo ->
                    val request = ImageRequest.Builder(context)
                        .data(photo.thumbnailUrl)
                        .size(360, 240)
                        .build()

                    imageLoader.enqueue(request)
                }
            }
    }

    LazyColumn(state = listState) {
        items(
            items = photos,
            key = { it.id }
        ) { photo ->
            AsyncImage(
                model = photo.thumbnailUrl,
                contentDescription = null,
                modifier = Modifier
                    .fillMaxWidth()
                    .height(180.dp),
                contentScale = ContentScale.Crop
            )
        }
    }
}
```

이 코드는 개념을 보여주는 기본 형태다. 실제 서비스에서는 다음 항목을
고려한다.

-   이미 프리페치한 URL의 중복 요청을 방지한다.
-   스크롤 방향이 바뀌면 불필요한 작업을 취소한다.
-   프리페치 요청 크기와 실제 화면 요청 크기를 일치시킨다.
-   네트워크 상태나 데이터 절약 모드에 따라 프리페치를 제한한다.
-   목록이 갱신될 때 이전 데이터의 요청이 남지 않도록 한다.

`enqueue()`는 비동기 요청을 큐에 등록한다. 프리페치 결과를 기다릴 필요가
없는 경우에 적합하다.

## 13. 썸네일과 원본 이미지 전략

목록과 상세 화면에서 동일한 원본 이미지를 무조건 사용하는 것은
비효율적일 수 있다.

  화면        권장 이미지          목적
  ----------- -------------------- ------------------------------
  목록        작은 썸네일          빠른 표시와 낮은 메모리 사용
  상세        중간 해상도          선명도와 로딩 속도 균형
  확대 보기   원본 또는 고해상도   확대 시 품질 유지
  프로필      정사각형 썸네일      반복 노출 비용 절감

``` kotlin
data class ImageResource(
    val thumbnailUrl: String,
    val detailUrl: String,
    val originalUrl: String
)
```

``` kotlin
@Composable
fun ImageListItem(image: ImageResource) {
    AsyncImage(
        model = image.thumbnailUrl,
        contentDescription = null,
        contentScale = ContentScale.Crop,
        modifier = Modifier.size(96.dp)
    )
}
```

상세 화면에서는 `detailUrl`, 확대 화면에서는 `originalUrl`을 사용한다.
서버가 이미지 변환 기능을 제공하지 않는다면 클라이언트에서 디코딩 크기를
제한한다.

## 14. 성능 측정과 디버깅

이미지 로딩 최적화는 체감만으로 판단하지 말고 실제 기기에서 확인한다.

-   최초 진입 시 이미지가 표시되기까지 걸리는 시간
-   같은 화면 재진입 시 캐시 적중 여부
-   빠른 스크롤 중 프레임 드롭 여부
-   네트워크 요청 중복 여부
-   앱 메모리 사용량과 OOM 발생 여부
-   저속 네트워크에서 placeholder가 자연스럽게 표시되는지

검증할 때는 다음 순서가 유용하다.

1.  동일 URL을 다시 요청했을 때 네트워크 요청이 발생하는지 확인한다.
2.  앱 프로세스를 재시작한 뒤 디스크 캐시가 재사용되는지 확인한다.
3.  캐시를 비운 상태와 캐시가 있는 상태를 나눠 테스트한다.
4.  작은 화면과 큰 화면에서 요청 이미지 크기가 적절한지 확인한다.
5.  이미지가 변경된 뒤 이전 캐시가 표시되지 않는지 확인한다.

이미지가 다시 보인다고 해서 항상 메모리 캐시에서 로드된 것은 아니다.
디스크 캐시, HTTP 캐시, 서버 응답 여부를 구분해서 확인해야 한다.

## 15. 흔한 실수와 주의사항

### 1) Composable마다 ImageLoader 생성

``` kotlin
// 피해야 할 패턴
@Composable
fun BadImage(url: String) {
    val context = LocalContext.current
    val imageLoader = ImageLoader(context)

    AsyncImage(
        model = url,
        imageLoader = imageLoader,
        contentDescription = null
    )
}
```

아이템마다 로더를 만들면 캐시가 분산되고 리소스 사용량이 커질 수 있다.
앱 전역 로더를 공유한다.

### 2) 작은 영역에 원본 이미지 사용

목록 썸네일에 대형 원본을 요청하면 다운로드와 디코딩 비용이 커진다. 서버
썸네일이나 적절한 요청 크기를 사용한다.

### 3) 프리페치를 과도하게 실행

화면에 보이지 않을 이미지를 너무 많이 요청하면 데이터 사용량과 메모리
사용량이 증가한다. 가까운 항목만 제한적으로 요청한다.

### 4) 캐시 키를 무조건 고정

이미지가 변경되어도 키가 같으면 오래된 이미지가 재사용될 수 있다. 이미지
버전이나 변경 가능한 URL을 키에 반영한다.

### 5) 캐시를 영구 저장소처럼 취급

디스크 캐시는 언제든 제거될 수 있다. 캐시가 없더라도 원본을 다시 요청해
정상적으로 화면을 구성할 수 있어야 한다.

### 6) 프리페치와 화면 요청 크기가 다름

프리페치 요청이 실제 표시 요청과 다른 크기나 옵션을 사용하면 동일
이미지가 별도 캐시 항목으로 저장될 수 있다. 가능한 한 요청 조건을
일치시킨다.

### 7) 실패 상태를 처리하지 않음

네트워크 오류나 잘못된 URL에서 빈 화면이 남지 않도록 placeholder와 error
UI를 제공한다.

## 16. 실무 적용 예제 및 체크리스트

### 공통 이미지 컴포넌트

``` kotlin
@Composable
fun AppImage(
    url: String?,
    contentDescription: String?,
    modifier: Modifier = Modifier,
    contentScale: ContentScale = ContentScale.Crop
) {
    AsyncImage(
        model = url,
        contentDescription = contentDescription,
        contentScale = contentScale,
        placeholder = painterResource(R.drawable.image_placeholder),
        error = painterResource(R.drawable.image_error),
        fallback = painterResource(R.drawable.image_placeholder),
        modifier = modifier
    )
}
```

### 화면 사용 예시

``` kotlin
@Composable
fun ProfileHeader(
    name: String,
    profileImageUrl: String?
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        AppImage(
            url = profileImageUrl,
            contentDescription = "$name 프로필 이미지",
            modifier = Modifier
                .size(56.dp)
                .clip(CircleShape)
        )

        Text(
            text = name,
            modifier = Modifier.padding(start = 12.dp)
        )
    }
}
```

### 적용 체크리스트

#### 의존성과 공통 설정

-   [ ] Coil 모듈 버전을 통일했다.
-   [ ] 네트워크 이미지 로딩 모듈을 추가했다.
-   [ ] 앱 전역 `ImageLoader`를 공유한다.
-   [ ] 메모리·디스크 캐시 크기를 기기 환경에 맞게 설정했다.

#### UI와 이미지 크기

-   [ ] 이미지 표시 영역의 크기를 미리 확보했다.
-   [ ] `placeholder`, `error`, `fallback`을 구분해 처리했다.
-   [ ] 의미 있는 이미지에 접근성 설명을 제공한다.
-   [ ] 목록에는 썸네일 이미지를 사용한다.

#### 캐시

-   [ ] 이미지 변경 시 캐시 무효화 전략이 있다.
-   [ ] 사용자별 이미지 캐시가 섞이지 않도록 확인했다.
-   [ ] 디스크 캐시를 영구 저장소로 가정하지 않는다.
-   [ ] 불필요하게 캐시를 비활성화하지 않는다.

#### 프리페치

-   [ ] 화면 가까이에 있는 항목만 프리페치한다.
-   [ ] 중복 요청을 제한한다.
-   [ ] 동시 요청 수를 제한한다.
-   [ ] 스크롤 방향 변경과 목록 갱신을 고려한다.
-   [ ] 데이터 절약 모드나 네트워크 상태를 고려한다.

#### 검증

-   [ ] 캐시 미적중 상태와 적중 상태를 모두 테스트했다.
-   [ ] 빠른 스크롤에서 프레임 드롭을 확인했다.
-   [ ] 저사양 기기에서 메모리 사용량을 확인했다.
-   [ ] 네트워크 오류와 잘못된 URL을 테스트했다.

------------------------------------------------------------------------

## 정리

이미지 로딩 최적화의 핵심은 무조건 캐시 용량을 키우거나 많은 이미지를
미리 받아두는 것이 아니다.

1.  **공통 ImageLoader**를 사용해 요청과 캐시를 일관되게 관리한다.
2.  **표시 크기에 맞는 이미지**를 요청해 디코딩 메모리를 줄인다.
3.  **메모리 캐시와 디스크 캐시**를 이미지 특성에 맞게 활용한다.
4.  **버전이 포함된 캐시 키**로 이미지 변경에 대응한다.
5.  **제한적인 프리페치**로 스크롤 중 이미지 표시 지연을 줄인다.
6.  실제 기기에서 네트워크 요청, 메모리, 스크롤 성능을 검증한다.

목록 화면이 많은 앱에서는 썸네일 전략, 안정적인 캐시 키, 적절한 프리페치
범위를 함께 설계하는 것이 효과적이다.
