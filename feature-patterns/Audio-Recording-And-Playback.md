# Audio Recording & Playback

마이크 녹음, 포그라운드 서비스, Media3 재생 및 백그라운드 오디오 처리
실무 가이드입니다.

## 목차

1.  개요 및 전체 구조
2.  Android 오디오 구성 요소
3.  Gradle 의존성 및 프로젝트 설정
4.  마이크 권한과 개인정보 보호
5.  녹음 방식 선택: MediaRecorder와 AudioRecord
6.  MediaRecorder로 음성 녹음
7.  AudioRecord로 PCM 데이터 처리
8.  포그라운드 서비스와 마이크 녹음
9.  서비스 생명주기 및 녹음 상태 관리
10. Media3와 ExoPlayer 구성
11. 오디오 재생 및 플레이어 제어
12. 백그라운드 재생과 MediaSessionService
13. 알림·미디어 컨트롤·오디오 포커스
14. 파일 저장, URI 및 미디어 관리
15. 오류 처리·테스트·성능 최적화
16. 통합 예제 및 체크리스트

------------------------------------------------------------------------

## 1. 개요 및 전체 구조

Android 음성 기능은 녹음과 재생으로 나뉜다.

-   **녹음**: 마이크 입력을 파일 또는 PCM 데이터로 저장한다.
-   **재생**: 저장된 오디오나 네트워크 오디오를 디코딩해 출력한다.
-   **백그라운드 처리**: 화면이 보이지 않아도 작업을 유지해야 한다면
    서비스, 알림, 권한 정책을 고려한다.

  기능               주요 구성 요소          담당
  ------------------ ----------------------- ----------------------------
  파일 녹음          `MediaRecorder`         인코딩 및 파일 저장
  원시 오디오 입력   `AudioRecord`           PCM 버퍼 처리
  백그라운드 녹음    Foreground Service      화면 밖 마이크 사용
  오디오 재생        Media3 `ExoPlayer`      디코딩 및 재생
  백그라운드 재생    `MediaSessionService`   플레이어 수명주기
  외부 제어          `MediaSession`          알림·잠금 화면·이어폰 제어

``` text
Compose UI
 ├─ 녹음 시작 → RecordingService → MediaRecorder / AudioRecord → Audio file
 └─ 재생 시작 → PlaybackService → ExoPlayer → MediaSession
                                      ├─ Notification
                                      ├─ Lock screen
                                      └─ Bluetooth / headset controls
```

녹음과 재생은 권한 및 수명주기 요구사항이 다르다. 가능하면 각각의 책임을
분리하고 서비스 상태를 단일 진실 공급원으로 관리한다.

## 2. Android 오디오 구성 요소

### MediaRecorder와 AudioRecord

  항목          MediaRecorder          AudioRecord
  ------------- ---------------------- ----------------------------------
  목적          파일 녹음              원시 오디오 입력
  결과          인코딩된 파일          PCM 버퍼
  구현 난이도   낮음                   높음
  인코딩        API가 처리             직접 처리하거나 별도 인코더 필요
  활용          음성 메모, 강의 녹음   파형, 음성 분석, 실시간 처리

### Media3 구성 요소

  클래스                  역할
  ----------------------- --------------------------------------
  `ExoPlayer`             실제 미디어 재생
  `MediaItem`             재생할 미디어 표현
  `Player`                재생·일시정지·탐색 인터페이스
  `MediaSession`          외부 컨트롤러와 플레이어 연결
  `MediaSessionService`   백그라운드 세션과 플레이어 수명 관리
  `MediaController`       UI에서 서비스 플레이어 제어

-   파일로 바로 저장하면 `MediaRecorder`
-   PCM 샘플을 직접 처리하면 `AudioRecord`
-   앱 내 오디오 재생은 `ExoPlayer`
-   알림과 잠금 화면 제어까지 필요하면 `MediaSessionService`

## 3. Gradle 의존성 및 프로젝트 설정

Media3 모듈은 같은 버전으로 맞춘다. 아래는 버전 예시이며 적용 시 공식
릴리스 페이지에서 현재 안정화 버전을 확인한다.

`gradle/libs.versions.toml`

``` toml
[versions]
media3 = "1.8.0"

[libraries]
media3-exoplayer = { module = "androidx.media3:media3-exoplayer", version.ref = "media3" }
media3-session = { module = "androidx.media3:media3-session", version.ref = "media3" }
media3-ui = { module = "androidx.media3:media3-ui", version.ref = "media3" }
```

`app/build.gradle.kts`

``` kotlin
dependencies {
    implementation(libs.media3.exoplayer)
    implementation(libs.media3.session)
    implementation(libs.media3.ui)
}
```

`MediaRecorder`, `AudioRecord`, `AudioManager`는 Android framework
API이므로 별도 라이브러리 의존성이 필요하지 않다.

## 4. 마이크 권한과 개인정보 보호

### Manifest

``` xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MICROPHONE" />
```

마이크 녹음 서비스:

``` xml
<service
    android:name=".audio.RecordingService"
    android:exported="false"
    android:foregroundServiceType="microphone" />
```

Android 14(API 34) 이상을 대상으로 할 때 마이크 FGS 타입 권한과 런타임
`RECORD_AUDIO` 권한을 모두 확인한다. 마이크는 while-in-use 권한에
해당하므로 백그라운드에서 임의로 마이크 FGS를 시작할 수 없다.

### Compose 권한 요청

``` kotlin
@Composable
fun MicrophonePermissionGate(
    content: @Composable () -> Unit
) {
    val context = LocalContext.current
    var granted by remember {
        mutableStateOf(
            ContextCompat.checkSelfPermission(
                context,
                Manifest.permission.RECORD_AUDIO
            ) == PackageManager.PERMISSION_GRANTED
        )
    }

    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted = it }

    if (granted) {
        content()
    } else {
        Column {
            Text("음성 녹음을 위해 마이크 권한이 필요합니다.")
            Button(onClick = {
                launcher.launch(Manifest.permission.RECORD_AUDIO)
            }) {
                Text("마이크 권한 허용")
            }
        }
    }
}
```

-   기능 사용 시점에 권한을 요청한다.
-   권한이 필요한 이유를 명확히 설명한다.
-   거부 시 앱의 다른 기능은 계속 사용할 수 있도록 한다.
-   설정에서 권한을 변경하고 돌아왔을 때 다시 확인한다.
-   녹음 중임을 UI와 지속 알림으로 알린다.

## 5. 녹음 방식 선택: MediaRecorder와 AudioRecord

### MediaRecorder가 적합한 경우

-   음성 메모 및 강의 녹음
-   인코딩된 파일로 저장
-   PCM을 직접 처리할 필요가 없는 기능

### AudioRecord가 적합한 경우

-   실시간 파형 표시
-   VAD(Voice Activity Detection)
-   PCM 분석, 필터링, 별도 인코딩
-   실시간 오디오 처리

``` text
마이크 입력
 ├─ 파일로 바로 저장 → MediaRecorder
 └─ PCM 데이터 직접 처리 → AudioRecord
```

같은 마이크를 두 녹음 API로 동시에 열려고 하면 기기 및 오디오 소스에
따라 충돌할 수 있다. 하나의 녹음 경로만 활성화하도록 설계한다.

## 6. MediaRecorder로 음성 녹음

``` kotlin
class VoiceRecorder(
    private val context: Context
) {
    private var recorder: MediaRecorder? = null
    private var outputFile: File? = null

    fun start(): File {
        check(recorder == null)

        val directory = File(context.filesDir, "recordings")
            .apply { mkdirs() }
        val file = File(
            directory,
            "recording_${System.currentTimeMillis()}.m4a"
        )

        val mediaRecorder = MediaRecorder(context).apply {
            setAudioSource(MediaRecorder.AudioSource.MIC)
            setOutputFormat(MediaRecorder.OutputFormat.MPEG_4)
            setAudioEncoder(MediaRecorder.AudioEncoder.AAC)
            setAudioEncodingBitRate(128_000)
            setAudioSamplingRate(44_100)
            setOutputFile(file.absolutePath)
            prepare()
            start()
        }

        recorder = mediaRecorder
        outputFile = file
        return file
    }

    fun stop(): File? {
        val current = recorder ?: return null
        val file = outputFile
        try {
            current.stop()
            return file
        } catch (error: RuntimeException) {
            file?.delete()
            return null
        } finally {
            current.reset()
            current.release()
            recorder = null
            outputFile = null
        }
    }

    fun release() {
        recorder?.run {
            runCatching { reset() }
            release()
        }
        recorder = null
        outputFile = null
    }
}
```

### 녹음 시 주의사항

-   `prepare()` 성공 후 `start()`한다.
-   `stop()`은 녹음 중일 때만 호출한다.
-   짧은 녹음이나 오류 상황에서는 `stop()`이 예외를 던질 수 있다.
-   `release()`로 native 리소스를 해제한다.
-   임시 파일과 완료 파일의 상태를 구분한다.

  컨테이너   인코더   확장자   비고
  ---------- -------- -------- ----------------------
  MPEG-4     AAC      `.m4a`   일반적인 음성 녹음
  3GPP       AMR-NB   `.3gp`   낮은 비트레이트 음성

지원 조합은 기기별로 확인한다. 일반적인 음성 메모는 AAC/M4A를 우선
검토할 수 있다.

## 7. AudioRecord로 PCM 데이터 처리

`AudioRecord`는 인코딩 전 PCM 데이터를 읽는다. 버퍼 크기와 읽기 루프를
직접 관리해야 한다.

``` kotlin
val sampleRate = 16_000
val channelConfig = AudioFormat.CHANNEL_IN_MONO
val audioFormat = AudioFormat.ENCODING_PCM_16BIT

val minBufferSize = AudioRecord.getMinBufferSize(
    sampleRate,
    channelConfig,
    audioFormat
)
require(minBufferSize > 0)

val audioRecord = AudioRecord(
    MediaRecorder.AudioSource.MIC,
    sampleRate,
    channelConfig,
    audioFormat,
    minBufferSize * 2
)

val buffer = ShortArray(minBufferSize)
audioRecord.startRecording()

while (isRecording) {
    val readCount = audioRecord.read(
        buffer, 0, buffer.size, AudioRecord.READ_BLOCKING
    )
    if (readCount > 0) {
        processPcm(buffer, readCount)
    } else if (readCount < 0) {
        handleAudioRecordError(readCount)
        break
    }
}

audioRecord.stop()
audioRecord.release()
```

`processPcm()`과 `handleAudioRecordError()`는 앱에서 구현한다.

### 구현 주의사항

-   생성 전에 `RECORD_AUDIO` 권한을 확인한다.
-   읽기 루프를 메인 스레드에서 실행하지 않는다.
-   `read()`가 음수이면 오류 코드로 처리한다.
-   버퍼 크기는 최소 크기와 처리 지연을 함께 고려한다.
-   PCM을 WAV로 저장한다면 WAV 헤더를 직접 생성하거나 별도 인코딩한다.
-   종료 요청 시 읽기 루프가 빠져나오도록 취소 플래그와 스레드 종료
    흐름을 설계한다.

WAV는 RIFF/WAVE 헤더에 샘플레이트, 채널 수, 비트 깊이, 데이터 길이를
기록한다. 녹음 종료 시 실제 데이터 길이를 반영해 헤더를 갱신하는 방식이
일반적이다.

## 8. 포그라운드 서비스와 마이크 녹음

화면이 꺼지거나 앱이 백그라운드로 이동해도 녹음을 유지해야 한다면
Foreground Service를 사용한다.

### 권장 시작 흐름

1.  사용자가 앱 화면에서 녹음 버튼을 누른다.
2.  `RECORD_AUDIO` 권한을 확인한다.
3.  `startForegroundService()`로 서비스를 시작한다.
4.  서비스가 제한 시간 안에 `startForeground()`를 호출한다.
5.  서비스에서 녹음을 시작한다.
6.  녹음 중 지속 알림을 표시한다.

Android 14 이상에서는 마이크 FGS가 while-in-use 권한 제한을 받는다.
일반적으로 앱이 보이는 상태에서 사용자의 명시적 동작으로 서비스를
시작해야 한다.

### 서비스 시작

``` kotlin
val intent = Intent(context, RecordingService::class.java).apply {
    action = RecordingService.ACTION_START
}
ContextCompat.startForegroundService(context, intent)
```

Android 13 이상에서는 `POST_NOTIFICATIONS`도 검토한다. 알림 권한이
거부되었을 때의 FGS 알림 표시 동작을 OS 버전별로 확인한다.

## 9. 서비스 생명주기 및 녹음 상태 관리

### RecordingService 골격

``` kotlin
class RecordingService : Service() {
    private var recorder: VoiceRecorder? = null

    override fun onCreate() {
        super.onCreate()
        createNotificationChannel()
        recorder = VoiceRecorder(applicationContext)
    }

    override fun onStartCommand(
        intent: Intent?,
        flags: Int,
        startId: Int
    ): Int {
        when (intent?.action) {
            ACTION_START -> {
                startForeground(
                    NOTIFICATION_ID,
                    buildRecordingNotification()
                )
                runCatching { recorder?.start() }
                    .onFailure {
                        stopForeground(STOP_FOREGROUND_REMOVE)
                        stopSelf()
                    }
            }
            ACTION_STOP -> {
                recorder?.stop()
                stopForeground(STOP_FOREGROUND_REMOVE)
                stopSelf()
            }
        }
        return START_NOT_STICKY
    }

    override fun onDestroy() {
        recorder?.release()
        recorder = null
        super.onDestroy()
    }

    override fun onBind(intent: Intent?): IBinder? = null

    companion object {
        const val ACTION_START = "audio.action.START_RECORDING"
        const val ACTION_STOP = "audio.action.STOP_RECORDING"
        private const val NOTIFICATION_ID = 1001
    }
}
```

`createNotificationChannel()`과 `buildRecordingNotification()`은 앱에서
구현한다. 실제 구현에서는 서비스 시작 시 권한과 FGS 타입을 확인하고,
시작 실패 시 녹음 리소스와 서비스 상태를 정리한다.

### 상태 모델

``` kotlin
sealed interface RecordingState {
    data object Idle : RecordingState
    data object Starting : RecordingState
    data class Recording(val startedAt: Long) : RecordingState
    data object Stopping : RecordingState
    data class Error(val message: String) : RecordingState
}
```

서비스가 실제 녹음 상태의 원본이 되고, Binder나 `StateFlow` 등으로 UI에
전달한다. ViewModel과 서비스가 각각 녹음 상태를 독립적으로 수정하지
않도록 한다.

`START_NOT_STICKY`는 프로세스 종료 후 사용자가 시작하지 않은 녹음을 자동
재시작하지 않도록 하는 선택지다. 데이터 무결성과 제품 요구사항에 맞춰
재시작 정책을 정한다.

## 10. Media3와 ExoPlayer 구성

Media3 ExoPlayer는 로컬 파일과 네트워크 스트림을 재생할 수 있다.

``` kotlin
val player = ExoPlayer.Builder(context).build()

val mediaItem = MediaItem.fromUri(audioUri)
player.setMediaItem(mediaItem)
player.prepare()
player.play()
```

### 기본 제어

``` kotlin
player.play()
player.pause()
player.seekTo(30_000L)
player.seekToNext()
player.seekToPrevious()
player.stop()
```

`seekTo()`의 시간 단위는 밀리초다.

### Compose에서 재생 상태 관찰

``` kotlin
@Composable
fun rememberIsPlaying(player: Player): State<Boolean> {
    val state = remember(player) {
        mutableStateOf(player.isPlaying)
    }

    DisposableEffect(player) {
        val listener = object : Player.Listener {
            override fun onIsPlayingChanged(isPlaying: Boolean) {
                state.value = isPlaying
            }
        }
        player.addListener(listener)
        onDispose { player.removeListener(listener) }
    }
    return state
}
```

플레이어를 Composable 본문에서 매번 생성하지 않는다. 화면 회전과
재구성에도 중복 생성되지 않도록 소유 범위를 명확히 한다.

## 11. 오디오 재생 및 플레이어 제어

``` kotlin
@Composable
fun AudioPlayerControls(
    isPlaying: Boolean,
    onPlayPause: () -> Unit,
    onPrevious: () -> Unit,
    onNext: () -> Unit
) {
    Row(
        horizontalArrangement = Arrangement.spacedBy(16.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        IconButton(onClick = onPrevious) {
            Icon(Icons.Default.SkipPrevious, contentDescription = "이전")
        }
        IconButton(onClick = onPlayPause) {
            Icon(
                if (isPlaying) Icons.Default.Pause else Icons.Default.PlayArrow,
                contentDescription = if (isPlaying) "일시정지" else "재생"
            )
        }
        IconButton(onClick = onNext) {
            Icon(Icons.Default.SkipNext, contentDescription = "다음")
        }
    }
}
```

### 진행률 처리

``` kotlin
val duration = player.duration
val currentPosition = player.currentPosition
```

`duration`은 미디어 정보가 준비되지 않았거나 라이브 스트림인 경우
`C.TIME_UNSET`일 수 있다. 유효성 검사 후 진행률을 계산한다.

-   UI에서 현재 재생 위치를 적절한 주기로 읽는다.
-   재생 상태 변경은 `Player.Listener`로 반영한다.
-   탐색바 드래그 중에는 임시 UI 위치를 사용한다.
-   드래그 종료 시 `seekTo()`를 호출한다.
-   백그라운드 재생 중에는 서비스가 플레이어 상태를 유지한다.

## 12. 백그라운드 재생과 MediaSessionService

백그라운드 재생은 Activity나 Composable이 아니라 서비스가 ExoPlayer를
소유하도록 구성한다.

### PlaybackService

``` kotlin
class PlaybackService : MediaSessionService() {
    private var mediaSession: MediaSession? = null

    override fun onCreate() {
        super.onCreate()
        val player = ExoPlayer.Builder(this).build()
        mediaSession = MediaSession.Builder(this, player).build()
    }

    override fun onGetSession(
        controllerInfo: MediaSession.ControllerInfo
    ): MediaSession? = mediaSession

    override fun onDestroy() {
        mediaSession?.run {
            player.release()
            release()
        }
        mediaSession = null
        super.onDestroy()
    }
}
```

### Manifest

``` xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />

<service
    android:name=".audio.PlaybackService"
    android:foregroundServiceType="mediaPlayback"
    android:exported="true">
    <intent-filter>
        <action android:name="androidx.media3.session.MediaSessionService" />
    </intent-filter>
</service>
```

### MediaController 연결

``` kotlin
val sessionToken = SessionToken(
    context,
    ComponentName(context, PlaybackService::class.java)
)

val controllerFuture = MediaController.Builder(
    context,
    sessionToken
).buildAsync()
```

연결 완료 후:

``` kotlin
controller.setMediaItem(MediaItem.fromUri(audioUri))
controller.prepare()
controller.play()
```

연결 종료 시:

``` kotlin
MediaController.releaseFuture(controllerFuture)
```

Controller는 UI와 서비스 사이의 연결 객체다. 화면 재구성 때마다 연결을
만들지 않도록 수명을 관리한다.

## 13. 알림·미디어 컨트롤·오디오 포커스

### 미디어 메타데이터

``` kotlin
val mediaItem = MediaItem.Builder()
    .setUri(audioUri)
    .setMediaMetadata(
        MediaMetadata.Builder()
            .setTitle("음성 메모")
            .setArtist("내 녹음")
            .build()
    )
    .build()
```

MediaSessionService는 세션 상태와 메타데이터를 기반으로 시스템 미디어
알림 및 외부 컨트롤러 통합을 지원한다.

### 오디오 포커스

``` kotlin
val audioAttributes = AudioAttributes.Builder()
    .setUsage(C.USAGE_MEDIA)
    .setContentType(C.AUDIO_CONTENT_TYPE_SPEECH)
    .build()

player.setAudioAttributes(
    audioAttributes,
    /* handleAudioFocus = */ true
)
```

-   재생 전 적절한 오디오 포커스를 요청한다.
-   포커스 손실 시 일시정지 또는 볼륨 감소 정책을 적용한다.
-   포커스가 복구되었다고 무조건 자동 재생하지 않는다.
-   통화, 내비게이션, 다른 미디어 앱과의 상호작용을 테스트한다.
-   이어폰 분리 및 Bluetooth 출력 장치 변경을 확인한다.

녹음은 재생과 달리 다른 앱의 마이크 점유, 통화, 오디오 캡처 정책으로
입력이 제한될 수 있다. 필요하면 `AudioRecordingCallback`으로 녹음 구성
변경을 관찰한다.

## 14. 파일 저장, URI 및 미디어 관리

  위치         특징                            용도
  ------------ ------------------------------- -----------------------
  `filesDir`   앱 전용, 앱 삭제 시 제거        개인 음성 메모
  `cacheDir`   임시 파일, 시스템이 제거 가능   변환 중 임시 파일
  MediaStore   사용자 미디어 컬렉션            다른 앱·갤러리와 공유
  SAF          사용자가 저장 위치 선택         파일 내보내기

### MediaStore 저장 예시

``` kotlin
val values = ContentValues().apply {
    put(MediaStore.Audio.Media.DISPLAY_NAME, "recording.m4a")
    put(MediaStore.Audio.Media.MIME_TYPE, "audio/mp4")
    put(
        MediaStore.Audio.Media.RELATIVE_PATH,
        Environment.DIRECTORY_MUSIC + "/MyRecordings"
    )
}

val uri = contentResolver.insert(
    MediaStore.Audio.Media.EXTERNAL_CONTENT_URI,
    values
) ?: error("Unable to create media item")

contentResolver.openOutputStream(uri)?.use { output ->
    sourceFile.inputStream().use { input ->
        input.copyTo(output)
    }
}
```

실제 구현에서는 복사 실패 시 생성한 MediaStore 항목을 삭제한다. 대용량
파일은 메모리에 전체 파일을 올리지 않고 스트림 복사를 사용한다.

### URI 원칙

-   다른 앱에 `file://` URI를 직접 전달하지 않는다.
-   외부 공유에는 `content://` URI와 권한을 사용한다.
-   파일 경로 대신 URI와 메타데이터를 관리하는 방식을 검토한다.
-   재생 중인 파일을 삭제하거나 이동하지 않도록 상태를 확인한다.
-   녹음 파일의 보관·삭제·내보내기 정책을 명확히 한다.

## 15. 오류 처리·테스트·성능 최적화

  상황               원인                         대응
  ------------------ ---------------------------- ----------------------
  마이크 권한 거부   사용자 거부                  권한 안내
  녹음 시작 실패     마이크 점유, 설정 오류       예외 처리 및 정리
  `stop()` 실패      데이터 부족, 상태 오류       불완전 파일 정리
  FGS 시작 실패      백그라운드 제한 위반         사용자 동작에서 시작
  재생 실패          URI 접근 불가, 코덱 미지원   오류 상태 표시
  알림 문제          채널·권한·서비스 선언        OS별 정책 확인
  재생 끊김          네트워크·버퍼링              Media3 이벤트 관찰
  출력 없음          포커스·출력 장치 문제        오디오 라우팅 확인

### 테스트 시나리오

**녹음** - \[ \] 권한 허용·거부·설정 변경 - \[ \] 녹음 중 화면 잠금 및
백그라운드 이동 - \[ \] 알림의 녹음 상태 및 정지 액션 - \[ \] 짧은 녹음
후 정지 - \[ \] 저장 공간 부족 - \[ \] 전화 수신 및 다른 앱의 마이크
사용 - \[ \] Bluetooth 연결 상태 변경

**재생** - \[ \] 앱 화면에서 재생·일시정지 - \[ \] 화면 잠금 후 재생
지속 - \[ \] 알림과 잠금 화면 미디어 제어 - \[ \] 이어폰 버튼 및
Bluetooth 제어 - \[ \] 오디오 포커스 손실·복구 - \[ \] 파일 삭제 또는
접근 권한 상실 - \[ \] 네트워크 스트림 중단

### 최적화

1.  PCM 버퍼 크기를 실제 처리 시간에 맞춰 결정한다.
2.  오디오 읽기·쓰기를 메인 스레드에서 수행하지 않는다.
3.  `MediaRecorder`, `AudioRecord`, `ExoPlayer`를 사용 후 해제한다.
4.  서비스에서 Player를 한 번 생성해 세션과 함께 관리한다.
5.  Compose는 필요한 상태만 구독한다.
6.  진행률 갱신 주기를 지나치게 짧게 설정하지 않는다.
7.  긴 파일 복사는 스트리밍으로 처리한다.
8.  녹음 파일의 보관 정책을 명확히 한다.

## 16. 통합 예제 및 체크리스트

### 녹음 UI 상태

``` kotlin
data class RecordingUiState(
    val isRecording: Boolean = false,
    val elapsedMs: Long = 0L,
    val outputUri: Uri? = null,
    val errorMessage: String? = null
)
```

### Repository 계약

``` kotlin
interface AudioRecordingDataSource {
    fun startRecording(): Result<Unit>
    fun stopRecording(): Result<Uri>
    fun release()
}
```

구현체는 MediaRecorder 또는 AudioRecord를 소유한다. UI와 ViewModel은
Android 녹음 객체를 직접 다루지 않는다.

### ViewModel 상태 반영 예시

``` kotlin
class RecordingViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(RecordingUiState())
    val uiState = _uiState.asStateFlow()

    fun onRecordingStarted() {
        _uiState.update {
            it.copy(
                isRecording = true,
                elapsedMs = 0L,
                outputUri = null,
                errorMessage = null
            )
        }
    }

    fun onRecordingStopped(uri: Uri?) {
        _uiState.update {
            it.copy(isRecording = false, outputUri = uri)
        }
    }

    fun onRecordingError(message: String) {
        _uiState.update {
            it.copy(isRecording = false, errorMessage = message)
        }
    }
}
```

이 코드는 UI 상태 반영 예시다. 실제 녹음 시작·정지는 서비스가 담당하고,
서비스 상태를 ViewModel로 전달해 단일 진실 공급원으로 유지한다.

### 최종 체크리스트

**권한 및 서비스** - \[ \] `RECORD_AUDIO` 런타임 권한을 요청한다. - \[
\] 마이크 FGS에 `FOREGROUND_SERVICE_MICROPHONE`을 선언한다. - \[ \]
`foregroundServiceType="microphone"`을 지정한다. - \[ \] Android 버전별
FGS 시작 제한을 확인한다. - \[ \] 사용자 액션에서 녹음을 시작하고 지속
알림을 표시한다.

**녹음** - \[ \] 파일 녹음은 MediaRecorder를 우선 검토한다. - \[ \] PCM
처리가 필요할 때 AudioRecord를 사용한다. - \[ \] 녹음 상태 전이를
정의한다. - \[ \] `stop()` 예외와 불완전 파일을 처리한다. - \[ \]
`release()`가 항상 호출되도록 한다.

**재생** - \[ \] Media3 모듈 버전을 통일한다. - \[ \] ExoPlayer의
생성·해제 책임을 명확히 한다. - \[ \] 백그라운드 재생에
MediaSessionService를 사용한다. - \[ \] MediaController 연결과 해제를
관리한다. - \[ \] 오디오 포커스와 출력 장치 변경을 처리한다.

**저장 및 보안** - \[ \] 앱 전용 저장소와 MediaStore의 목적을
구분한다. - \[ \] 외부 공유는 content URI를 사용한다. - \[ \] 녹음 파일
보관·삭제 정책을 정한다. - \[ \] 사용자가 녹음 중임을 인지할 수 있도록
한다. - \[ \] 민감한 오디오 데이터와 URI를 로그에 남기지 않는다.

------------------------------------------------------------------------

## 참고 자료

-   [Android
    MediaRecorder](https://developer.android.com/reference/android/media/MediaRecorder)
-   [Android
    AudioRecord](https://developer.android.com/reference/android/media/AudioRecord)
-   [Foreground services
    overview](https://developer.android.com/develop/background-work/services/foreground-services)
-   [Foreground service types:
    microphone](https://developer.android.com/develop/background-work/services/fgs/service-types#microphone)
-   [AndroidX Media3
    documentation](https://developer.android.com/media/media3)
-   [Media3 background
    playback](https://developer.android.com/media/media3/session/background-playback)
-   [Media3
    ExoPlayer](https://developer.android.com/media/media3/exoplayer)

> Android의 포그라운드 서비스와 마이크 접근 정책은 OS 버전 및
> targetSdk에 따라 달라진다. 배포 전 공식 문서에서 최신 요구사항을
> 확인하고 Android 12 이상을 포함한 실제 기기에서 권한·백그라운드 동작을
> 검증한다.
