# CameraX & QR Scanning

Jetpack Compose와 CameraX, ML Kit를 이용한 카메라 프리뷰, 사진 촬영,
QR 코드 인식 기능 구현 실무 가이드입니다.

## 목차

1. 개요
2. 아키텍처
3. Gradle 의존성 설정
4. 카메라 권한 처리
5. Compose에서 PreviewView 표시
6. CameraProvider와 Lifecycle 바인딩
7. ImageCapture 촬영 및 저장
8. ML Kit Barcode Scanner 설정
9. ImageAnalysis 프레임 처리
10. QR 코드 결과 추출과 이벤트 전달
11. ImageProxy와 스레드 관리
12. 중복 인식 방지와 스캔 UX
13. 프리뷰·촬영·분석 동시 사용
14. 화면 종료·재시작·오류 처리
15. 테스트와 성능 최적화
16. 전체 예제 및 체크리스트

------------------------------------------------------------------------

---

## 1. 개요

카메라 화면은 화면 렌더링, 카메라 세션, 이미지 분석을 분리해서 설계한다.

| 구성 요소 | 역할 |
|---|---|
| Compose UI | 프리뷰 컨테이너, 촬영 버튼, 결과 표시 |
| `PreviewView` | CameraX 프리뷰 렌더링 |
| `ProcessCameraProvider` | UseCase를 Lifecycle에 바인딩 |
| `Preview` | 실시간 카메라 화면 |
| `ImageCapture` | 정지 이미지 촬영 |
| `ImageAnalysis` | 프레임을 Analyzer에 전달 |
| ML Kit `BarcodeScanner` | QR/바코드 인식 |
| ViewModel | 화면 상태와 비즈니스 이벤트 관리 |

```text
Camera device
  ├─ Preview ───────────────> PreviewView ──> Compose UI
  ├─ ImageCapture ──────────> Photo file / URI
  └─ ImageAnalysis
       └─ ImageProxy -> InputImage -> ML Kit BarcodeScanner
                                      └─ QR value -> ViewModel -> UI
```

프리뷰 렌더링과 이미지 분석은 서로 다른 UseCase다. 모든 분석 프레임을 Compose 상태로 올리지 말고 인식 결과처럼 의미 있는 값만 UI에 전달한다.

권장 책임 분리:
- UI: 사용자 입력과 상태 렌더링
- Camera controller/session: UseCase 구성 및 바인딩
- Analyzer: `ImageProxy`를 ML Kit 입력으로 변환
- ViewModel: 결과 검증, 중복 처리, 화면 상태 관리

카메라 객체를 ViewModel에 직접 보관하기보다는 Lifecycle을 아는 UI 계층 또는 별도 세션 객체가 관리하도록 한다.

## 2. 아키텍처

CameraX는 카메라 작업을 UseCase 단위로 구성한다.

| UseCase | 용도 | 주요 API |
|---|---|---|
| `Preview` | 실시간 영상 표시 | `setSurfaceProvider()` |
| `ImageCapture` | 사진 촬영 | `takePicture()` |
| `ImageAnalysis` | 프레임 분석 | `setAnalyzer()` |
| `VideoCapture` | 동영상 녹화 | `Recorder`, `VideoCapture` |

이번 구현은 `Preview`, `ImageCapture`, `ImageAnalysis`를 함께 사용한다.

주요 클래스:
- `ProcessCameraProvider`: 카메라 제공자. UseCase를 Lifecycle에 바인딩한다.
- `CameraSelector`: 전면/후면 카메라 선택
- `PreviewView`: 프리뷰 View
- `ImageProxy`: CameraX가 Analyzer에 전달하는 프레임 래퍼
- `Camera`: 줌, torch 등 카메라 제어

## 3. Gradle 의존성 설정

2026-12-27 기준 AndroidX CameraX 안정화 버전은 `1.6.2`로 안내되어 있다. 모든 CameraX artifact 버전을 동일하게 맞추고, 최신 값은 [CameraX 릴리스 노트](https://developer.android.com/jetpack/androidx/releases/camera)에서 확인한다.

`gradle/libs.versions.toml`

```toml
[versions]
camerax = "1.6.2"
mlkit-barcode = "17.3.0"

[libraries]
androidx-camera-core = { module = "androidx.camera:camera-core", version.ref = "camerax" }
androidx-camera-camera2 = { module = "androidx.camera:camera-camera2", version.ref = "camerax" }
androidx-camera-lifecycle = { module = "androidx.camera:camera-lifecycle", version.ref = "camerax" }
androidx-camera-view = { module = "androidx.camera:camera-view", version.ref = "camerax" }
mlkit-barcode = { module = "com.google.mlkit:barcode-scanning", version.ref = "mlkit-barcode" }
```

`app/build.gradle.kts`

```kotlin
dependencies {
    implementation(libs.androidx.camera.core)
    implementation(libs.androidx.camera.camera2)
    implementation(libs.androidx.camera.lifecycle)
    implementation(libs.androidx.camera.view)

    // 모델을 앱에 포함하는 번들 방식
    implementation(libs.mlkit.barcode)
}
```

### ML Kit 모델 제공 방식

| 방식 | 의존성 | 특징 |
|---|---|---|
| 번들 | `com.google.mlkit:barcode-scanning` | 모델 포함, 최초 실행부터 사용 가능, 앱 용량 증가 |
| Play services 기반 | `com.google.android.gms:play-services-mlkit-barcode-scanning` | 앱 용량 절감, 모델/서비스 준비 상태 고려 |

두 방식을 동시에 추가하지 않는다. 오프라인 또는 최초 실행부터 즉시 스캔해야 한다면 번들 방식을 검토한다. 앱 용량이 중요하고 Play services 환경을 전제로 할 수 있다면 언번들 방식을 검토한다. 자세한 내용은 [ML Kit Barcode Scanning Android 가이드](https://developers.google.com/ml-kit/vision/barcode-scanning/android)를 참고한다.

## 4. 카메라 권한 처리

카메라 사용에는 `CAMERA` 런타임 권한이 필요하다.

`AndroidManifest.xml`

```xml
<uses-permission android:name="android.permission.CAMERA" />

<uses-feature
    android:name="android.hardware.camera.any"
    android:required="false" />
```

카메라가 앱의 필수 기능이면 `required="true"`를 고려한다. 카메라가 없어도 앱의 다른 기능을 사용할 수 있다면 `false`가 적합할 수 있다.

Compose 권한 요청 예시:

```kotlin
@Composable
fun CameraPermissionGate(
    content: @Composable () -> Unit
) {
    val context = LocalContext.current
    var hasPermission by remember {
        mutableStateOf(
            ContextCompat.checkSelfPermission(
                context,
                Manifest.permission.CAMERA
            ) == PackageManager.PERMISSION_GRANTED
        )
    }

    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted -> hasPermission = granted }

    LaunchedEffect(Unit) {
        if (!hasPermission) launcher.launch(Manifest.permission.CAMERA)
    }

    if (hasPermission) {
        content()
    } else {
        PermissionRequiredContent(
            onRequestPermission = {
                launcher.launch(Manifest.permission.CAMERA)
            }
        )
    }
}
```

`PermissionRequiredContent`는 프로젝트에서 구현할 안내 UI다.

권한 UX 체크:
- 권한이 필요한 이유를 요청 전에 설명한다.
- 거부 시 빈 화면이나 앱 종료로 끝내지 않는다.
- 영구 거부에 가까운 상태라면 앱 설정으로 이동하는 안내를 제공한다.
- 설정에서 권한을 허용하고 돌아왔을 때 카메라가 다시 시작되는지 확인한다.
- `ON_RESUME` 복귀 시 권한 상태를 다시 확인한다.

## 5. Compose에서 PreviewView 표시

`PreviewView`는 Android View이므로 Compose에서는 `AndroidView`로 감싼다.

```kotlin
@Composable
fun CameraPreview(
    modifier: Modifier = Modifier,
    onPreviewViewCreated: (PreviewView) -> Unit
) {
    AndroidView(
        modifier = modifier,
        factory = { context ->
            PreviewView(context).apply {
                scaleType = PreviewView.ScaleType.FILL_CENTER
                implementationMode = PreviewView.ImplementationMode.COMPATIBLE
                onPreviewViewCreated(this)
            }
        }
    )
}
```

- `FILL_CENTER`: 화면을 채우지만 일부 영역이 잘릴 수 있다.
- `FIT_CENTER`: 전체 영상을 표시하지만 남는 영역이 생길 수 있다.
- `PERFORMANCE`: 가능한 경우 성능 우선 렌더링 경로
- `COMPATIBLE`: Texture 기반 경로로 일부 View 변환/겹침 구성의 호환성에 유리할 수 있음

오버레이는 `Box`로 프리뷰 위에 배치한다.

```kotlin
Box(Modifier.fillMaxSize()) {
    CameraPreview(
        modifier = Modifier.fillMaxSize(),
        onPreviewViewCreated = onPreviewViewCreated
    )
    ScanGuideOverlay(Modifier.align(Alignment.Center))
}
```

스캔 가이드는 시각적 표시일 뿐 분석 영역을 자동으로 제한하지 않는다. 분석 ROI를 적용하려면 이미지 좌표와 PreviewView 좌표의 변환을 별도로 구현해야 한다.

## 6. CameraProvider와 Lifecycle 바인딩

`ProcessCameraProvider`를 비동기로 가져온 뒤 UseCase를 Lifecycle에 바인딩한다.

```kotlin
fun bindCamera(
    context: Context,
    lifecycleOwner: LifecycleOwner,
    previewView: PreviewView,
    analyzer: ImageAnalysis.Analyzer,
    analysisExecutor: Executor,
    onReady: (ImageCapture) -> Unit,
    onError: (Throwable) -> Unit
) {
    val providerFuture = ProcessCameraProvider.getInstance(context)

    providerFuture.addListener({
        try {
            val cameraProvider = providerFuture.get()

            val preview = Preview.Builder().build().also {
                it.surfaceProvider = previewView.surfaceProvider
            }

            val imageCapture = ImageCapture.Builder()
                .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
                .build()

            val imageAnalysis = ImageAnalysis.Builder()
                .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
                .build()
                .also { it.setAnalyzer(analysisExecutor, analyzer) }

            cameraProvider.unbindAll()
            cameraProvider.bindToLifecycle(
                lifecycleOwner,
                CameraSelector.DEFAULT_BACK_CAMERA,
                preview,
                imageCapture,
                imageAnalysis
            )
            onReady(imageCapture)
        } catch (error: Exception) {
            onError(error)
        }
    }, ContextCompat.getMainExecutor(context))
}
```

실무 주의사항:
1. `Executors.newSingleThreadExecutor()`를 재구성 때마다 만들지 않는다.
2. Executor 소유권을 명확히 하고 세션 종료 시 `shutdown()`한다.
3. `unbindAll()`은 같은 Provider를 공유하는 다른 카메라 UseCase도 해제할 수 있다. 앱 구조에 맞게 해당 세션의 UseCase만 `unbind()`하는 방식을 고려한다.
4. 바인딩 완료 전 촬영 버튼을 비활성화한다.
5. 이전 Analyzer와 Executor가 남지 않도록 세션의 시작/종료를 한 객체가 관리한다.

권장 형태는 `CameraSession` 또는 `CameraController`가 Provider, UseCase, Executor를 소유하고 `start()`/`close()`를 제공하는 구조다. 카메라 수명은 Lifecycle에 연결하고, Analyzer/Executor/Scanner 수명은 직접 정리한다.

## 7. ImageCapture 촬영 및 저장

`ImageCapture`는 분석 프레임과 별개로 정지 이미지를 촬영한다.

```kotlin
fun takePhoto(
    imageCapture: ImageCapture,
    outputFile: File,
    executor: Executor,
    onSaved: (Uri) -> Unit,
    onError: (ImageCaptureException) -> Unit
) {
    val outputOptions = ImageCapture.OutputFileOptions.Builder(outputFile).build()

    imageCapture.takePicture(
        outputOptions,
        executor,
        object : ImageCapture.OnImageSavedCallback {
            override fun onImageSaved(
                outputFileResults: ImageCapture.OutputFileResults
            ) {
                val uri = outputFileResults.savedUri ?: Uri.fromFile(outputFile)
                onSaved(uri)
            }

            override fun onError(exception: ImageCaptureException) {
                onError(exception)
            }
        }
    )
}
```

앱 전용 파일 만들기:

```kotlin
fun createPhotoFile(context: Context): File {
    val directory = File(context.filesDir, "camera").apply {
        if (!exists()) mkdirs()
    }
    return File(directory, "IMG_${System.currentTimeMillis()}.jpg")
}
```

앱 내부 파일은 앱 전용이다. 갤러리 노출이 필요하면 MediaStore에 저장하고, 다른 앱과 공유할 때는 `FileProvider` URI를 사용한다.

촬영 모드:
- `CAPTURE_MODE_MINIMIZE_LATENCY`: 촬영 반응 속도 우선
- `CAPTURE_MODE_MAXIMIZE_QUALITY`: 이미지 품질 우선

촬영 중에는 별도 상태로 연속 탭을 막고 성공/실패를 사용자에게 표시한다.

## 8. ML Kit Barcode Scanner 설정

QR만 인식하도록 포맷을 제한한다.

```kotlin
val options = BarcodeScannerOptions.Builder()
    .setBarcodeFormats(Barcode.FORMAT_QR_CODE)
    .build()

val barcodeScanner = BarcodeScanning.getClient(options)
```

여러 포맷이 필요하면 필요한 것만 나열한다.

```kotlin
val options = BarcodeScannerOptions.Builder()
    .setBarcodeFormats(
        Barcode.FORMAT_QR_CODE,
        Barcode.FORMAT_CODE_128,
        Barcode.FORMAT_EAN_13
    )
    .build()
```

주요 결과 필드:
- `rawValue`: 디코딩된 원본 문자열
- `displayValue`: 표시용 문자열
- `format`: QR, EAN 등 포맷
- `boundingBox`, `cornerPoints`: 이미지 내 위치 정보

QR 내용은 신뢰할 수 없는 외부 입력으로 취급한다. URL 자동 실행, 딥링크 이동, 결제/로그인 처리 전에 허용 스킴·도메인·형식을 검증한다.

## 9. ImageAnalysis 프레임 처리

`ImageAnalysis`가 카메라 프레임을 Analyzer에 전달한다.

```kotlin
class QrCodeAnalyzer(
    private val scanner: BarcodeScanner,
    private val onQrCodeDetected: (String) -> Unit
) : ImageAnalysis.Analyzer {

    @OptIn(ExperimentalGetImage::class)
    override fun analyze(imageProxy: ImageProxy) {
        val mediaImage = imageProxy.image
        if (mediaImage == null) {
            imageProxy.close()
            return
        }

        try {
            val inputImage = InputImage.fromMediaImage(
                mediaImage,
                imageProxy.imageInfo.rotationDegrees
            )

            scanner.process(inputImage)
                .addOnSuccessListener { barcodes ->
                    val value = barcodes.firstNotNullOfOrNull {
                        it.rawValue?.takeIf(String::isNotBlank)
                    }
                    if (value != null) onQrCodeDetected(value)
                }
                .addOnFailureListener {
                    // 필요 시 오류 로깅
                }
                .addOnCompleteListener {
                    imageProxy.close()
                }
        } catch (error: Exception) {
            imageProxy.close()
            // 필요 시 오류 로깅
        }
    }
}
```

### 가장 중요한 규칙: ImageProxy.close()

`imageProxy.close()`는 분석이 끝난 뒤 반드시 호출한다. 닫지 않으면 프레임 버퍼가 반환되지 않아 분석이 멈추거나 프리뷰가 지연될 수 있다.

- ML Kit 작업 시작 직후 닫으면 안 된다. ML Kit가 `mediaImage`를 처리하기 전에 프레임이 반환될 수 있다.
- Task 완료 콜백에서 닫는다.
- `imageProxy.image == null`인 경로도 즉시 닫는다.
- Task를 만들기 전 동기 예외가 발생하는 경로도 닫는다.

### Backpressure 전략

```kotlin
ImageAnalysis.Builder()
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
    .build()
```

- `STRATEGY_KEEP_ONLY_LATEST`: 분석 중 새 프레임이 오면 오래된 대기 프레임을 버리고 최신 프레임을 유지한다. 실시간 스캔에 일반적으로 적합하다.
- `STRATEGY_BLOCK_PRODUCER`: 분석이 밀리면 생산 측에 backpressure를 전달한다. 프리뷰에도 영향을 줄 수 있어 신중히 사용한다.

## 10. QR 코드 결과 추출과 이벤트 전달

Analyzer에서 UI를 직접 조작하지 않는다. 결과를 콜백으로 전달하고 ViewModel이 상태를 관리한다.

```kotlin
data class QrScanUiState(
    val isCameraReady: Boolean = false,
    val scannedValue: String? = null,
    val errorMessage: String? = null,
    val isScanPaused: Boolean = false
)

class QrScanViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(QrScanUiState())
    val uiState: StateFlow<QrScanUiState> = _uiState.asStateFlow()

    fun onQrDetected(value: String) {
        if (value.isBlank() || _uiState.value.scannedValue != null) return
        _uiState.update {
            it.copy(scannedValue = value, isScanPaused = true)
        }
    }

    fun resetScan() {
        _uiState.update {
            it.copy(scannedValue = null, isScanPaused = false, errorMessage = null)
        }
    }

    fun onCameraReady() {
        _uiState.update { it.copy(isCameraReady = true) }
    }

    fun onCameraError(message: String) {
        _uiState.update {
            it.copy(isCameraReady = false, errorMessage = message)
        }
    }
}
```

상태와 일회성 이벤트를 구분한다.
- 계속 표시할 스캔 결과: `StateFlow`
- 토스트/네비게이션처럼 한 번 처리할 이벤트: `SharedFlow` 또는 Channel
- 실제 카메라 세션: Lifecycle에 연결된 UI/컨트롤러가 소유

## 11. ImageProxy와 스레드 관리

카메라 분석에서 흔한 문제는 프레임 해제 누락과 메인 스레드 작업이다.

원칙:
1. `imageProxy.image`가 null인지 확인한다.
2. `imageInfo.rotationDegrees`를 전달한다.
3. ML Kit Task가 끝날 때까지 ImageProxy를 유지한다.
4. 성공/실패와 관계없이 완료 콜백에서 닫는다.
5. 동기 예외 경로에서도 close가 보장되게 한다.

Analyzer는 전용 단일 스레드 Executor에서 실행하는 것이 관리하기 쉽다.

```kotlin
private val analysisExecutor = Executors.newSingleThreadExecutor()
imageAnalysis.setAnalyzer(analysisExecutor, analyzer)

// 세션 종료 시
imageAnalysis.clearAnalyzer()
analysisExecutor.shutdown()
```

Executor를 종료한 뒤 같은 객체를 재사용하지 않는다. 재진입 시 새 Executor를 만들거나 세션 객체를 새로 생성한다. `BarcodeScanner`도 소유 객체가 종료될 때 `scanner.close()`한다.

## 12. 중복 인식 방지와 스캔 UX

QR이 프레임 안에 계속 보이면 같은 결과가 반복 전달된다.

### 1회 스캔 잠금

```kotlin
private val scanLocked = AtomicBoolean(false)

fun onDetected(value: String) {
    if (!scanLocked.compareAndSet(false, true)) return
    onQrCodeDetected(value)
}

fun resumeScanning() {
    scanLocked.set(false)
}
```

여러 프레임에서 콜백이 발생해도 최초 결과만 통과시킨다.

### 일정 시간 내 동일 값 무시

```kotlin
class DuplicateFilter(
    private val intervalMs: Long = 1_500L
) {
    private var lastValue: String? = null
    private var lastDetectedAt: Long = 0L

    @Synchronized
    fun shouldAccept(
        value: String,
        now: Long = SystemClock.elapsedRealtime()
    ): Boolean {
        val duplicate = value == lastValue && now - lastDetectedAt < intervalMs
        if (duplicate) return false
        lastValue = value
        lastDetectedAt = now
        return true
    }
}
```

시간 간격 계산에는 벽시계 변경 영향을 받지 않는 `SystemClock.elapsedRealtime()`을 사용한다.

UX 권장:
- 스캔 중: “QR 코드를 사각형 안에 맞춰 주세요.”
- 인식 성공: 진동/사운드/시각 피드백
- 결과 확인: 인식 문자열과 후속 액션 분리
- 재스캔: 명확한 버튼 제공
- 어두운 환경: Torch 토글
- 작은 QR: 줌 기능
- 업무 검증 실패: 인식 실패와 구분해 안내

## 13. 프리뷰·촬영·분석 동시 사용

세 UseCase를 같은 Lifecycle에 바인딩하면 프리뷰를 보여주면서 QR을 분석하고 사진도 촬영할 수 있다.

```kotlin
val preview = Preview.Builder().build()
val imageCapture = ImageCapture.Builder().build()
val imageAnalysis = ImageAnalysis.Builder()
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
    .build()

cameraProvider.bindToLifecycle(
    lifecycleOwner,
    CameraSelector.DEFAULT_BACK_CAMERA,
    preview,
    imageCapture,
    imageAnalysis
)
```

기기마다 지원하는 UseCase·해상도 조합이 다를 수 있다. 높은 해상도를 세 UseCase에 동시에 요구하면 바인딩 실패나 성능 저하가 생길 수 있다. QR 분석은 인식에 충분한 해상도를 기준으로 하고 사진 촬영 품질은 별도 요구사항으로 판단한다.

### ResolutionSelector 예시

```kotlin
val resolutionSelector = ResolutionSelector.Builder()
    .setAspectRatioStrategy(
        AspectRatioStrategy.RATIO_16_9_FALLBACK_AUTO_STRATEGY
    )
    .setResolutionStrategy(
        ResolutionStrategy(
            Size(1280, 720),
            ResolutionStrategy.FALLBACK_RULE_CLOSEST_LOWER
        )
    )
    .build()

val imageAnalysis = ImageAnalysis.Builder()
    .setResolutionSelector(resolutionSelector)
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
    .build()
```

CameraX 버전에 따라 해상도 설정 API의 권장 방식이나 deprecated 여부가 달라질 수 있으므로 최신 API Reference를 확인한다. 바인딩 실패 시 해상도 또는 UseCase 조합을 낮춰 재시도하는 정책을 고려한다.

## 14. 화면 종료·재시작·오류 처리

`bindToLifecycle()`은 Lifecycle이 활성 상태가 아닐 때 UseCase를 자동으로 중지·재개한다. 하지만 Analyzer, Executor, Scanner 등 별도 리소스는 직접 정리해야 한다.

주요 오류와 대응:

| 상황 | 가능한 원인 | 대응 |
|---|---|---|
| 권한 거부 | 사용자 거부, 설정 변경 | 권한 안내 UI |
| 바인딩 실패 | 기기 지원 조합, 카메라 점유 | 해상도/UseCase 조정 |
| 프리뷰 검은 화면 | Surface 연결, Lifecycle 문제 | PreviewView 및 바인딩 확인 |
| QR 미인식 | 초점, 거리, 조명, 낮은 해상도 | 가이드·줌·조명 안내 |
| 분석 정지 | `ImageProxy.close()` 누락 | 모든 경로에서 close 보장 |
| 중복 결과 | QR이 프레임에 계속 존재 | lock/debounce |
| 복귀 후 미동작 | 권한/세션 재연결 문제 | ON_RESUME 상태 재확인 |

앱 백그라운드 복귀 시 권한 상태, executor 종료 여부, 세션 재생성 여부를 확인한다. 이미 shutdown된 Executor에 Analyzer를 재등록하지 않는다.

## 15. 테스트와 성능 최적화

카메라 기능은 에뮬레이터만으로 검증하기 어렵다. 실제 기기와 다양한 조명·QR 크기·방향에서 테스트한다.

| 영역 | 테스트 |
|---|---|
| 권한 | 최초 허용, 거부, 설정에서 허용, 재진입 |
| 프리뷰 | 최초 표시, 화면 회전, 백그라운드 복귀 |
| QR | 정상/손상/작은 QR, 화면 가장자리 QR |
| 포맷 | QR 외 바코드가 무시되는지 |
| 중복 | 같은 QR이 여러 프레임에서 반복 검출되는지 |
| 촬영 | 촬영 성공, 저장 실패, 연속 탭 |
| 리소스 | 화면 이동 후 카메라/Executor/Scanner 해제 |
| 기기 | 저사양, 제조사별 카메라, 전면/후면 |

성능 최적화:
1. 필요한 Barcode format만 활성화한다.
2. `STRATEGY_KEEP_ONLY_LATEST`를 사용한다.
3. 분석 해상도를 과도하게 높이지 않는다.
4. 프레임마다 객체나 Executor를 생성하지 않는다.
5. ML Kit 처리는 Analyzer 전용 Executor에서 진행한다.
6. 결과 확정 후 분석을 잠그거나 일시 중지한다.
7. UI에는 필요한 결과만 전달한다.
8. 불필요한 Compose 재구성을 피한다.
9. 실제 기기에서 발열·배터리·인식 지연을 측정한다.

로그 지표:
- 카메라 바인딩 성공/실패
- 프레임 분석 소요 시간
- QR 최초 인식까지 걸린 시간
- 분석 실패 횟수
- 화면 진입/종료 후 리소스 정리 여부

QR 원문에는 개인정보나 인증 토큰이 포함될 수 있으므로 운영 로그에 원문 전체를 남기지 않는다.

## 16. 전체 예제 및 체크리스트

### Analyzer 통합 예제

```kotlin
class MlKitQrAnalyzer(
    private val scanner: BarcodeScanner,
    private val onResult: (String) -> Unit
) : ImageAnalysis.Analyzer {

    private val delivered = AtomicBoolean(false)

    @OptIn(ExperimentalGetImage::class)
    override fun analyze(imageProxy: ImageProxy) {
        if (delivered.get()) {
            imageProxy.close()
            return
        }

        val mediaImage = imageProxy.image
        if (mediaImage == null) {
            imageProxy.close()
            return
        }

        try {
            val inputImage = InputImage.fromMediaImage(
                mediaImage,
                imageProxy.imageInfo.rotationDegrees
            )

            scanner.process(inputImage)
                .addOnSuccessListener { barcodes ->
                    val value = barcodes.firstNotNullOfOrNull {
                        it.rawValue?.takeIf(String::isNotBlank)
                    }
                    if (value != null && delivered.compareAndSet(false, true)) {
                        onResult(value)
                    }
                }
                .addOnCompleteListener {
                    imageProxy.close()
                }
        } catch (error: Exception) {
            imageProxy.close()
        }
    }

    fun reset() {
        delivered.set(false)
    }
}
```

### Scanner 생성

```kotlin
fun createQrScanner(): BarcodeScanner {
    val options = BarcodeScannerOptions.Builder()
        .setBarcodeFormats(Barcode.FORMAT_QR_CODE)
        .build()
    return BarcodeScanning.getClient(options)
}
```

### Compose 화면 골격

```kotlin
@Composable
fun QrCameraScreen(
    onQrDetected: (String) -> Unit,
    onCapture: (ImageCapture) -> Unit
) {
    val scanner = remember { createQrScanner() }
    val analyzer = remember(scanner) {
        MlKitQrAnalyzer(scanner, onQrDetected)
    }
    var imageCapture by remember { mutableStateOf<ImageCapture?>(null) }

    DisposableEffect(scanner) {
        onDispose { scanner.close() }
    }

    Box(Modifier.fillMaxSize()) {
        AndroidView(
            modifier = Modifier.fillMaxSize(),
            factory = { context ->
                PreviewView(context).apply {
                    scaleType = PreviewView.ScaleType.FILL_CENTER
                }
            }
        )

        // PreviewView 생성 후 CameraProvider를 획득하고
        // Preview / ImageCapture / ImageAnalysis를 bindToLifecycle() 한다.

        Button(
            modifier = Modifier.align(Alignment.BottomCenter),
            enabled = imageCapture != null,
            onClick = { imageCapture?.let(onCapture) }
        ) {
            Text("촬영")
        }
    }
}
```

이 코드는 UI 배치와 객체 수명 예시다. 완성된 화면에서는 `PreviewView`가 생성된 시점에 CameraProvider를 획득하고 세 UseCase를 바인딩해야 한다. 세션을 재구성마다 중복 생성하지 않도록 `CameraSession`/`CameraController`로 분리하는 것을 권장한다.

### 최종 구현 체크리스트

**설정**
- [ ] CameraX artifact 버전을 동일하게 맞췄다.
- [ ] ML Kit 번들/언번들 방식을 선택했다.
- [ ] Manifest에 카메라 권한을 선언했다.

**권한과 프리뷰**
- [ ] 최초 권한 요청과 거부 UI가 있다.
- [ ] PreviewView를 Compose에 연결했다.
- [ ] Lifecycle에 UseCase를 바인딩했다.
- [ ] 화면 이탈/복귀에서 카메라가 정상 동작한다.

**촬영**
- [ ] ImageCapture를 구성했다.
- [ ] 저장 위치와 URI 공개 정책을 정했다.
- [ ] 촬영 중 연속 입력을 방지한다.
- [ ] 저장 실패를 사용자에게 안내한다.

**QR 분석**
- [ ] 필요한 Barcode format만 지정했다.
- [ ] ImageAnalysis에 Analyzer를 연결했다.
- [ ] 회전값을 InputImage에 전달한다.
- [ ] 모든 경로에서 ImageProxy를 닫는다.
- [ ] 중복 인식 방지 정책을 구현했다.
- [ ] QR 결과를 검증한 뒤 업무 로직에 전달한다.

**리소스와 품질**
- [ ] Executor를 세션 종료 시 정리한다.
- [ ] BarcodeScanner를 소유 범위에 맞게 닫는다.
- [ ] 실제 기기에서 성능과 발열을 확인했다.
- [ ] QR 원문이나 민감한 값을 로그에 남기지 않는다.

---

## 참고 자료

- [CameraX 개요 및 개발 가이드](https://developer.android.com/media/camera/camerax)
- [CameraX 릴리스 노트 및 버전](https://developer.android.com/jetpack/androidx/releases/camera)
- [ML Kit Barcode Scanning for Android](https://developers.google.com/ml-kit/vision/barcode-scanning/android)
- [CameraX 코드 샘플](https://github.com/android/camera-samples)

> 버전 참고: 이 문서는 2026-12-27 기준 공개된 공식 문서를 참고했다. CameraX는 artifact별 릴리스 상태가 바뀔 수 있고 ML Kit 의존성은 번들/언번들 선택에 따라 달라진다. 프로젝트 적용 전 공식 릴리스 노트와 API Reference에서 현재 버전, deprecated API, 최소 SDK 요구사항을 다시 확인한다.
