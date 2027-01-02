# File Picker & Download Management

> Android Kotlin 파일 선택·다운로드 구현 가이드\
> 주요 기술: Storage Access Framework(SAF), MediaStore, DownloadManager,
> OkHttp, HTTP Range, WorkManager, Foreground Service

## 목차

1.  Android 파일 처리의 전체 구조
2.  저장소 권한과 Scoped Storage
3.  Storage Access Framework 이해
4.  파일 열기: ACTION_OPEN_DOCUMENT
5.  파일 저장: ACTION_CREATE_DOCUMENT
6.  여러 파일 선택과 폴더 접근
7.  Content URI와 스트림 처리
8.  MediaStore를 이용한 미디어 저장
9.  다운로드 방식 선택
10. OkHttp 기반 다운로드
11. 다운로드 이어받기와 HTTP Range
12. 다운로드 상태와 메타데이터
13. WorkManager로 지속 작업 실행
14. Foreground Service와 진행 알림
15. 오류 처리·보안·테스트
16. 통합 아키텍처와 체크리스트

------------------------------------------------------------------------

## 1. Android 파일 처리의 전체 구조

Android에서 파일을 선택하거나 저장할 때는 파일 경로를 직접 다루기보다
시스템이 제공하는 URI와 저장소 API를 사용하는 것이 기본이다.

-   **파일 선택**: 시스템 파일 선택기에서 사용자가 파일 선택
-   **파일 저장**: 사용자가 저장 위치와 파일명을 선택
-   **미디어 저장**: MediaStore를 통해 사진·동영상·오디오 컬렉션에 저장
-   **다운로드**: 네트워크에서 파일을 받아 앱 저장소 또는 공유 저장소에
    기록
-   **이어받기**: 중단된 다운로드를 기존 바이트 위치부터 재개
-   **진행 알림**: 진행률과 완료 상태를 알림으로 표시

``` text
사용자
  ├─ 파일 열기 ──> SAF Picker ──> Content URI ──> ContentResolver
  ├─ 파일 저장 ──> SAF Create ──> OutputStream
  ├─ 미디어 저장 ─────────────────> MediaStore
  └─ 다운로드 ──> DownloadManager 또는 OkHttp
                         ├─ 임시 파일 / 이어받기
                         ├─ WorkManager / Foreground Service
                         └─ 완료 파일 + 진행 알림
```

  API                  주요 용도                   특징
  -------------------- --------------------------- ---------------------------
  SAF                  문서 열기·저장·폴더 선택    사용자가 위치와 파일 선택
  `ContentResolver`    URI 읽기·쓰기               URI 기반 스트림 접근
  MediaStore           미디어 저장                 공유 미디어 컬렉션 관리
  DownloadManager      일반 파일 다운로드          시스템 서비스 활용
  OkHttp               직접 다운로드               진행률·헤더·이어받기 제어
  WorkManager          지속 작업                   재시도와 제약 조건
  Foreground Service   사용자 인지형 장시간 작업   지속 알림 필요

## 2. 저장소 권한과 Scoped Storage

Android 10(API 29)부터 Scoped Storage가 기본 적용되면서 앱은 공유 저장소
전체를 자유롭게 탐색하기보다 앱 전용 영역과 시스템 URI를 중심으로 파일을
처리한다.

  -------------------------------------------------------------------------
  위치                    예시                      접근 방식
  ----------------------- ------------------------- -----------------------
  내부 앱 저장소          `filesDir`, `cacheDir`    앱이 직접 접근

  외부 앱 전용 저장소     `getExternalFilesDir()`   앱 전용 경로

  공유 문서               PDF 등                    SAF URI

  공유 미디어             사진·동영상               MediaStore

  다운로드 결과           공개 다운로드 폴더 또는   DownloadManager, SAF,
                          선택 위치                 MediaStore
  -------------------------------------------------------------------------

권한 원칙:

-   앱 전용 저장소에는 일반 저장소 권한이 필요하지 않다.
-   SAF로 사용자가 직접 선택한 문서에는 전체 저장소 권한이 필요하지
    않다.
-   앱이 MediaStore에 새 미디어를 저장하는 경우 최신 Android에서는
    대체로 광범위한 저장소 권한 없이 처리할 수 있다.
-   다른 앱이 만든 미디어를 읽는 경우 Android 버전에 맞는 미디어 읽기
    권한 또는 사용자 선택 기반 접근을 고려한다.
-   `MANAGE_EXTERNAL_STORAGE`는 일반 앱에서 사용하지 않는 것이 좋다.

Android 13(API 33)부터 이미지·동영상·오디오 읽기 권한이 세분화되었다.
Android 14(API 34)부터는 사용자가 선택한 사진·동영상에만 접근하는 부분
접근 흐름도 고려한다. 필요한 권한만 최소한으로 요청한다.

## 3. Storage Access Framework 이해

Storage Access Framework(SAF)는 Android 시스템 파일 선택 UI를 통해
문서나 폴더에 접근하는 표준 방식이다.

  Action                        역할
  ----------------------------- -----------------------------
  `ACTION_OPEN_DOCUMENT`        기존 문서 열기
  `ACTION_CREATE_DOCUMENT`      새 문서 저장 위치 선택
  `ACTION_OPEN_DOCUMENT_TREE`   폴더 선택 및 하위 항목 접근

SAF가 반환하는 값은 일반적으로 `content://` URI다. URI가 실제 파일
시스템 경로라고 가정하면 안 된다.

주요 객체:

-   `ActivityResultContracts`: Activity Result API로 선택 결과 수신
-   `Uri`: 선택된 문서 식별자
-   `ContentResolver`: MIME Type, 메타데이터, 스트림 접근
-   `DocumentFile`: URI를 문서·폴더 형태로 다루는 AndroidX 유틸리티

## 4. 파일 열기: ACTION_OPEN_DOCUMENT

Activity Result API를 사용해 파일을 선택한다.

``` kotlin
@Composable
fun FilePickerScreen(
    onFileSelected: (Uri) -> Unit,
) {
    val launcher = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.OpenDocument()
    ) { uri ->
        uri?.let(onFileSelected)
    }

    Button(
        onClick = {
            launcher.launch(arrayOf("application/pdf"))
        }
    ) {
        Text("PDF 선택")
    }
}
```

모든 파일 형식을 허용하려면 `arrayOf("*/*")`를 사용할 수 있지만, 앱에서
처리할 수 있는 MIME Type만 허용하는 편이 좋다.

파일명 조회:

``` kotlin
fun readFileName(context: Context, uri: Uri): String? {
    return context.contentResolver.query(
        uri,
        arrayOf(OpenableColumns.DISPLAY_NAME),
        null,
        null,
        null
    )?.use { cursor ->
        if (cursor.moveToFirst()) {
            cursor.getString(
                cursor.getColumnIndexOrThrow(OpenableColumns.DISPLAY_NAME)
            )
        } else null
    }
}
```

`DISPLAY_NAME`은 표시용 파일명이지 로컬 파일 경로가 아니다.

URI 스트림 읽기:

``` kotlin
context.contentResolver.openInputStream(uri)?.use { input ->
    // 스트림 데이터 처리
}
```

스트림은 반드시 `use`로 닫고, 대용량 파일은 메인 스레드에서 처리하지
않는다.

## 5. 파일 저장: ACTION_CREATE_DOCUMENT

사용자가 저장할 위치와 파일명을 직접 선택하게 하려면
`ACTION_CREATE_DOCUMENT`에 대응하는 `CreateDocument` 계약을 사용한다.

``` kotlin
@Composable
fun SaveDocumentButton(content: ByteArray) {
    val context = LocalContext.current

    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.CreateDocument("application/pdf")
    ) { uri ->
        if (uri != null) {
            context.contentResolver
                .openOutputStream(uri, "w")
                ?.use { output ->
                    output.write(content)
                    output.flush()
                }
        }
    }

    Button(onClick = { launcher.launch("report.pdf") }) {
        Text("PDF로 저장")
    }
}
```

저장 시 유의점:

-   사용자가 선택한 URI에 `openOutputStream()`을 사용한다.
-   쓰기 실패, 공간 부족, 권한 오류를 처리한다.
-   큰 파일 생성·다운로드는 별도 작업 계층에서 수행한다.
-   저장 완료는 스트림이 정상적으로 닫힌 뒤 판단한다.
-   기존 파일 처리 동작은 문서 제공자에 따라 차이가 있을 수 있다.

## 6. 여러 파일 선택과 폴더 접근

여러 파일 선택:

``` kotlin
@Composable
fun MultiFilePicker(onFilesSelected: (List<Uri>) -> Unit) {
    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.OpenMultipleDocuments()
    ) { uris ->
        onFilesSelected(uris)
    }

    Button(onClick = { launcher.launch(arrayOf("*/*")) }) {
        Text("파일 여러 개 선택")
    }
}
```

폴더 선택:

``` kotlin
val treeLauncher = rememberLauncherForActivityResult(
    ActivityResultContracts.OpenDocumentTree()
) { treeUri ->
    treeUri?.let { uri ->
        // 선택된 폴더 URI 처리
    }
}
```

장기간 접근해야 한다면 제공자가 반환한 grant flag 중 영구 권한 획득이
가능한 항목을 저장한다.

``` kotlin
fun persistPermission(
    context: Context,
    uri: Uri,
    flags: Int,
) {
    val granted = flags and (
        Intent.FLAG_GRANT_READ_URI_PERMISSION or
            Intent.FLAG_GRANT_WRITE_URI_PERMISSION
    )

    if (granted != 0) {
        context.contentResolver.takePersistableUriPermission(uri, granted)
    }
}
```

원본 결과 Intent의 flags가 필요하면 `StartActivityForResult`를 사용해
URI와 flags를 함께 확인할 수 있다. 모든 제공자가 영구 권한을 지원하는
것은 아니며 권한이 취소되거나 문서가 삭제되면 접근이 실패할 수 있다.

`DocumentFile.fromTreeUri(context, treeUri)`로 폴더를 다룰 수 있다. 대량
파일을 재귀 탐색할 때는 메모리와 응답성을 고려한다.

## 7. Content URI와 스트림 처리

`content://` URI에서 실제 파일 경로를 추출하려고 하지 않는다. 클라우드
문서나 가상 문서는 실제 경로가 없을 수 있다.

MIME Type:

``` kotlin
fun getMimeType(context: Context, uri: Uri): String? =
    context.contentResolver.getType(uri)
```

파일 크기:

``` kotlin
fun getFileSize(context: Context, uri: Uri): Long? {
    return context.contentResolver.query(
        uri,
        arrayOf(OpenableColumns.SIZE),
        null,
        null,
        null
    )?.use { cursor ->
        if (cursor.moveToFirst() && !cursor.isNull(0)) {
            cursor.getLong(0)
        } else null
    }
}
```

크기를 제공하지 않는 문서 제공자도 있으므로 `null`을 정상 케이스로
처리한다.

앱 내부 임시 파일로 복사:

``` kotlin
suspend fun copyUriToCache(
    context: Context,
    uri: Uri,
    destination: File,
): File = withContext(Dispatchers.IO) {
    val input = context.contentResolver.openInputStream(uri)
        ?: throw IOException("파일을 열 수 없습니다.")

    input.use { source ->
        destination.outputStream().use { output ->
            source.copyTo(output)
        }
    }
    destination
}
```

실제 구현에서는 파일 크기 제한, 취소, 디스크 공간 확인, 임시 파일 정리를
추가한다.

## 8. MediaStore를 이용한 미디어 저장

사진·동영상·오디오처럼 사용자의 미디어 컬렉션에 노출되어야 하는 콘텐츠는
MediaStore를 사용한다.

  컬렉션                   용도
  ------------------------ --------------------------------------------
  `MediaStore.Images`      이미지
  `MediaStore.Video`       동영상
  `MediaStore.Audio`       오디오
  `MediaStore.Downloads`   다운로드 문서 및 일반 파일(지원 버전 기준)

이미지 저장 예시:

``` kotlin
fun saveImage(
    context: Context,
    bitmap: Bitmap,
): Uri? {
    val resolver = context.contentResolver

    val values = ContentValues().apply {
        put(
            MediaStore.Images.Media.DISPLAY_NAME,
            "image_${System.currentTimeMillis()}.jpg"
        )
        put(MediaStore.Images.Media.MIME_TYPE, "image/jpeg")

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            put(
                MediaStore.Images.Media.RELATIVE_PATH,
                Environment.DIRECTORY_PICTURES + "/MyApp"
            )
            put(MediaStore.Images.Media.IS_PENDING, 1)
        }
    }

    val uri = resolver.insert(
        MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
        values
    ) ?: return null

    return try {
        resolver.openOutputStream(uri)?.use { output ->
            if (!bitmap.compress(Bitmap.CompressFormat.JPEG, 95, output)) {
                throw IOException("이미지 인코딩 실패")
            }
        } ?: throw IOException("출력 스트림을 열 수 없습니다.")

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            val completed = ContentValues().apply {
                put(MediaStore.Images.Media.IS_PENDING, 0)
            }
            resolver.update(uri, completed, null, null)
        }
        uri
    } catch (e: Exception) {
        resolver.delete(uri, null, null)
        throw e
    }
}
```

`IS_PENDING=1`은 작성 중인 미디어를 다른 앱에 노출하지 않도록 한다.
쓰기가 끝나면 `IS_PENDING=0`으로 변경한다. Android 9 이하에서는 공유
저장소 쓰기에 레거시 권한이 필요할 수 있으므로 지원 버전에 따라
분기한다.

일반 다운로드 문서는 Android 10 이상에서 `MediaStore.Downloads`를 고려할
수 있다. 사용자가 직접 저장 위치를 지정해야 한다면 SAF의
`ACTION_CREATE_DOCUMENT`가 적합하다.

## 9. 다운로드 방식 선택

다운로드는 시스템 `DownloadManager` 또는 OkHttp 등으로 직접 구현할 수
있다.

### DownloadManager

장점: - 시스템 서비스가 다운로드 수행 - 앱 프로세스 종료 후에도 시스템이
작업 관리 - 네트워크 상태 및 재시도를 시스템에 위임 - 완료 알림 및
다운로드 컬렉션 연동

제약: - 세밀한 진행 UI와 비즈니스 로직 제어가 제한적 - 복잡한 인증
헤더와 특수 이어받기 정책에 부적합할 수 있음

### 직접 구현

OkHttp 등을 사용하면 인증 헤더, 진행률, Range 이어받기, 체크섬, 취소와
재시도를 제어할 수 있다.

  요구사항                 권장 방식
  ------------------------ -----------------------------------
  일반 URL 파일 다운로드   DownloadManager
  사용자 정의 인증 헤더    OkHttp 직접 구현
  상세 진행률 UI           직접 구현
  Range 이어받기 제어      직접 구현
  시스템 다운로드 알림     DownloadManager
  복잡한 장시간 작업       WorkManager + 네트워크 라이브러리

## 10. OkHttp 기반 다운로드

네트워크 작업은 메인 스레드에서 실행하지 않는다.

``` kotlin
dependencies {
    implementation("com.squareup.okhttp3:okhttp:<latest-version>")
    implementation("androidx.work:work-runtime-ktx:<latest-version>")
}
```

기본 다운로드:

``` kotlin
data class DownloadProgress(
    val downloadedBytes: Long,
    val totalBytes: Long?,
)

suspend fun downloadFile(
    client: OkHttpClient,
    url: String,
    destination: File,
    onProgress: (DownloadProgress) -> Unit,
) = withContext(Dispatchers.IO) {
    val request = Request.Builder().url(url).build()

    client.newCall(request).execute().use { response ->
        if (!response.isSuccessful) {
            throw IOException("HTTP ${response.code}")
        }

        val body = response.body ?: throw IOException("응답 본문이 없습니다.")
        val total = body.contentLength().takeIf { it >= 0 }
        var downloaded = 0L

        body.byteStream().use { input ->
            destination.outputStream().buffered().use { output ->
                val buffer = ByteArray(DEFAULT_BUFFER_SIZE)

                while (true) {
                    currentCoroutineContext().ensureActive()
                    val read = input.read(buffer)
                    if (read == -1) break

                    output.write(buffer, 0, read)
                    downloaded += read
                    onProgress(DownloadProgress(downloaded, total))
                }
                output.flush()
            }
        }
    }
}
```

실제 구현에서는 `.part` 임시 파일에 먼저 저장하고 완료 후 최종
파일명으로 변경한다. 파일 크기 제한, 취소 처리, 디스크 공간 확인, 체크섬
검증을 추가한다. 진행률 콜백은 너무 자주 UI에 전달하지 않도록 제한한다.

## 11. 다운로드 이어받기와 HTTP Range

이어받기는 중단된 파일의 크기부터 다시 요청하는 기능이다. 서버가 HTTP
Range를 지원해야 한다.

요청:

``` http
Range: bytes=1048576-
```

정상적인 부분 응답 예시:

``` http
HTTP/1.1 206 Partial Content
Content-Range: bytes 1048576-5242879/5242880
```

서버가 Range를 지원하지 않으면 `200 OK`로 전체 응답을 반환할 수 있다.
이때 기존 파일 뒤에 append하면 파일이 손상되므로 처음부터 다시 저장한다.

``` kotlin
suspend fun resumeDownload(
    client: OkHttpClient,
    url: String,
    partFile: File,
    onProgress: (Long, Long?) -> Unit,
) = withContext(Dispatchers.IO) {
    val offset = partFile.takeIf { it.exists() }?.length() ?: 0L

    val request = Request.Builder()
        .url(url)
        .apply {
            if (offset > 0) header("Range", "bytes=$offset-")
        }
        .build()

    client.newCall(request).execute().use { response ->
        val append = offset > 0 && response.code == 206

        if (offset > 0 && response.code == 200) {
            // 서버가 Range를 무시했으므로 처음부터 다시 저장
            partFile.delete()
        } else if (!response.isSuccessful) {
            throw IOException("HTTP ${response.code}")
        }

        if (offset > 0 && response.code != 200 && response.code != 206) {
            throw IOException("이어받기를 지원하지 않는 응답입니다.")
        }

        val body = response.body ?: throw IOException("응답 본문이 없습니다.")
        val start = if (append) offset else 0L
        val total = response.header("Content-Range")
            ?.substringAfterLast("/")
            ?.toLongOrNull()
            ?: body.contentLength().takeIf { it >= 0 }?.let { it + start }

        var downloaded = start

        body.byteStream().use { input ->
            FileOutputStream(partFile, append).buffered().use { output ->
                val buffer = ByteArray(DEFAULT_BUFFER_SIZE)
                while (true) {
                    currentCoroutineContext().ensureActive()
                    val read = input.read(buffer)
                    if (read == -1) break

                    output.write(buffer, 0, read)
                    downloaded += read
                    onProgress(downloaded, total)
                }
                output.flush()
            }
        }
    }
}
```

위 코드는 핵심 흐름 예시다. 제품 코드에서는 `Content-Range` 시작
offset이 요청 offset과 일치하는지, 전체 길이가 이전 응답과 같은지, 서버
리소스가 변경되지 않았는지 검증해야 한다.

### ETag와 Last-Modified

다운로드 중 서버 파일이 바뀌면 이전 조각과 새 조각이 섞일 수 있다. 첫
응답의 `ETag` 또는 `Last-Modified`를 저장하고 이어받기 요청에
`If-Range`를 사용할 수 있다.

``` http
Range: bytes=1048576-
If-Range: "saved-etag-value"
```

리소스가 변경되었다면 서버는 전체 응답을 반환할 수 있다. 이 경우 기존
부분 파일을 비우고 새 다운로드로 전환한다.

검증 항목: - `206 Partial Content`인지 확인 - `Content-Range` 시작
offset이 요청 위치와 일치하는지 확인 - ETag 또는 Last-Modified로 리소스
변경 확인 - `200 OK`이면 기존 파일에 append하지 않음 -
`416 Range Not Satisfiable` 처리 - 완료 후 파일 크기와 무결성 검증

## 12. 다운로드 상태와 메타데이터

``` kotlin
sealed interface DownloadState {
    data object Queued : DownloadState
    data class Running(
        val downloadedBytes: Long,
        val totalBytes: Long?,
    ) : DownloadState
    data class Paused(
        val downloadedBytes: Long,
        val totalBytes: Long?,
    ) : DownloadState
    data class Completed(val file: File) : DownloadState
    data class Failed(
        val reason: String,
        val retryable: Boolean,
    ) : DownloadState
    data object Canceled : DownloadState
}
```

저장할 메타데이터:

  필드              설명
  ----------------- ---------------------
  downloadId        앱 내부 작업 ID
  url               다운로드 주소
  destination       임시/최종 저장 위치
  downloadedBytes   받은 바이트
  totalBytes        전체 크기 또는 null
  etag              리소스 버전 확인
  lastModified      리소스 변경 확인
  mimeType          MIME Type
  fileName          표시 파일명
  status            작업 상태
  updatedAt         마지막 변경 시각

다운로드 목록을 앱 재시작 이후에도 유지해야 한다면 Room 등으로
메타데이터를 저장한다. 파일 바이트를 데이터베이스에 넣기보다는 파일
저장소와 메타데이터 저장소를 분리한다.

서버 `Content-Disposition`에서 받은 파일명을 경로에 그대로 결합하지
않는다. 경로 구분자와 제어 문자 등을 제거하고 허용된 디렉터리 안에서만
파일을 생성한다.

## 13. WorkManager로 지속 작업 실행

WorkManager는 앱 프로세스가 종료되어도 조건에 따라 작업을 다시 실행할 수
있는 지속 작업 API다. 즉시 완료를 보장해야 하는 도구는 아니며, 지연
가능하고 재시도 가능한 작업에 적합하다.

``` kotlin
class FileDownloadWorker(
    appContext: Context,
    params: WorkerParameters,
) : CoroutineWorker(appContext, params) {

    override suspend fun doWork(): Result {
        val url = inputData.getString("url")
            ?: return Result.failure()

        return try {
            // Repository를 통해 다운로드 실행
            Result.success()
        } catch (e: IOException) {
            if (runAttemptCount < 3) Result.retry()
            else Result.failure()
        }
    }
}
```

작업 등록:

``` kotlin
val request = OneTimeWorkRequestBuilder<FileDownloadWorker>()
    .setInputData(workDataOf("url" to downloadUrl))
    .setConstraints(
        Constraints.Builder()
            .setRequiredNetworkType(NetworkType.CONNECTED)
            .build()
    )
    .build()

WorkManager.getInstance(context).enqueue(request)
```

Worker의 `setProgress()`로 진행률을 전달하고 앱에서
`WorkInfo.progress`를 관찰할 수 있다.

``` kotlin
setProgress(
    workDataOf(
        "downloadedBytes" to downloadedBytes,
        "totalBytes" to totalBytes
    )
)
```

대용량 파일 바이트나 민감 인증 정보를 WorkManager `Data`에 넣지 않는다.
장시간 작업의 foreground 실행 필요 여부와 최신 Android의 FGS 유형·권한
요구사항도 확인한다.

## 14. Foreground Service와 진행 알림

사용자가 시작한 다운로드를 계속 진행하면서 상태를 명확히 보여줘야 한다면
Foreground Service를 고려한다. Foreground Service는 사용자에게 보이는
알림을 제공해야 한다. 모든 다운로드에 FGS가 필요한 것은 아니며
DownloadManager나 WorkManager가 더 적합할 수 있다.

알림 채널:

``` kotlin
fun createDownloadChannel(context: Context) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        val channel = NotificationChannel(
            "downloads",
            "다운로드",
            NotificationManager.IMPORTANCE_LOW
        )
        context.getSystemService(NotificationManager::class.java)
            .createNotificationChannel(channel)
    }
}
```

진행 알림:

``` kotlin
fun buildDownloadNotification(
    context: Context,
    downloaded: Long,
    total: Long?,
): Notification {
    val builder = NotificationCompat.Builder(context, "downloads")
        .setSmallIcon(R.drawable.ic_download)
        .setContentTitle("파일 다운로드 중")
        .setOngoing(true)
        .setOnlyAlertOnce(true)

    if (total != null && total > 0) {
        val percent = (downloaded * 100 / total)
            .toInt()
            .coerceIn(0, 100)

        builder.setProgress(100, percent, false)
            .setContentText("$percent%")
    } else {
        builder.setProgress(0, 0, true)
            .setContentText("다운로드 중")
    }

    return builder.build()
}
```

전체 크기를 모르면 indeterminate progress를 표시한다. 알림은 매
바이트마다 갱신하지 말고 일정 시간 또는 진행률 변화 폭을 기준으로
제한한다.

Android 13(API 33) 이상에서는 일반 알림에 `POST_NOTIFICATIONS` 런타임
권한이 적용된다. FGS 시작 자체와 알림 권한은 별개로 고려해야 한다.
Android 12 이상에서는 백그라운드 FGS 시작이 제한될 수 있고 Android 14
이상에서는 서비스 유형별 선언과 권한 요구사항을 확인해야 한다.

완료·실패·취소 시 ongoing 알림을 적절히 종료한다.

## 15. 오류 처리·보안·테스트

  상황             원인                    처리
  ---------------- ----------------------- ---------------------------
  URI 열기 실패    권한 만료, 파일 삭제    재선택 안내
  파일 크기 null   제공자가 크기 미제공    스트림 기반 처리
  저장 공간 부족   디스크 여유 공간 부족   임시 파일 정리 및 안내
  HTTP 401/403     인증 만료·권한 없음     인증 갱신 또는 실패
  HTTP 404         URL 오류·파일 삭제      재시도하지 않고 오류
  HTTP 416         Range offset 오류       메타데이터 확인 후 재시작
  네트워크 중단    연결 끊김               이어받기 가능 여부 확인
  프로세스 종료    작업 중단               지속 작업·상태 복구
  알림 미표시      채널·권한 문제          설정 안내

보안 원칙:

-   HTTPS를 사용하고 인증서 검증을 비활성화하지 않는다.
-   다운로드 URL과 인증 토큰을 로그에 남기지 않는다.
-   서버 파일명을 경로로 직접 사용하지 않는다.
-   파일 크기와 MIME Type을 검증한다.
-   압축 해제 시 Zip Slip 및 압축 폭탄을 방지한다.
-   임시 파일과 민감 파일의 저장 위치를 구분한다.
-   이어받기 시 서버 리소스가 동일한지 검증한다.

테스트 시나리오:

  시나리오                  기대 결과
  ------------------------- ------------------------------
  PDF 선택                  URI와 메타데이터 수신
  여러 파일 선택            전체 URI 목록 처리
  문서 권한 취소            안전한 오류 표시
  SAF 새 문서 저장          선택 위치에 파일 생성
  MediaStore 저장 중 실패   미완성 항목 정리
  정상 다운로드             최종 파일 생성
  네트워크 중단 후 재개     Range 지원 시 이어받기
  서버가 Range 무시         처음부터 다시 다운로드
  ETag 변경                 기존 조각을 이어 붙이지 않음
  전체 크기 미제공          불확정 진행률 표시
  알림 권한 거부            정책에 맞는 상태 표시
  저장 공간 부족            실패 처리 및 임시 파일 정리

테스트 서버에서 `206`, `200`, `416`, 잘못된 `Content-Range` 응답을 각각
검증한다. 느린 네트워크, 앱 프로세스 종료, 네트워크 전환도 테스트한다.

## 16. 통합 아키텍처와 구현 체크리스트

``` text
Presentation
 ├─ FilePickerScreen
 ├─ DownloadListScreen
 └─ DownloadNotification
        |
        v
ViewModel
 ├─ FilePickerUseCase
 └─ DownloadUseCase
        |
        v
Repository
 ├─ DocumentRepository
 ├─ MediaStoreRepository
 └─ DownloadRepository
        |
        +----------------------+
        |                      |
        v                      v
ContentResolver           Download Engine
SAF / MediaStore          OkHttp / DownloadManager
                               |
                               v
                        WorkManager / FGS
                               |
                               v
                        File + Metadata
```

  구성 요소                       책임
  ------------------------------- -------------------------------
  `DocumentRepository`            URI 메타데이터 및 스트림 처리
  `MediaStoreRepository`          미디어 컬렉션 저장
  `DownloadRepository`            상태·메타데이터 관리
  `DownloadEngine`                HTTP 다운로드 및 이어받기
  `DownloadWorker`                지속 작업 실행
  `DownloadNotificationManager`   진행·완료 알림 관리

### 구현 순서

1.  파일 열기·저장·다운로드 요구사항을 구분한다.
2.  SAF, MediaStore, DownloadManager, 직접 구현 중 API를 선택한다.
3.  `content://` URI 중심으로 파일 접근 구조를 만든다.
4.  파일명, MIME Type, 크기 및 접근 권한을 검증한다.
5.  임시 파일과 최종 파일 경로를 분리한다.
6.  HTTP Range 및 ETag 기반 이어받기를 구현한다.
7.  다운로드 메타데이터와 상태를 영속 저장한다.
8.  장시간 작업은 WorkManager 또는 적합한 FGS로 실행한다.
9.  진행률과 완료·실패 알림을 구현한다.
10. 프로세스 종료, 네트워크 중단, 저장 공간 부족을 테스트한다.

### 최종 체크리스트

-   [ ] 파일 경로 대신 SAF/Content URI를 사용하는가?
-   [ ] 필요한 저장소 권한만 요청하는가?
-   [ ] MIME Type과 파일 크기를 검증하는가?
-   [ ] 필요한 영구 URI 권한을 저장하는가?
-   [ ] 파일 저장 실패 시 불완전한 결과를 정리하는가?
-   [ ] 미디어 저장에 MediaStore를 적절히 사용하는가?
-   [ ] 다운로드 방식이 요구사항에 맞는가?
-   [ ] 다운로드는 메인 스레드 밖에서 수행되는가?
-   [ ] 이어받기 응답이 206인지 확인하는가?
-   [ ] ETag 또는 Last-Modified로 리소스 변경을 확인하는가?
-   [ ] Range 미지원 시 기존 파일에 잘못 append하지 않는가?
-   [ ] 다운로드 상태가 앱 재시작 후 복구되는가?
-   [ ] WorkManager/FGS 정책이 Android 버전에 맞는가?
-   [ ] 진행 알림을 적절한 빈도로 갱신하는가?
-   [ ] Android 버전별 권한과 FGS 제한을 확인했는가?

------------------------------------------------------------------------

## 참고 자료

-   Android Developers --- [Storage Access
    Framework](https://developer.android.com/guide/topics/providers/document-provider)
-   Android Developers --- [Access documents and other
    files](https://developer.android.com/training/data-storage/shared/documents-files)
-   Android Developers --- [Shared media
    storage](https://developer.android.com/training/data-storage/shared/media)
-   Android Developers ---
    [MediaStore](https://developer.android.com/reference/android/provider/MediaStore)
-   Android Developers ---
    [DownloadManager](https://developer.android.com/reference/android/app/DownloadManager)
-   Android Developers ---
    [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager)
-   Android Developers --- [Foreground
    services](https://developer.android.com/develop/background-work/services/foreground-services)
-   OkHttp --- [Official
    Documentation](https://square.github.io/okhttp/)

> 저장소 정책과 Foreground Service 요구사항은 OS 버전 및 targetSdk에
> 따라 달라질 수 있다. 배포 전 지원 Android 버전과 최신 공식 문서를
> 기준으로 권한·서비스 유형·알림 동작을 확인한다.
