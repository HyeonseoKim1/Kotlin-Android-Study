# 오프라인 우선 + 동기화: Room을 원천으로, WorkManager로 맞추기

## 목차

1. 개요: 왜 오프라인 우선이 어려운가
2. 전체 구조와 구성 요소
3. 가장 기본적인 구현
4. 상태 설계: 진실의 원천은 로컬 DB
5. 로컬 모델: Room 엔티티와 DAO
6. 쓰기 경로: 로컬에 먼저, 동기화는 나중에
7. 서버 계약
8. Push: 로컬 변경 올리기
9. Pull: 서버 변경 가져오기
10. 충돌 해결
11. WorkManager 스케줄링과 계정 처리
12. 동기화 상태 UI
13. MVI에서의 상태 관리
14. 테스트
15. 흔한 실수
16. 전체 예제 (복붙용)

<br>

# 1. 개요: 왜 오프라인 우선이 어려운가

"오프라인에서도 쓸 수 있는 앱"은 캐시를 붙이는 것으로 시작하지만, 쓰기가 들어오는 순간 문제의 성격이 바뀐다.

1. **같은 데이터가 두 곳에 있다.** 기기의 로컬 DB와 서버가 서로 다른 값을 가질 수 있고, 어느 쪽이 맞는지 정해야 한다.
2. **쓰기가 서버에 도착하기까지 시간이 걸린다.** 사용자는 비행기 안에서 메모를 열 개 고치고, 착륙한 뒤에야 서버에 올라간다.
3. **그 사이 다른 기기에서도 같은 데이터를 고칠 수 있다.** 충돌이 일어난다.
4. **동기화 도중에도 사용자는 계속 편집한다.** 올리는 중에 같은 항목을 또 고치면 어느 쪽이 최신인가.
5. **실패가 일상이다.** 네트워크 끊김, 5xx, 토큰 만료, 서버의 영구 거부가 모두 정상 경로다.

해결 원칙은 세 가지다.

- **읽기는 항상 로컬 DB(Room)만 본다.** UI가 네트워크 응답을 직접 그리지 않는다.
- **쓰기는 로컬에 먼저 반영하고, 서버와 맞추는 일은 별도의 동기화 프로세스가 한다.** 사용자는 네트워크를 기다리지 않는다.
- **서버가 최종 권한자다.** 서버가 버전을 부여하고, 클라이언트는 "내가 본 버전"과 함께 변경을 보내 충돌을 감지한다. 기기 시계로 승패를 가르지 않는다.

데이터 흐름은 다음과 같다.

```text
[쓰기]  사용자 입력 -> Room에 저장(+ 동기화 필요 표시) -> 화면 즉시 갱신
                                  |
                                  v   (네트워크가 있을 때, WorkManager)
[동기화]  Push: 표시된 변경을 서버로  ->  Pull: 서버의 변경을 Room으로  ->  Room Flow가 화면 갱신
```

이 문서는 "메모(Note)" 앱을 예로 든다. 같은 구조가 할 일, 일기, 체크리스트, 설정 같은 사용자 데이터에 그대로 적용된다.

<br>

# 2. 전체 구조와 구성 요소

## 2-1. 구성도

```text
          +-------------------+          +------------------------+
 UI  <--- |  Room (SSOT)      | <------> |  SyncEngine            |  <---- WorkManager (SyncWorker)
 (Flow)   |  notes            |  읽기/쓰기|  - push: 로컬 변경 올리기 |        (연결 시, 주기적, 푸시 신호)
          |  sync_metadata    |          |  - pull: 서버 변경 받기   |
          +---------^---------+          |  - 충돌 해결             |
                    |                    +-----------+------------+
          Repository (쓰기: 로컬 먼저)                  |
                                                       v
                                             NoteRemoteDataSource (Retrofit)
```

## 2-2. 구성 요소

| 구성 요소 | 역할 |
| --- | --- |
| `NoteEntity` / `NoteDao` | 메모와 **동기화 상태**를 함께 저장하는 Room 모델 |
| `sync_metadata` | 동기화 커서처럼 "동기화 자체에 필요한 값" 저장 (데이터와 같은 DB, 같은 트랜잭션) |
| `NoteRepository` | UI가 쓰는 유일한 창구. 읽기는 Room Flow, 쓰기는 로컬 먼저 |
| `SyncScheduler` | 동기화 요청을 WorkManager에 예약 |
| `SyncWorker` | 연결이 되면 `SyncEngine`을 실행 |
| `SyncEngine` | push → pull. 충돌 해결 포함 |
| `NoteRemoteDataSource` | Retrofit 응답을 `Success / Conflict / Rejected / Transient / Unauthorized`로 분류 |
| `ConflictResolver` | 충돌 시 필드 단위로 병합하는 순수 함수 |
| `SyncStatusMonitor` | "대기 중 / 동기화 중 / 실패"를 UI에 노출 |

## 2-3. 데이터는 세 종류로 나눈다

| 종류 | 예 | 저장 위치 |
| --- | --- | --- |
| 사용자 데이터 | 메모 제목, 내용 | `notes` 테이블 |
| 항목별 동기화 상태 | `syncState`, `serverVersion`, `dirtyFields` | **같은 행** (데이터와 항상 일치해야 함) |
| 동기화 전체 상태 | 커서, 계정 소유자 | `sync_metadata` 테이블 (**같은 DB**) |

동기화 커서를 DataStore에 따로 저장하면 "데이터는 반영됐는데 커서는 저장 안 됨(또는 반대)"인 상태가 생긴다. 같은 Room 트랜잭션 안에 두어야 원자적이다. (9장)

<br>

# 3. 가장 기본적인 구현

가장 단순한 형태는 서버를 직접 호출해서 화면에 보여주는 것이다.

```kotlin
class NoteViewModel(private val api: NoteApi) : ViewModel() {

    val notes = MutableStateFlow<List<NoteDto>>(emptyList())

    fun load() = viewModelScope.launch {
        notes.value = api.getNotes()                       // 오프라인이면 예외
    }

    fun save(note: NoteDto) = viewModelScope.launch {
        api.putNote(note.id, note)                         // 서버 응답을 기다린 뒤에야 저장됨
        load()
    }
}
```

캐시를 붙여서 "먼저 캐시를 보여주고 네트워크로 갱신"하는 방식으로 개선해도 쓰기는 해결되지 않는다.

- 오프라인에서는 목록이 비거나 오류가 뜬다.
- 저장이 서버 응답을 기다리므로 느리고, 실패하면 **입력한 내용이 사라진다.**
- 저장 중 앱이 종료되면 변경이 유실된다.
- 캐시와 서버가 모두 "진실"이라서 어느 쪽이 맞는지 알 수 없다.
- 두 기기에서 동시에 고치면 **나중에 도착한 요청이 조용히 덮어쓴다.** 먼저 고친 사람의 변경은 흔적 없이 사라진다.
- 오프라인에서 새 메모를 만들 수 없다. (서버가 ID를 줘야 하므로)

이후 챕터는 이 구조를 오프라인 우선으로 뒤집는다.

<br>

# 4. 상태 설계: 진실의 원천은 로컬 DB

## 4-1. 세 가지 규칙

| 규칙 | 의미 |
| --- | --- |
| **읽기는 Room만** | UI는 `Flow<List<Note>>`만 관찰한다. 네트워크 응답을 UI로 직접 보내지 않는다 |
| **쓰기는 로컬 먼저** | 저장하면 Room에 즉시 반영되고 화면이 바로 바뀐다. 서버 전송은 이후의 일 |
| **동기화는 별도 프로세스** | 로컬과 서버의 차이를 맞추는 일은 `SyncEngine`이 전담한다. UI/ViewModel은 동기화 과정을 모른다 |

이 구조에서는 네트워크 상태가 어떻든 **화면이 항상 같은 방식으로 동작**한다. 로딩 스피너와 에러 화면은 첫 동기화 같은 예외 상황에서만 필요하다.

## 4-2. 항목(행)의 동기화 상태

모든 행은 서버와의 관계를 나타내는 상태를 가진다.

```kotlin
enum class SyncState {
    Synced,          // 서버와 같다
    PendingUpsert,   // 로컬에서 만들었거나 수정함 -> 서버에 보내야 함
    PendingDelete,   // 로컬에서 삭제함 -> 서버에 삭제를 알려야 함 (tombstone)
    Failed,          // 서버가 영구적으로 거부함 -> 사용자의 조치가 필요
}
```

```text
(새로 만듦)  ---------------------------> PendingUpsert
Synced      --로컬 수정-->  PendingUpsert  --push 성공-->  Synced
Synced      --로컬 삭제-->  PendingDelete  --push 성공-->  (행 삭제)
PendingUpsert --서버가 영구 거부--> Failed --사용자 재시도--> PendingUpsert
```

## 4-3. 삭제는 "지운 표시(tombstone)"로 시작한다

로컬에서 바로 행을 지우면 "서버에서도 지워야 한다"는 의도가 사라진다. 다음 동기화에서 서버가 같은 항목을 다시 내려주면 **삭제한 메모가 되살아난다.** 삭제는 `PendingDelete`로 표시해서 목록에서는 숨기고, 서버 삭제가 확인된 뒤에 행을 실제로 지운다.

## 4-4. 누가 최종 권한자인가

| 값 | 권한자 | 이유 |
| --- | --- | --- |
| 항목의 버전(`version`) | **서버** | 기기 시계는 틀릴 수 있다. 서버가 단조 증가하는 번호를 부여한다 |
| 항목의 내용 | 충돌 시 정책으로 결정 (10장) | 로컬 변경은 보존하는 것을 기본으로 한다 |
| ID | **클라이언트(UUID)** | 오프라인에서도 새 항목을 만들 수 있고, 재시도해도 같은 항목이 된다 |

<br>

# 5. 로컬 모델: Room 엔티티와 DAO

## 5-1. 엔티티

```kotlin
enum class NoteField { Title, Content }

@Entity(tableName = "notes")
data class NoteEntity(
    @PrimaryKey val id: String,                       // 클라이언트가 만든 UUID
    val title: String,
    val content: String,
    val updatedAt: Long,                              // 로컬 수정 시각 (정렬/표시용. 충돌 판정에는 쓰지 않는다)

    // --- 동기화 메타데이터 ---
    val serverVersion: Long = 0,                      // 내가 마지막으로 본 서버 버전. 0 = 서버가 아직 모름
    val syncState: SyncState = SyncState.PendingUpsert,
    val localRevision: Int = 0,                       // 로컬에서 고칠 때마다 +1 (동기화 중 편집 감지용)
    val dirtyFields: Set<NoteField> = emptySet(),     // 마지막 동기화 이후 로컬에서 바꾼 필드
    val lastError: String? = null,
)

@Entity(tableName = "sync_metadata")
data class SyncMetadataEntity(
    @PrimaryKey val key: String,
    val value: String,
)

class SyncConverters {
    @TypeConverter
    fun fromFields(fields: Set<NoteField>): String = fields.joinToString(",") { it.name }

    @TypeConverter
    fun toFields(value: String): Set<NoteField> =
        value.split(",").mapNotNull { name -> NoteField.entries.firstOrNull { it.name == name } }.toSet()
}
```

각 동기화 컬럼의 역할은 다음과 같다.

| 컬럼 | 쓰이는 곳 |
| --- | --- |
| `serverVersion` | push할 때 "내가 본 버전"으로 서버에 전달 (충돌 감지), pull에서 오래된 변경 무시 |
| `syncState` | 어떤 행을 push할지, UI에 어떤 배지를 보여줄지 |
| `localRevision` | push 응답을 받았을 때 그 사이 또 고쳤는지 확인 (8-3) |
| `dirtyFields` | 충돌 시 어떤 필드를 로컬 값으로 지킬지 (10장) |
| `lastError` | 영구 실패의 이유를 사용자에게 보여줌 |

Room은 enum을 이름 문자열로 저장한다. 아래 쿼리의 `'PendingDelete'` 같은 리터럴은 enum 상수의 이름과 같아야 하므로, 상수 이름을 바꾸면 쿼리도 함께 바꾼다.

## 5-2. DAO

```kotlin
@Dao
abstract class NoteDao {

    // ---------- UI가 읽는 쿼리 (삭제 표시된 행은 숨긴다) ----------
    @Query("SELECT * FROM notes WHERE syncState != 'PendingDelete' ORDER BY updatedAt DESC")
    abstract fun observeVisible(): Flow<List<NoteEntity>>

    @Query("SELECT * FROM notes WHERE id = :id AND syncState != 'PendingDelete'")
    abstract fun observeById(id: String): Flow<NoteEntity?>

    @Query("SELECT COUNT(*) FROM notes WHERE syncState IN ('PendingUpsert', 'PendingDelete')")
    abstract fun observePendingCount(): Flow<Int>

    @Query("SELECT COUNT(*) FROM notes WHERE syncState = 'Failed'")
    abstract fun observeFailedCount(): Flow<Int>

    @Query("SELECT COUNT(*) FROM notes WHERE syncState != 'Synced'")
    abstract suspend fun countUnsynced(): Int

    // ---------- 읽기/쓰기 ----------
    @Query("SELECT * FROM notes WHERE id = :id")
    abstract suspend fun getById(id: String): NoteEntity?

    @Upsert
    abstract suspend fun upsert(entity: NoteEntity)

    @Query("DELETE FROM notes WHERE id = :id")
    abstract suspend fun deleteById(id: String)

    // ---------- 동기화: push 대상 ----------
    @Query("SELECT * FROM notes WHERE syncState IN ('PendingUpsert', 'PendingDelete') ORDER BY updatedAt ASC LIMIT :limit")
    abstract suspend fun getPending(limit: Int): List<NoteEntity>

    @Query("UPDATE notes SET serverVersion = :version WHERE id = :id")
    abstract suspend fun updateServerVersion(id: String, version: Long)

    /** push하는 사이 또 고치지 않았을 때만(localRevision이 같을 때만) Synced로 바꾼다 */
    @Query(
        "UPDATE notes SET syncState = 'Synced', dirtyFields = '', lastError = NULL " +
            "WHERE id = :id AND localRevision = :revision AND syncState = 'PendingUpsert'"
    )
    abstract suspend fun markSyncedIfUnchanged(id: String, revision: Int): Int

    @Query("DELETE FROM notes WHERE id = :id AND syncState = 'PendingDelete'")
    abstract suspend fun deleteIfPendingDelete(id: String)

    @Query(
        "UPDATE notes SET syncState = 'Failed', lastError = :message " +
            "WHERE id = :id AND localRevision = :revision AND syncState IN ('PendingUpsert', 'PendingDelete')"
    )
    abstract suspend fun markFailed(id: String, revision: Int, message: String)

    @Query(
        "UPDATE notes SET syncState = 'PendingUpsert', lastError = NULL, localRevision = localRevision + 1 " +
            "WHERE id = :id AND syncState = 'Failed'"
    )
    abstract suspend fun requeueFailed(id: String): Int

    // ---------- 동기화: pull ----------
    @Query("SELECT id FROM notes WHERE syncState = 'Synced'")
    abstract suspend fun getSyncedIds(): List<String>

    @Query("DELETE FROM notes WHERE syncState = 'Synced' AND id IN (:ids)")
    abstract suspend fun deleteSyncedByIds(ids: List<String>)

    // ---------- 동기화 메타데이터 ----------
    @Query("SELECT value FROM sync_metadata WHERE `key` = :key")
    abstract suspend fun getMeta(key: String): String?

    @Query("SELECT value FROM sync_metadata WHERE `key` = :key")
    abstract fun observeMeta(key: String): Flow<String?>

    @Upsert
    abstract suspend fun putMeta(entity: SyncMetadataEntity)

    @Query("DELETE FROM sync_metadata WHERE `key` = :key")
    abstract suspend fun deleteMeta(key: String)
}
```

`@Upsert`는 Room 2.5 이상에서 쓸 수 있다.

## 5-3. 도메인 모델

```kotlin
enum class NoteSyncStatus { Synced, Pending, Failed }

data class Note(
    val id: String,
    val title: String,
    val content: String,
    val updatedAt: Long,
    val syncStatus: NoteSyncStatus,
)

fun NoteEntity.toDomain() = Note(
    id = id,
    title = title,
    content = content,
    updatedAt = updatedAt,
    syncStatus = when (syncState) {
        SyncState.Synced -> NoteSyncStatus.Synced
        SyncState.PendingUpsert, SyncState.PendingDelete -> NoteSyncStatus.Pending
        SyncState.Failed -> NoteSyncStatus.Failed
    },
)
```

`serverVersion`, `localRevision`, `dirtyFields`는 동기화 내부 값이라 UI 모델(`Note`)에는 노출하지 않는다.

<br>

# 6. 쓰기 경로: 로컬에 먼저, 동기화는 나중에

## 6-1. Repository

```kotlin
interface NoteRepository {
    fun observeNotes(): Flow<List<Note>>
    fun observeNote(id: String): Flow<Note?>
    suspend fun save(id: String, title: String, content: String)     // 없으면 만들고, 있으면 수정
    suspend fun delete(id: String)
    suspend fun retryFailed(id: String)
}

@Singleton
class OfflineFirstNoteRepository @Inject constructor(
    private val db: AppDatabase,
    private val dao: NoteDao,
    private val syncScheduler: SyncScheduler,
    private val clock: Clock,
) : NoteRepository {

    override fun observeNotes(): Flow<List<Note>> =
        dao.observeVisible().map { list -> list.map { it.toDomain() } }

    override fun observeNote(id: String): Flow<Note?> =
        dao.observeById(id).map { it?.toDomain() }

    override suspend fun save(id: String, title: String, content: String) {
        val changed = db.withTransaction {
            val current = dao.getById(id)
            when {
                current == null -> {
                    dao.upsert(
                        NoteEntity(
                            id = id, title = title, content = content,
                            updatedAt = clock.millis(),
                            serverVersion = 0,
                            syncState = SyncState.PendingUpsert,
                            localRevision = 1,
                            dirtyFields = setOf(NoteField.Title, NoteField.Content),
                        )
                    )
                    true
                }
                current.syncState == SyncState.PendingDelete -> false          // 삭제된 항목은 되살리지 않는다
                current.title == title && current.content == content -> false  // 바뀐 게 없으면 동기화도 필요 없다
                else -> {
                    val dirty = current.dirtyFields.toMutableSet().apply {
                        if (title != current.title) add(NoteField.Title)
                        if (content != current.content) add(NoteField.Content)
                    }
                    dao.upsert(
                        current.copy(
                            title = title,
                            content = content,
                            updatedAt = clock.millis(),
                            syncState = SyncState.PendingUpsert,
                            localRevision = current.localRevision + 1,
                            dirtyFields = dirty,
                            lastError = null,
                        )
                    )
                    true
                }
            }
        }
        if (changed) syncScheduler.requestSync()
    }

    override suspend fun delete(id: String) {
        val changed = db.withTransaction {
            val current = dao.getById(id) ?: return@withTransaction false
            if (current.syncState == SyncState.PendingDelete) return@withTransaction false
            dao.upsert(
                current.copy(
                    syncState = SyncState.PendingDelete,
                    localRevision = current.localRevision + 1,
                    lastError = null,
                )
            )
            true
        }
        if (changed) syncScheduler.requestSync()
    }

    override suspend fun retryFailed(id: String) {
        if (dao.requeueFailed(id) > 0) syncScheduler.requestSync()
    }
}
```

## 6-2. 규칙

| 규칙 | 이유 |
| --- | --- |
| ID는 **클라이언트에서 UUID로** 만든다 | 오프라인에서도 새 항목을 만들 수 있고, 재시도해도 같은 항목이라 중복 생성이 없다 |
| 쓰기는 **한 트랜잭션**에서 읽고 → 판단하고 → 쓴다 | 동기화 쓰기와 겹쳐도 상태가 어긋나지 않는다 |
| **바뀐 게 없으면 아무것도 하지 않는다** | 자동 저장이 같은 내용을 다시 저장해도 불필요한 동기화를 만들지 않는다 |
| 삭제는 **항상 `PendingDelete`** 로 | 서버가 아직 모르는 항목(`serverVersion == 0`)이라도 이미 전송 중일 수 있다. 서버가 이미 만들었는데 로컬만 지우면 다음 pull에서 되살아난다. 서버가 404를 돌려주면 성공으로 처리한다 |
| 동기화 요청은 **변경이 있을 때만** | 매 호출마다 요청하면 WorkManager 작업만 쌓인다 |

## 6-3. 변경 추적 단위

`dirtyFields`는 **마지막 동기화 이후 로컬에서 바꾼 필드**를 기록한다. 충돌이 났을 때 "내가 바꾼 필드만 지키고 나머지는 서버 값을 받는" 병합이 가능해진다. (10장) 동기화가 성공하면 비워진다.

<br>

# 7. 서버 계약

앱과 서버가 지켜야 할 약속이다. 이 계약이 있어야 push, pull, 충돌 해결이 성립한다.

## 7-1. 엔드포인트

| 요청 | 의미 | 응답 |
| --- | --- | --- |
| `PUT /notes/{id}` `{title, content, baseVersion}` | 생성/수정. `id`는 클라이언트 UUID, `baseVersion`은 "내가 본 버전"(0이면 새 항목) | **200** `{id, title, content, version, ...}` · **409** `{current: {...}}` · 4xx |
| `DELETE /notes/{id}?baseVersion=` | 삭제 | **204** · **404**(이미 없음 = 성공) · **409** `{current: {...}}` |
| `GET /notes/changes?cursor=&limit=` | 커서 이후의 변경(수정 + 삭제 표시) | `{items: [...], nextCursor, hasMore}` · **410**(커서 만료) |

## 7-2. 서버 규칙

| 규칙 | 설명 |
| --- | --- |
| **버전은 서버가 부여** | 항목을 쓸 때마다 `version`이 단조 증가한다 |
| **`baseVersion` ≠ 현재 버전이면 409** | 다른 기기가 먼저 고쳤다는 뜻. 응답에 현재 값(`current`)을 포함한다 |
| **PUT은 멱등** | ID가 클라이언트 UUID라 같은 요청을 다시 보내도 같은 항목이다 |
| **삭제도 변경 목록에 나온다** | `deleted: true`인 항목(tombstone)을 일정 기간 보관한다 |
| **변경 목록은 순서가 있고 커서로 이어 받는다** | 커서는 앱이 해석하지 않는 불투명한 문자열 |
| **보관 기간이 지난 커서는 410** | 앱이 너무 오래 오프라인이었다면 처음부터 다시 받아야 한다 (9-4) |

## 7-3. DTO

```kotlin
@Serializable
data class NoteDto(
    val id: String,
    val title: String,
    val content: String,
    val version: Long,
    val deleted: Boolean = false,
    val updatedAt: Long,
)

@Serializable data class UpsertNoteRequest(val title: String, val content: String, val baseVersion: Long)
@Serializable data class ChangesResponse(val items: List<NoteDto>, val nextCursor: String? = null, val hasMore: Boolean)
@Serializable data class ConflictBody(val current: NoteDto)

fun NoteDto.toEntity() = NoteEntity(
    id = id, title = title, content = content, updatedAt = updatedAt,
    serverVersion = version,
    syncState = SyncState.Synced,
    localRevision = 0,
    dirtyFields = emptySet(),
)
```

## 7-4. API와 결과 분류

```kotlin
interface NoteApi {
    @PUT("notes/{id}")
    suspend fun upsert(@Path("id") id: String, @Body body: UpsertNoteRequest): Response<NoteDto>

    @DELETE("notes/{id}")
    suspend fun delete(@Path("id") id: String, @Query("baseVersion") baseVersion: Long): Response<Unit>

    @GET("notes/changes")
    suspend fun changes(@Query("cursor") cursor: String?, @Query("limit") limit: Int): Response<ChangesResponse>
}
```

응답을 `Response<T>`로 받으면 409 같은 상태 코드와 본문을 직접 다룰 수 있다. 엔진이 HTTP를 몰라도 되도록 결과를 다섯 가지로 분류한다.

```kotlin
sealed interface RemoteResult<out T> {
    data class Success<T>(val value: T) : RemoteResult<T>
    data class Conflict(val current: NoteDto) : RemoteResult<Nothing>          // 409
    data class Rejected(val code: Int, val message: String) : RemoteResult<Nothing>   // 재시도해도 소용없는 4xx
    data class Transient(val cause: Throwable?) : RemoteResult<Nothing>       // 네트워크, 408, 429, 5xx
    data object Unauthorized : RemoteResult<Nothing>                            // 401 (인증 계층이 처리)
}

interface NoteRemoteDataSource {
    suspend fun upsert(note: NoteEntity): RemoteResult<NoteDto>
    suspend fun delete(id: String, baseVersion: Long): RemoteResult<Unit>
    suspend fun changes(cursor: String?, limit: Int): RemoteResult<ChangesResponse>
}
```

| 결과 | 의미 | 엔진의 동작 |
| --- | --- | --- |
| `Success` | 서버가 받았다 | 상태 갱신 |
| `Conflict` | 서버의 현재 값이 다르다 | 병합해서 다시 보낼 준비 (10장) |
| `Rejected` | 서버가 이 요청을 영구히 거부 (400, 403, 413, 422 등) | 해당 항목만 `Failed`로 두고 나머지는 계속 |
| `Transient` | 일시적 오류 | 동기화를 멈추고 나중에 다시 (백오프) |
| `Unauthorized` | 인증 필요 | 멈춘다. 재시도해도 소용없다 |

구현은 16장에 있다. **오류를 이 다섯 가지로 나누는 것**이 핵심이다. 일시 오류를 영구 실패로 처리하면 데이터를 포기하게 되고, 영구 실패를 일시 오류로 처리하면 같은 요청을 영원히 반복한다.

<br>

# 8. Push: 로컬 변경 올리기

## 8-1. 동기화 엔진의 골격

```kotlin
sealed interface SyncResult {
    data object Success : SyncResult
    data class Retry(val cause: Throwable?) : SyncResult     // 일시적 오류. 나중에 다시
    data object Unauthorized : SyncResult                    // 인증이 필요. 재시도 무의미
}

enum class SyncMode { PushOnly, Full }

@Singleton
class SyncEngine @Inject constructor(
    private val db: AppDatabase,
    private val dao: NoteDao,
    private val remote: NoteRemoteDataSource,
) {
    suspend fun sync(mode: SyncMode = SyncMode.Full): SyncResult {
        // 순서가 중요하다: push 먼저. pull이 먼저면 아직 못 올린 로컬 변경 위에 서버 값이 덮이기 쉽다
        val pushResult = push()
        if (pushResult !is SyncResult.Success) return pushResult
        return if (mode == SyncMode.Full) pull() else SyncResult.Success
    }

    private companion object {
        const val PUSH_BATCH = 50
        const val MAX_PUSH_ROUNDS = 10
        const val PAGE_SIZE = 200
        const val MAX_PULL_PAGES = 500
        const val KEY_CURSOR = "cursor"
        const val KEY_RESYNC_PENDING = "resync_pending"
    }
    // push(), pull()은 아래에서 이어서 설명한다
}
```

`SyncMode.PushOnly`는 로컬 편집 직후 쓰고(서버 변경을 받을 필요가 없을 때), `Full`은 앱 진입, 주기 동기화, 서버 푸시 신호에서 쓴다.

## 8-2. push 루프

```kotlin
private suspend fun push(): SyncResult {
    repeat(MAX_PUSH_ROUNDS) {
        val pending = dao.getPending(PUSH_BATCH)
        if (pending.isEmpty()) return SyncResult.Success

        for (note in pending) {
            val stop = when (note.syncState) {
                SyncState.PendingUpsert -> pushUpsert(note)
                SyncState.PendingDelete -> pushDelete(note)
                else -> null
            }
            if (stop != null) return stop             // Retry / Unauthorized면 중단
        }
    }
    return SyncResult.Success                          // 라운드 한도: 남은 건은 다음 동기화에서
}
```

- 처리 중에 사용자가 새로 고친 항목도 **다음 라운드에서** 다시 읽힌다.
- 충돌을 병합한 항목은 다시 `PendingUpsert`가 되어 다음 라운드에서 올라간다. 라운드 상한이 무한 반복을 막는다.
- `Failed` 항목은 `getPending`에 포함되지 않으므로 같은 거부를 반복하지 않는다.

## 8-3. 올리는 도중에 또 고친 경우

push는 네트워크 호출이라 수 초가 걸릴 수 있고, 그 사이 사용자는 같은 메모를 또 고칠 수 있다.

```text
t0  엔진이 메모 A(revision 3)를 읽고 PUT 시작
t1  사용자가 A를 또 수정 -> revision 4, 상태는 PendingUpsert
t2  PUT 응답(성공, version 7) 도착
```

t2에서 "A를 Synced로 표시"하면 revision 4의 변경은 **서버에 올라간 적이 없는데 올라간 것으로 처리되어 영원히 동기화되지 않는다.** `localRevision`이 같을 때만 `Synced`로 바꾼다.

```kotlin
private suspend fun pushUpsert(note: NoteEntity): SyncResult? =
    when (val result = remote.upsert(note)) {
        is RemoteResult.Success -> {
            db.withTransaction {
                // 서버 버전은 항상 갱신한다 (다음 push의 baseVersion이 되어야 자기 자신과 충돌하지 않는다)
                dao.updateServerVersion(note.id, result.value.version)
                // 그 사이 또 고치지 않았을 때만 Synced로
                dao.markSyncedIfUnchanged(note.id, note.localRevision)
            }
            null
        }
        is RemoteResult.Conflict -> { resolveUpsertConflict(note, result.current); null }
        is RemoteResult.Rejected -> { dao.markFailed(note.id, note.localRevision, result.message); null }
        is RemoteResult.Transient -> SyncResult.Retry(result.cause)
        RemoteResult.Unauthorized -> SyncResult.Unauthorized
    }
```

그 사이 또 고쳤다면 행은 `PendingUpsert`로 남고 `serverVersion`만 최신이 되어서, 다음 라운드에서 새 내용이 올바른 `baseVersion`으로 올라간다.

## 8-4. 삭제 push

```kotlin
private suspend fun pushDelete(note: NoteEntity): SyncResult? =
    when (val result = remote.delete(note.id, note.serverVersion)) {
        is RemoteResult.Success -> {                              // 404(이미 없음)도 Success로 분류됨
            dao.deleteIfPendingDelete(note.id)
            null
        }
        is RemoteResult.Conflict -> {
            // 지우려는 사이 다른 기기에서 수정됨 -> "수정 우선": 삭제를 취소하고 서버의 값을 받는다
            db.withTransaction { dao.upsert(result.current.toEntity()) }
            null
        }
        is RemoteResult.Rejected -> { dao.markFailed(note.id, note.localRevision, result.message); null }
        is RemoteResult.Transient -> SyncResult.Retry(result.cause)
        RemoteResult.Unauthorized -> SyncResult.Unauthorized
    }
```

삭제가 영구 거부(예: 권한 없음)되면 행은 `Failed`가 되어 목록에 다시 나타나고 오류 배지가 붙는다. 사용자는 다시 삭제하거나 그대로 둘 수 있다.

## 8-5. 응답을 잃어버린 재시도

서버는 PUT을 처리했는데 응답이 도중에 끊기면, 앱은 실패한 줄 알고 같은 요청을 다시 보낸다.

```text
1차 PUT(baseVersion=0) -> 서버 처리됨(version=1), 응답 유실 -> 앱은 Transient로 보고 재시도 예약
2차 PUT(baseVersion=0) -> 서버: 현재 version=1 ≠ 0 -> 409 + current(내용은 우리가 보낸 것과 같다)
```

이 경우 충돌 해결에서 **병합 결과가 서버의 현재 값과 같으면 다시 보내지 않고 바로 `Synced`로 표시**한다. (10-3) 별도의 중복 제거 로직 없이 "클라이언트 UUID + 버전 + 충돌 해결"만으로 안전하게 처리된다.

<br>

# 9. Pull: 서버 변경 가져오기

## 9-1. 커서 기반 증분 가져오기

매번 전체를 내려받지 않고 "마지막으로 받은 지점(커서) 이후의 변경"만 받는다.

```kotlin
private suspend fun pull(): SyncResult {
    val fullResync = dao.getMeta(KEY_RESYNC_PENDING) == "1"
    var cursor = if (fullResync) null else dao.getMeta(KEY_CURSOR)
    val seenIds = if (fullResync) mutableSetOf<String>() else null

    repeat(MAX_PULL_PAGES) {
        when (val result = remote.changes(cursor, PAGE_SIZE)) {
            is RemoteResult.Success -> {
                val page = result.value

                // 데이터 반영과 커서 저장을 한 트랜잭션으로. 둘 중 하나만 저장되는 상태가 없다
                db.withTransaction {
                    page.items.forEach { applyRemote(it) }
                    page.nextCursor?.let { dao.putMeta(SyncMetadataEntity(KEY_CURSOR, it)) }
                }

                seenIds?.addAll(page.items.map { it.id })
                cursor = page.nextCursor ?: cursor

                if (!page.hasMore) {
                    if (seenIds != null) finishFullResync(seenIds)
                    return SyncResult.Success
                }
            }

            is RemoteResult.Rejected -> {
                if (result.code == 410 && !fullResync) {
                    // 커서가 만료됨(서버가 오래된 변경 이력을 정리함) -> 처음부터 다시 받는다
                    db.withTransaction {
                        dao.putMeta(SyncMetadataEntity(KEY_RESYNC_PENDING, "1"))
                        dao.deleteMeta(KEY_CURSOR)
                    }
                    return pull()
                }
                return SyncResult.Retry(null)
            }

            is RemoteResult.Transient -> return SyncResult.Retry(result.cause)
            RemoteResult.Unauthorized -> return SyncResult.Unauthorized
            is RemoteResult.Conflict -> return SyncResult.Retry(null)      // changes에서는 의미 없음
        }
    }
    return SyncResult.Success                                              // 페이지 한도: 커서가 저장되어 있으니 다음에 이어 받는다
}
```

## 9-2. 변경 하나를 로컬에 반영하는 규칙

```kotlin
private suspend fun applyRemote(dto: NoteDto) {
    val local = dao.getById(dto.id)
    when {
        // 1) 로컬에 아직 서버에 못 보낸 변경이 있으면 건드리지 않는다. push 단계에서 충돌로 해결된다
        local != null && local.syncState != SyncState.Synced -> return

        // 2) 이미 알고 있는 버전이거나 더 오래된 변경이면 무시한다 (중복 전달, 순서 뒤바뀜, 내 변경의 되돌아옴)
        local != null && dto.version <= local.serverVersion -> return

        // 3) 서버에서 삭제됨
        dto.deleted -> dao.deleteById(dto.id)

        // 4) 새로 생겼거나 수정됨
        else -> dao.upsert(dto.toEntity())
    }
}
```

| 규칙 | 지키지 않으면 |
| --- | --- |
| **dirty 행은 덮어쓰지 않는다** | pull이 로컬의 미전송 변경을 서버 값으로 덮어써서 **사용자의 편집이 사라진다** |
| **버전이 같거나 낮으면 무시** | 같은 변경이 두 번 전달되거나 순서가 바뀌어도 상태가 뒤로 가지 않는다. 내가 올린 변경이 변경 목록으로 돌아와도 무해하다 |
| **커서는 데이터와 같은 트랜잭션** | 앱이 중간에 종료되면 "커서는 갔는데 데이터는 없음"(변경 유실) 또는 "데이터는 있는데 커서는 그대로"(중복 반영)가 된다. 후자는 규칙 2로 무해하지만 전자는 복구할 수 없다 |

변경 하나가 이 함수를 여러 번 거쳐도 결과가 같다. 즉 **pull은 멱등**하다.

## 9-3. 첫 동기화

커서가 없으면 서버의 전체 목록을 페이지 단위로 받는 것과 같다. 이 시간 동안 화면에는 "처음 동기화 중"을 보여준다. 로컬이 비어 있고 커서도 없으면 빈 상태 문구("메모가 없어요")를 보여주면 안 된다. (12장)

## 9-4. 커서 만료(410)와 전체 재동기화

서버는 삭제 표시(tombstone)를 무한정 보관하지 않는다. 앱이 보관 기간보다 오래 오프라인이었다면 그 사이의 삭제를 알 수 없다. 이때는 처음부터 다시 받고, **이번에 서버가 내려주지 않은 `Synced` 행은 서버에서 삭제된 것으로 보고 정리**한다.

```kotlin
private suspend fun finishFullResync(seenIds: Set<String>) {
    // 서버 목록에 없는데 로컬에 Synced로 남아 있는 행 = 보관 기간 중 서버에서 삭제된 항목
    val missing = dao.getSyncedIds().filterNot { it in seenIds }
    missing.chunked(500).forEach { dao.deleteSyncedByIds(it) }     // SQLite 변수 개수 제한을 피해 나눠서 삭제
    dao.deleteMeta(KEY_RESYNC_PENDING)
}
```

- 로컬 변경이 있는 행(`Pending*`, `Failed`)은 삭제하지 않는다. 서버에 없다면 push로 다시 올라간다.
- 전체 재동기화가 중간에 중단되면 `resync_pending` 플래그가 남아 있으므로 다음 실행에서 처음부터 다시 시작한다. 정리 단계를 건너뛰는 일이 없다.

<br>

# 10. 충돌 해결

## 10-1. 충돌은 언제 생기는가

서버가 `baseVersion`이 다르다고 409를 돌려줄 때다. "내가 마지막으로 본 이후에 다른 곳에서 먼저 고쳤다"는 뜻이다.

## 10-2. 전략 비교

| 전략 | 방식 | 장점 | 단점 |
| --- | --- | --- | --- |
| 서버 수신 순서 LWW | 나중에 도착한 요청이 이김 | 구현이 가장 쉬움 | 먼저 고친 사람의 변경이 **조용히 사라짐** |
| 클라이언트 시각 LWW | 기기 시각이 늦은 쪽이 이김 | 단순 | 기기 시계 오차에 취약 (**쓰지 않는다**) |
| **버전 감지 + 필드 단위 병합** (이 문서) | 409를 받으면 내가 바꾼 필드만 지키고 나머지는 서버 값을 받는다 | 서로 다른 필드를 고쳤다면 둘 다 보존. 규칙이 단순 | 같은 필드를 양쪽에서 고친 경우는 정책이 필요 |
| 충돌 사본 | 로컬 내용을 별도 항목으로 보존 | 손실 없음 | 사용자가 정리해야 함 |
| 텍스트 3-way 병합 / CRDT | 문장·문자 단위 병합 | 협업 편집에 적합 | 구현 복잡, 기준 문서(base) 저장 필요 |

이 문서는 **필드 단위 병합**을 기본으로 한다. 같은 필드를 양쪽에서 고친 경우는 로컬 값을 지킨다(사용자의 최근 의도를 보존). 긴 본문처럼 손실이 치명적인 필드는 "충돌 사본"으로 보존하는 확장을 고려한다.

## 10-3. 병합 함수

```kotlin
data class NoteFields(val title: String, val content: String)

/**
 * local: 내 현재 값, dirty: 내가 마지막 동기화 이후 바꾼 필드, remote: 서버의 현재 값
 * 내가 바꾼 필드는 내 값을, 바꾸지 않은 필드는 서버 값을 쓴다
 */
fun mergeNote(local: NoteFields, dirty: Set<NoteField>, remote: NoteFields): NoteFields = NoteFields(
    title = if (NoteField.Title in dirty) local.title else remote.title,
    content = if (NoteField.Content in dirty) local.content else remote.content,
)
```

| 상황 | 결과 |
| --- | --- |
| 나는 제목만, 서버는 본문만 수정 | 내 제목 + 서버 본문 (둘 다 보존) |
| 양쪽 모두 같은 필드 수정 | 내 값 (정책) |
| 내가 아무것도 안 바꿈 (dirty 비어 있음) | 서버 값 그대로 |

외부 의존이 없는 순수 함수라서 단위 테스트가 쉽다. (14장)

## 10-4. 충돌 처리

```kotlin
private suspend fun resolveUpsertConflict(pushed: NoteEntity, remoteCurrent: NoteDto) {
    db.withTransaction {
        // push하는 사이 로컬이 또 바뀌었을 수 있으므로 최신 행을 다시 읽는다
        val latest = dao.getById(pushed.id) ?: return@withTransaction

        // 서버에서는 삭제된 상태인데 나는 수정했다 -> "수정 우선": 같은 내용을 서버의 최신 버전을 기준으로 다시 올린다
        if (remoteCurrent.deleted) {
            dao.upsert(latest.copy(serverVersion = remoteCurrent.version, localRevision = latest.localRevision + 1))
            return@withTransaction
        }

        val merged = mergeNote(
            local = NoteFields(latest.title, latest.content),
            dirty = latest.dirtyFields,
            remote = NoteFields(remoteCurrent.title, remoteCurrent.content),
        )

        if (merged == NoteFields(remoteCurrent.title, remoteCurrent.content)) {
            // 병합 결과가 서버와 같다 = 보낼 게 없다. (응답을 잃어버린 재시도, 같은 내용을 양쪽에서 고친 경우)
            dao.upsert(remoteCurrent.toEntity().copy(localRevision = latest.localRevision))
        } else {
            dao.upsert(
                latest.copy(
                    title = merged.title,
                    content = merged.content,
                    serverVersion = remoteCurrent.version,      // 새 기준 버전
                    localRevision = latest.localRevision + 1,
                    syncState = SyncState.PendingUpsert,        // 병합본을 다시 올린다
                    lastError = null,
                )
            )
        }
    }
}
```

- `serverVersion`을 서버의 현재 버전으로 올려야 다음 push가 같은 이유로 또 409가 나지 않는다.
- 병합한 결과가 다시 409를 만나면(그 사이 또 다른 기기가 고침) 같은 과정을 반복한다. push 라운드 상한이 무한 반복을 막는다.

## 10-5. 삭제와 수정의 충돌

| 상황 | 정책 | 이유 |
| --- | --- | --- |
| 내가 삭제, 서버에서는 그 사이 수정됨 | **수정 우선**: 삭제를 취소하고 서버 값을 받는다 (8-4) | 데이터를 잃는 쪽보다 되살리는 쪽이 안전 |
| 내가 수정, 서버에서는 삭제됨 | **수정 우선**: 내 내용을 다시 올린다 (10-4) | 같은 이유 |
| 양쪽 모두 삭제 | 서버가 404를 돌려주면 성공 처리 | 목적이 같다 |

삭제를 더 우선해야 하는 서비스(보안/개인정보)라면 정책을 반대로 바꾼다. 중요한 것은 정책을 **한 곳에서 명시적으로** 정하는 것이다.

<br>

# 11. WorkManager 스케줄링과 계정 처리

## 11-1. Worker

```kotlin
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted params: WorkerParameters,
    private val engine: SyncEngine,
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        val mode = inputData.getString(KEY_MODE)
            ?.let { name -> SyncMode.entries.firstOrNull { it.name == name } }
            ?: SyncMode.Full

        return when (engine.sync(mode)) {
            SyncResult.Success -> Result.success()
            is SyncResult.Retry ->
                if (runAttemptCount < MAX_ATTEMPTS) Result.retry() else Result.failure()   // 남은 변경은 다음 트리거에서
            SyncResult.Unauthorized -> Result.failure()                                    // 로그인이 필요. 재시도해도 소용없음
        }
    }

    companion object {
        const val KEY_MODE = "mode"
        private const val MAX_ATTEMPTS = 8
    }
}
```

`engine.sync()` 안에서 `catch (e: Exception)`으로 모든 예외를 삼키지 않는다. 취소(`CancellationException`)가 전파되어야 WorkManager가 작업을 올바르게 중단한다.

## 11-2. Scheduler

```kotlin
interface SyncScheduler {
    fun requestSync(mode: SyncMode = SyncMode.PushOnly)
    fun schedulePeriodic()
    fun cancelAll()
}

@Singleton
class WorkManagerSyncScheduler @Inject constructor(
    @ApplicationContext private val context: Context,
) : SyncScheduler {

    private val workManager get() = WorkManager.getInstance(context)

    private val connected = Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED)
        .build()

    override fun requestSync(mode: SyncMode) {
        val request = OneTimeWorkRequestBuilder<SyncWorker>()
            .setConstraints(connected)
            .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
            .setInputData(workDataOf(SyncWorker.KEY_MODE to mode.name))
            .build()

        // APPEND_OR_REPLACE: 이미 실행 중이면 그 뒤에 이어서 실행한다.
        // KEEP이면 "실행 중에 들어온 변경"의 요청이 무시되어 마지막 변경이 올라가지 않을 수 있다
        workManager.enqueueUniqueWork(WORK_NAME, ExistingWorkPolicy.APPEND_OR_REPLACE, request)
    }

    override fun schedulePeriodic() {
        val request = PeriodicWorkRequestBuilder<SyncWorker>(6, TimeUnit.HOURS)
            .setConstraints(connected)
            .setInputData(workDataOf(SyncWorker.KEY_MODE to SyncMode.Full.name))
            .build()
        workManager.enqueueUniquePeriodicWork(PERIODIC_NAME, ExistingPeriodicWorkPolicy.KEEP, request)
    }

    override fun cancelAll() {
        workManager.cancelUniqueWork(WORK_NAME)
        workManager.cancelUniqueWork(PERIODIC_NAME)
    }

    companion object {
        const val WORK_NAME = "notes_sync"
        const val PERIODIC_NAME = "notes_sync_periodic"
    }
}
```

`NetworkType.CONNECTED` 제약이 있으므로 오프라인에서 요청한 작업은 대기하다가 **연결되면 자동으로 실행**된다. 네트워크 복구를 앱이 직접 감지할 필요가 없다.

## 11-3. 동기화를 언제 요청하는가

| 시점 | 모드 | 방법 |
| --- | --- | --- |
| 로컬 변경 직후 (저장, 삭제) | `PushOnly` | Repository가 변경이 있을 때 `requestSync()` |
| 앱이 포그라운드로 올 때 | `Full` | 프로세스 라이프사이클 관찰 (최소 간격 두기) |
| 주기적 | `Full` | `schedulePeriodic()` (WorkManager 주기 작업의 최소 간격은 15분) |
| 서버가 변경을 알릴 때 | `Full` | FCM data 메시지 `type=sync` 수신 시 `requestSync(Full)` |
| 로그인 직후 | `Full` | 첫 동기화 |
| 사용자가 당겨서 새로고침 | `Full` | `requestSync(Full)` |

```kotlin
// Application.onCreate
ProcessLifecycleOwner.get().lifecycle.addObserver(LifecycleEventObserver { _, event ->
    if (event == Lifecycle.Event.ON_START) {
        val now = SystemClock.elapsedRealtime()
        if (now - lastForegroundSync > 60_000) {          // 포그라운드 전환이 잦아도 1분에 한 번만
            lastForegroundSync = now
            syncScheduler.requestSync(SyncMode.Full)
        }
    }
})
```

## 11-4. 사용자 입력을 저장할 때 debounce

타이핑마다 저장하면 매 글자마다 DB 쓰기와 WorkManager 요청이 일어난다. 입력은 **ViewModel에서 debounce한 뒤** 저장한다. (13장) Repository는 "바뀐 게 없으면 아무것도 하지 않으므로" 같은 내용의 재저장은 비용이 없다.

## 11-5. 계정과 로그아웃

동기화되지 않은 변경이 남은 채로 로그아웃하면 그 변경을 영원히 잃고, 다른 사용자가 로그인하면 **이전 사용자의 데이터를 볼 수 있다.**

| 상황 | 정책 |
| --- | --- |
| 사용자가 직접 로그아웃 | 동기화되지 않은 변경이 있으면 **먼저 경고**하고, 확인하면 동기화 작업을 취소하고 로컬 DB를 비운다 |
| 세션 만료(토큰 갱신 실패)로 강제 로그아웃 | 로컬 데이터는 **유지**한다. 다시 로그인하면 이어서 동기화된다 |
| 다른 계정으로 로그인 | 로컬 DB의 소유자(`owner`)가 다르면 DB를 비우고 시작 |

```kotlin
sealed interface SignOutResult {
    data object Done : SignOutResult
    data class HasUnsyncedChanges(val count: Int) : SignOutResult
}

suspend fun signOut(force: Boolean): SignOutResult {
    val unsynced = dao.countUnsynced()
    if (unsynced > 0 && !force) return SignOutResult.HasUnsyncedChanges(unsynced)

    syncScheduler.cancelAll()
    withContext(Dispatchers.IO) { db.clearAllTables() }      // 메인 스레드에서 호출하면 안 된다
    return SignOutResult.Done
}

/** 로그인 직후 */
suspend fun onSignedIn(userId: String) {
    val owner = dao.getMeta(KEY_OWNER)
    if (owner != null && owner != userId) {
        syncScheduler.cancelAll()
        withContext(Dispatchers.IO) { db.clearAllTables() }
    }
    dao.putMeta(SyncMetadataEntity(KEY_OWNER, userId))
    syncScheduler.requestSync(SyncMode.Full)
    syncScheduler.schedulePeriodic()
}
```

사용자별로 DB 파일을 분리(`notes_{uid}.db`)하는 방법도 있다. 계정 전환이 잦다면 분리가 더 안전하고, 단순한 앱이라면 소유자 확인 후 비우는 방식으로 충분하다.

## 11-6. WorkManager 초기화 (Hilt)

```kotlin
@HiltAndroidApp
class App : Application(), Configuration.Provider {

    @Inject lateinit var workerFactory: HiltWorkerFactory

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder().setWorkerFactory(workerFactory).build()
}
```

```xml
<!-- 기본 초기화를 끄고 위의 구성을 사용 -->
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <meta-data
        android:name="androidx.work.WorkManagerInitializer"
        android:value="androidx.startup"
        tools:node="remove" />
</provider>
```

<br>

# 12. 동기화 상태 UI

## 12-1. 사용자가 알아야 하는 것

| 상태 | 문구 예 |
| --- | --- |
| 모두 동기화됨 | (표시하지 않거나 "동기화됨") |
| 동기화 중 | "동기화 중…" |
| 대기 중 (오프라인 포함) | "3개의 변경사항이 동기화를 기다리고 있어요" |
| 실패한 항목 있음 | "동기화하지 못한 메모 2개" + 항목별 재시도 |
| 처음 동기화 중 | "메모를 불러오는 중이에요" (**빈 목록 문구 대신**) |

오프라인에서는 사용자가 아무 문제 없이 앱을 쓸 수 있어야 하므로, "오프라인입니다" 같은 **경고가 아니라 안내**로 표현한다. 변경이 안전하게 저장되었고 연결되면 올라간다는 점을 알려준다.

## 12-2. 상태 모델과 Monitor

```kotlin
sealed interface SyncStatus {
    data object UpToDate : SyncStatus
    data object Syncing : SyncStatus
    data class Pending(val count: Int) : SyncStatus
    data class Failed(val count: Int) : SyncStatus
}

@Singleton
class SyncStatusMonitor @Inject constructor(
    dao: NoteDao,
    @ApplicationContext context: Context,
) {
    val status: Flow<SyncStatus> = combine(
        dao.observePendingCount(),
        dao.observeFailedCount(),
        WorkManager.getInstance(context)
            .getWorkInfosForUniqueWorkFlow(WorkManagerSyncScheduler.WORK_NAME)
            .map { infos -> infos.any { it.state == WorkInfo.State.RUNNING } },
    ) { pending, failed, running ->
        when {
            running -> SyncStatus.Syncing
            failed > 0 -> SyncStatus.Failed(failed)
            pending > 0 -> SyncStatus.Pending(pending)
            else -> SyncStatus.UpToDate
        }
    }.distinctUntilChanged()
}
```

`getWorkInfosForUniqueWorkFlow`는 WorkManager 2.8 이상에서 제공된다.

## 12-3. 항목별 배지

| `NoteSyncStatus` | 표시 |
| --- | --- |
| `Synced` | 없음 |
| `Pending` | 작은 구름/시계 아이콘 (선택) |
| `Failed` | 경고 아이콘 + 탭하면 이유와 "다시 시도" |

모든 행에 배지를 붙이면 화면이 시끄러워진다. **대기 중은 목록 상단의 요약으로, 실패는 항목에 직접** 표시하는 편이 낫다.

## 12-4. 연결 상태는 힌트일 뿐이다

```kotlin
@Singleton
class ConnectivityObserver @Inject constructor(
    @ApplicationContext context: Context,
) {
    private val cm = context.getSystemService(ConnectivityManager::class.java)

    val isOnline: Flow<Boolean> = callbackFlow {
        val callback = object : ConnectivityManager.NetworkCallback() {
            override fun onAvailable(network: Network) { trySend(true) }
            override fun onLost(network: Network) { trySend(false) }
        }
        trySend(cm.currentOnline())
        cm.registerDefaultNetworkCallback(callback)
        awaitClose { cm.unregisterNetworkCallback(callback) }
    }.distinctUntilChanged()

    private fun ConnectivityManager.currentOnline(): Boolean =
        getNetworkCapabilities(activeNetwork)?.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET) == true
}
```

`ACCESS_NETWORK_STATE` 권한이 필요하다. 연결됨이 **서버에 닿는다**는 뜻은 아니다. (공용 와이파이의 로그인 페이지, 서버 장애) 오프라인 안내는 보조 정보로만 쓰고, 동기화가 실제로 실패했는지는 `SyncStatus`(대기/실패)로 판단한다.

<br>

# 13. MVI에서의 상태 관리

## 13-1. 무엇을 어디에 두는가

| 종류 | 위치 | 이유 |
| --- | --- | --- |
| 메모 목록 | `UiState` (Room `Flow`에서 파생) | 원천은 DB 하나 |
| 동기화 상태 | `UiState` (`SyncStatusMonitor`에서 파생) | 화면 상단 안내 |
| 첫 동기화 완료 여부 | `UiState` (`sync_metadata`의 커서 존재 여부) | 빈 목록 문구와 "처음 동기화 중"을 구분 |
| 편집 중인 제목/본문 | 편집 화면의 `UiState` | 입력 반응은 즉시 (DB 저장은 debounce) |
| 사용자가 편집을 시작했는가 | ViewModel 내부 필드 | 서버 변경이 들어와도 입력 중인 내용을 덮지 않기 위함 |
| 저장 / 삭제 / 새로고침 | `Intent` | 사용자 입력 |
| 화면 닫기 | `Effect` | 1회성 |

오프라인 우선 구조에서는 저장이 로컬 쓰기라서 **저장 실패 상태가 사실상 필요 없다.** 이전 문서의 `UiState`(Loading/Error)는 첫 동기화 같은 예외 상황에만 쓰면 된다.

## 13-2. 목록 화면

```kotlin
data class NoteListState(
    val notes: List<Note> = emptyList(),
    val isLoading: Boolean = true,              // Room의 첫 방출 전
    val syncStatus: SyncStatus = SyncStatus.UpToDate,
    val isOnline: Boolean = true,
    val initialSyncDone: Boolean = false,
) {
    /** 로컬이 비어 있고 첫 동기화가 끝나지 않았다면 "없음"이 아니라 "불러오는 중" */
    val showInitialSync: Boolean get() = !isLoading && notes.isEmpty() && !initialSyncDone
}

sealed interface NoteListIntent {
    data object Refresh : NoteListIntent
    data class Delete(val id: String) : NoteListIntent
    data class RetryFailed(val id: String) : NoteListIntent
}

@HiltViewModel
class NoteListViewModel @Inject constructor(
    private val repository: NoteRepository,
    private val syncScheduler: SyncScheduler,
    private val dao: NoteDao,
    syncStatusMonitor: SyncStatusMonitor,
    connectivityObserver: ConnectivityObserver,
) : ViewModel() {

    val state: StateFlow<NoteListState> = combine(
        repository.observeNotes(),
        syncStatusMonitor.status,
        connectivityObserver.isOnline,
        dao.observeMeta(SyncKeys.CURSOR).map { it != null },
    ) { notes, status, online, initialDone ->
        NoteListState(
            notes = notes,
            isLoading = false,
            syncStatus = status,
            isOnline = online,
            initialSyncDone = initialDone,
        )
    }.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), NoteListState())

    fun onIntent(intent: NoteListIntent) {
        when (intent) {
            NoteListIntent.Refresh -> syncScheduler.requestSync(SyncMode.Full)
            is NoteListIntent.Delete -> viewModelScope.launch { repository.delete(intent.id) }
            is NoteListIntent.RetryFailed -> viewModelScope.launch { repository.retryFailed(intent.id) }
        }
    }
}

object SyncKeys {
    const val CURSOR = "cursor"
    const val OWNER = "owner"
}
```

목록이 `Room Flow`에서 오므로 동기화가 변경을 반영하면 **화면이 자동으로 갱신**된다. ViewModel은 "새로고침 완료"를 기다리지 않는다.

## 13-3. 편집 화면: 입력 → debounce 저장

```kotlin
data class NoteEditorState(
    val title: String = "",
    val content: String = "",
    val isLoaded: Boolean = false,
    val syncStatus: NoteSyncStatus? = null,
)

sealed interface NoteEditorIntent {
    data class TitleChanged(val title: String) : NoteEditorIntent
    data class ContentChanged(val content: String) : NoteEditorIntent
    data object Flush : NoteEditorIntent           // 화면을 떠날 때 (ON_STOP)
    data object Delete : NoteEditorIntent
}

sealed interface NoteEditorEffect {
    data object Close : NoteEditorEffect
}

@HiltViewModel
class NoteEditorViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    private val repository: NoteRepository,
) : ViewModel() {

    // 새 메모면 ID를 미리 만들어 두고, 프로세스가 죽었다 살아나도 같은 ID를 쓴다
    private val noteId: String = savedStateHandle.get<String>("noteId")
        ?: UUID.randomUUID().toString().also { savedStateHandle["noteId"] = it }

    private val _state = MutableStateFlow(NoteEditorState())
    val state = _state.asStateFlow()

    private val _effect = Channel<NoteEditorEffect>(Channel.BUFFERED)
    val effect = _effect.receiveAsFlow()

    private val edits = MutableSharedFlow<Unit>(extraBufferCapacity = 1, onBufferOverflow = BufferOverflow.DROP_OLDEST)
    private var userEdited = false
    private var existsLocally = false

    init {
        // 기존 메모 불러오기. 서버에서 온 변경은 "사용자가 아직 고치지 않았을 때만" 입력창에 반영한다
        viewModelScope.launch {
            repository.observeNote(noteId).collect { note ->
                existsLocally = note != null
                _state.update { s ->
                    when {
                        note == null -> s.copy(isLoaded = true)
                        userEdited -> s.copy(isLoaded = true, syncStatus = note.syncStatus)   // 입력 중인 내용은 덮지 않는다
                        else -> s.copy(
                            title = note.title, content = note.content,
                            isLoaded = true, syncStatus = note.syncStatus,
                        )
                    }
                }
            }
        }

        // 입력이 500ms 멈추면 저장
        viewModelScope.launch {
            edits.debounce(500).collect { saveNow() }
        }
    }

    fun onIntent(intent: NoteEditorIntent) {
        when (intent) {
            is NoteEditorIntent.TitleChanged -> onEdit { it.copy(title = intent.title) }
            is NoteEditorIntent.ContentChanged -> onEdit { it.copy(content = intent.content) }
            NoteEditorIntent.Flush -> viewModelScope.launch { saveNow() }
            NoteEditorIntent.Delete -> viewModelScope.launch {
                repository.delete(noteId)
                _effect.send(NoteEditorEffect.Close)
            }
        }
    }

    private fun onEdit(transform: (NoteEditorState) -> NoteEditorState) {
        userEdited = true
        _state.update(transform)          // 입력창은 즉시 반영
        edits.tryEmit(Unit)               // 저장은 debounce 후
    }

    private suspend fun saveNow() {
        if (!userEdited) return
        val s = _state.value
        if (!existsLocally && s.title.isBlank() && s.content.isBlank()) return    // 빈 새 메모는 저장하지 않는다
        repository.save(noteId, s.title, s.content)
    }
}
```

- **`ON_STOP`에서 `Flush`를 보낸다.** debounce 중에 화면을 닫으면 마지막 입력이 저장되지 않는다. `onCleared()`에서는 `viewModelScope`가 이미 취소되어 저장할 수 없다.
- 입력창이 서버 변경으로 덮어써지면 커서가 튄다. 사용자가 입력을 시작한 뒤에는 입력창을 건드리지 않고 `syncStatus`만 갱신한다.
- 사용자가 입력 중이던 메모에 서버 변경이 들어와도 그 행은 `PendingUpsert`(dirty)라 pull이 덮어쓰지 않는다. 충돌은 push 시점에 필드 단위로 해결된다.

## 13-4. 화면

```kotlin
@Composable
fun NoteListScreen(
    onOpenNote: (String) -> Unit,
    viewModel: NoteListViewModel = hiltViewModel(),
) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    Column(Modifier.fillMaxSize()) {
        SyncStatusBar(state.syncStatus, state.isOnline)

        when {
            state.isLoading -> Unit
            state.showInitialSync -> InitialSyncView()
            state.notes.isEmpty() -> EmptyNotesView()
            else -> PullToRefreshBox(
                isRefreshing = state.syncStatus == SyncStatus.Syncing,
                onRefresh = { viewModel.onIntent(NoteListIntent.Refresh) },
                modifier = Modifier.fillMaxSize(),
            ) {
                LazyColumn(Modifier.fillMaxSize()) {
                    items(state.notes, key = { it.id }) { note ->
                        NoteRow(
                            note = note,
                            onClick = { onOpenNote(note.id) },
                            onRetry = { viewModel.onIntent(NoteListIntent.RetryFailed(note.id)) },
                        )
                    }
                }
            }
        }
    }
}

@Composable
private fun SyncStatusBar(status: SyncStatus, isOnline: Boolean) {
    val text = when (status) {
        SyncStatus.UpToDate -> null
        SyncStatus.Syncing -> stringResource(R.string.sync_syncing)
        is SyncStatus.Pending ->
            if (isOnline) stringResource(R.string.sync_pending, status.count)
            else stringResource(R.string.sync_pending_offline, status.count)
        is SyncStatus.Failed -> stringResource(R.string.sync_failed, status.count)
    } ?: return

    Surface(color = MaterialTheme.colorScheme.surfaceVariant, modifier = Modifier.fillMaxWidth()) {
        Text(text, modifier = Modifier.padding(horizontal = 16.dp, vertical = 8.dp), style = MaterialTheme.typography.bodySmall)
    }
}
```

편집 화면은 `TextField` 두 개의 `onValueChange`에서 `TitleChanged` / `ContentChanged`를 보내고, `LifecycleEventEffect(Lifecycle.Event.ON_STOP) { viewModel.onIntent(NoteEditorIntent.Flush) }`를 둔다.

<br>

# 14. 테스트

## 14-1. 순수 함수: 병합

```kotlin
class MergeNoteTest {

    private val base = NoteFields("제목", "본문")

    @Test fun 서로_다른_필드를_고쳤다면_둘_다_보존한다() {
        val local = NoteFields("내가 바꾼 제목", "본문")
        val remote = NoteFields("제목", "서버에서 바꾼 본문")

        val merged = mergeNote(local, dirty = setOf(NoteField.Title), remote = remote)

        assertEquals(NoteFields("내가 바꾼 제목", "서버에서 바꾼 본문"), merged)
    }

    @Test fun 같은_필드를_양쪽에서_고치면_로컬_값을_쓴다() {
        val merged = mergeNote(
            local = NoteFields("내 제목", "본문"),
            dirty = setOf(NoteField.Title),
            remote = NoteFields("서버 제목", "본문"),
        )
        assertEquals("내 제목", merged.title)
    }

    @Test fun 내가_바꾼_게_없으면_서버_값_그대로() {
        val remote = NoteFields("서버 제목", "서버 본문")
        assertEquals(remote, mergeNote(base, dirty = emptySet(), remote = remote))
    }
}
```

## 14-2. 엔진: 인메모리 Room + Fake 서버

실제 `SyncEngine`과 실제 Room(인메모리)을 쓰고, 서버만 Fake로 대체한다. Robolectric 또는 계측 테스트에서 실행한다.

```kotlin
class FakeNoteRemote : NoteRemoteDataSource {

    val server = mutableMapOf<String, NoteDto>()
    private val feed = mutableListOf<NoteDto>()          // 변경 피드. 커서 = 인덱스

    var offline = false
    var rejectUpsert = false
    var upsertCalls = 0
    var onBeforeUpsertResponse: suspend () -> Unit = {}   // 응답 직전에 끼어들기 (동기화 중 편집 재현)

    private var nextVersion = 1L

    /** 다른 기기가 서버에 변경을 만든 상황 */
    fun serverWrite(id: String, title: String, content: String, deleted: Boolean = false): NoteDto {
        val dto = NoteDto(id, title, content, version = nextVersion++, deleted = deleted, updatedAt = 0)
        server[id] = dto
        feed += dto
        return dto
    }

    override suspend fun upsert(note: NoteEntity): RemoteResult<NoteDto> {
        upsertCalls++
        if (offline) return RemoteResult.Transient(IOException("offline"))
        if (rejectUpsert) return RemoteResult.Rejected(422, "invalid")

        val current = server[note.id]
        val currentVersion = current?.version ?: 0
        if (note.serverVersion != currentVersion) return RemoteResult.Conflict(current!!)

        val saved = serverWrite(note.id, note.title, note.content)
        onBeforeUpsertResponse()
        return RemoteResult.Success(saved)
    }

    override suspend fun delete(id: String, baseVersion: Long): RemoteResult<Unit> {
        if (offline) return RemoteResult.Transient(IOException("offline"))
        val current = server[id] ?: return RemoteResult.Success(Unit)       // 404 = 이미 없음 = 성공
        if (current.version != baseVersion) return RemoteResult.Conflict(current)
        serverWrite(id, current.title, current.content, deleted = true)
        return RemoteResult.Success(Unit)
    }

    override suspend fun changes(cursor: String?, limit: Int): RemoteResult<ChangesResponse> {
        if (offline) return RemoteResult.Transient(IOException("offline"))
        val from = cursor?.toInt() ?: 0
        val items = feed.drop(from).take(limit)
        val next = from + items.size
        return RemoteResult.Success(ChangesResponse(items, next.toString(), hasMore = next < feed.size))
    }
}
```

```kotlin
private suspend fun NoteRepository.edit(id: String, title: String, content: String) = save(id, title, content)

@Test
fun 오프라인에서_저장해도_로컬에_즉시_반영되고_대기_상태가_된다() = runTest {
    remote.offline = true
    repository.save("n1", "제목", "본문")

    val note = dao.getById("n1")!!
    assertEquals(SyncState.PendingUpsert, note.syncState)

    assertTrue(engine.sync() is SyncResult.Retry)                 // 서버에 못 올림
    assertEquals(SyncState.PendingUpsert, dao.getById("n1")!!.syncState)   // 변경은 그대로 보존
}

@Test
fun 연결되면_올라가고_Synced가_된다() = runTest {
    repository.save("n1", "제목", "본문")

    assertEquals(SyncResult.Success, engine.sync())

    val note = dao.getById("n1")!!
    assertEquals(SyncState.Synced, note.syncState)
    assertTrue(note.serverVersion > 0)
    assertTrue(note.dirtyFields.isEmpty())
}

@Test
fun 올리는_사이에_또_고치면_Synced로_표시하지_않는다() = runTest {
    repository.save("n1", "제목", "첫 본문")
    remote.onBeforeUpsertResponse = {
        repository.save("n1", "제목", "올리는 중에 고친 본문")      // 응답 직전에 사용자가 편집
    }

    engine.sync(SyncMode.PushOnly)

    val note = dao.getById("n1")!!
    assertEquals("올리는 중에 고친 본문", note.content)
    assertEquals(SyncState.Synced, note.syncState)                // 다음 라운드에서 다시 올라가 최종적으로 Synced
    assertEquals("올리는 중에 고친 본문", remote.server["n1"]!!.content)   // 서버에도 최신 내용
}

@Test
fun 서로_다른_필드를_고쳤다면_충돌이_병합된다() = runTest {
    repository.save("n1", "제목", "본문")
    engine.sync()                                                  // 서버에 version 1

    remote.serverWrite("n1", "제목", "서버에서 고친 본문")           // 다른 기기가 본문을 고침
    repository.save("n1", "내가 고친 제목", "본문")                  // 나는 제목을 고침 (아직 서버 버전 1을 기준으로 함)

    engine.sync(SyncMode.PushOnly)                                 // 409 -> 병합 -> 재전송

    val server = remote.server["n1"]!!
    assertEquals("내가 고친 제목", server.title)
    assertEquals("서버에서 고친 본문", server.content)
    assertEquals(SyncState.Synced, dao.getById("n1")!!.syncState)
}

@Test
fun 응답을_잃은_재시도는_중복_없이_Synced가_된다() = runTest {
    repository.save("n1", "제목", "본문")
    // 서버는 이미 처리했지만 앱은 모르는 상황
    remote.serverWrite("n1", "제목", "본문")

    engine.sync(SyncMode.PushOnly)                                 // baseVersion 0 -> 409 -> 병합 결과가 서버와 같음

    assertEquals(SyncState.Synced, dao.getById("n1")!!.syncState)
    assertEquals(1, remote.server.size)
}

@Test
fun pull은_로컬에_못_올린_변경을_덮어쓰지_않는다() = runTest {
    repository.save("n1", "제목", "본문")
    engine.sync()
    repository.save("n1", "제목", "내가 오프라인에서 고친 본문")      // dirty
    remote.serverWrite("n1", "제목", "서버 본문")

    remote.offline = false
    // push를 건너뛰고 pull만 시도하는 상황을 만들기 위해 rejectUpsert 사용
    remote.rejectUpsert = true
    engine.sync()

    assertEquals("내가 오프라인에서 고친 본문", dao.getById("n1")!!.content)   // 덮이지 않았다
}

@Test
fun 삭제하면_목록에서_사라지고_서버에도_반영된_뒤_행이_지워진다() = runTest {
    repository.save("n1", "제목", "본문")
    engine.sync()

    repository.delete("n1")
    assertEquals(SyncState.PendingDelete, dao.getById("n1")!!.syncState)
    assertTrue(repository.observeNotes().first().isEmpty())        // 목록에서는 즉시 숨겨짐

    engine.sync()

    assertNull(dao.getById("n1"))
    assertTrue(remote.server["n1"]!!.deleted)
}

@Test
fun 서버가_영구_거부하면_그_항목만_Failed가_되고_다른_항목은_계속된다() = runTest {
    repository.save("bad", "제목", "본문")
    remote.rejectUpsert = true
    engine.sync(SyncMode.PushOnly)
    assertEquals(SyncState.Failed, dao.getById("bad")!!.syncState)

    remote.rejectUpsert = false
    repository.save("good", "제목", "본문")
    engine.sync(SyncMode.PushOnly)

    assertEquals(SyncState.Synced, dao.getById("good")!!.syncState)
    assertEquals(SyncState.Failed, dao.getById("bad")!!.syncState)   // 자동 재시도하지 않는다
}

@Test
fun 서버의_새_항목이_pull로_들어오고_같은_변경을_다시_받아도_그대로다() = runTest {
    remote.serverWrite("n9", "서버 제목", "서버 본문")

    engine.sync()
    engine.sync()                                                  // 두 번 받아도 멱등

    assertEquals(1, dao.observeVisible().first().size)
    assertEquals("서버 제목", dao.getById("n9")!!.title)
}

@Test
fun 서버에서_삭제된_항목은_pull로_로컬에서도_사라진다() = runTest {
    remote.serverWrite("n1", "제목", "본문")
    engine.sync()

    remote.serverWrite("n1", "제목", "본문", deleted = true)
    engine.sync()

    assertNull(dao.getById("n1"))
}
```

## 14-3. Worker

```kotlin
@Test
fun 일시_오류면_재시도하고_성공이면_성공을_돌려준다() = runTest {
    val worker = TestListenableWorkerBuilder<SyncWorker>(context)
        .setWorkerFactory(testWorkerFactory(engine))
        .build()

    remote.offline = true
    repository.save("n1", "제목", "본문")
    assertEquals(ListenableWorker.Result.retry(), worker.doWork())

    remote.offline = false
    assertEquals(ListenableWorker.Result.success(), worker.doWork())
}
```

## 14-4. ViewModel

- 편집 화면: 입력을 빠르게 여러 번 바꿔도 500ms 뒤에 **한 번만** 저장되는지(`advanceTimeBy`), 빈 새 메모는 저장되지 않는지, `Flush`는 debounce를 기다리지 않고 저장하는지, 사용자가 입력을 시작한 뒤에는 `observeNote`의 새 값이 입력창을 덮어쓰지 않는지
- 목록 화면: 로컬이 비어 있고 커서가 없으면 `showInitialSync`가 `true`, 커서가 생기면 `false`

## 14-5. 수동 확인 체크리스트

- 비행기 모드에서 메모를 만들고, 고치고, 지운다. 앱을 완전히 종료했다가 켜도 그대로 있다.
- 연결을 켜면 자동으로 동기화되고 "대기 중"이 사라진다. (앱을 열지 않은 상태에서도)
- 두 기기에서 같은 메모의 **다른 필드**를 오프라인으로 고친 뒤 둘 다 연결한다. 두 변경이 모두 남는다.
- 두 기기에서 **같은 필드**를 고친다. 정책대로 한쪽 값이 남고, 사용자에게 어색하지 않은지 확인한다.
- 한 기기에서 삭제하고 다른 기기에서 수정한다. 정책(수정 우선)대로 동작한다.
- 동기화 중에 앱을 강제 종료한다. 다시 켜면 변경이 유실되지 않고 이어서 동기화된다.
- 서버가 5xx를 돌려줄 때 데이터가 유지되고 백오프로 재시도된다.
- 서버가 422를 돌려주는 항목은 `Failed`로 표시되고 다른 항목의 동기화를 막지 않는다.
- 오래 오프라인이었다가 연결한다. (커서 만료 시나리오) 서버에서 지워진 항목이 정리된다.
- 대용량(수천 건)의 첫 동기화가 UI를 막지 않고 진행 상태를 보여준다.
- 로그아웃 시 동기화되지 않은 변경이 있으면 경고가 뜬다. 다른 계정으로 로그인하면 이전 데이터가 보이지 않는다.
- 새 버전으로 업데이트(DB 마이그레이션)한 뒤에도 기존 데이터와 동기화 상태가 유지된다.

<br>

# 15. 흔한 실수

## 15-1. UI가 네트워크 응답을 직접 표시

캐시와 서버가 모두 진실이 되어 어긋난다. UI는 Room `Flow`만 관찰하고, 서버 응답은 Room에 반영해서 화면이 따라오게 한다.

## 15-2. 서버 성공 후에만 로컬에 저장

오프라인에서 쓸 수 없고 실패하면 입력이 사라진다. 로컬에 먼저 쓰고 서버에는 나중에 맞춘다.

## 15-3. 삭제를 즉시 `DELETE`

서버에 삭제를 알릴 방법이 사라지고, 다음 pull에서 삭제한 항목이 되살아난다. `PendingDelete`(tombstone)로 표시하고 서버 확인 후 지운다.

## 15-4. 서버가 ID를 주기를 기다림

오프라인에서 새 항목을 만들 수 없고, 재시도 시 중복 생성된다. 클라이언트에서 UUID를 만들어 쓴다.

## 15-5. pull이 dirty 행을 덮어씀

미전송 변경이 서버 값으로 사라진다. `syncState != Synced`인 행은 pull에서 건드리지 않고 push의 충돌 해결에 맡긴다.

## 15-6. push 응답이 오면 무조건 `Synced`

올리는 사이에 또 고친 변경이 영원히 올라가지 않는다. `localRevision`이 같을 때만 `Synced`로 바꾼다.

## 15-7. 커서를 DataStore에 따로 저장

데이터는 반영됐는데 커서는 저장되지 않거나 반대가 된다. 커서는 데이터와 **같은 Room 트랜잭션**에 저장한다.

## 15-8. 기기 시각으로 충돌 판정

기기 시계가 틀리면 최신 변경이 오래된 변경에 지는 일이 생긴다. 서버가 부여한 버전으로 충돌을 감지하고 규칙으로 병합한다.

## 15-9. 일시 오류와 영구 실패를 구분하지 않음

네트워크 오류를 `Failed`로 처리하면 데이터를 포기하게 되고, 422를 계속 재시도하면 같은 요청이 무한 반복된다. 오류를 `Transient`와 `Rejected`로 분류한다.

## 15-10. 영구 실패를 조용히 방치

`Failed` 항목이 있는데 UI에 아무 표시가 없으면 사용자는 데이터가 저장된 줄 안다. 목록에 실패 요약과 항목별 재시도를 표시한다.

## 15-11. `KEEP` 정책으로 동기화 요청을 버림

실행 중에 들어온 변경 요청이 무시되어 마지막 변경이 올라가지 않는다. `APPEND_OR_REPLACE`로 이어서 실행하거나, 엔진이 끝날 때 다시 확인한다.

## 15-12. 타이핑마다 저장과 동기화 요청

DB 쓰기와 WorkManager 요청이 폭증한다. ViewModel에서 입력을 debounce하고, Repository는 바뀐 게 없으면 아무것도 하지 않는다.

## 15-13. 화면을 닫을 때 debounce 중인 입력이 유실

`onCleared()`에서는 코루틴이 이미 취소되어 저장할 수 없다. `ON_STOP`에서 `Flush`를 보낸다.

## 15-14. 서버 변경이 입력 중인 텍스트를 덮어씀

커서가 튀고 입력이 사라진다. 사용자가 입력을 시작한 뒤에는 입력창을 건드리지 않는다.

## 15-15. 로그아웃에서 동기화되지 않은 변경을 지워버림

사용자의 변경을 영원히 잃는다. 변경이 남아 있으면 경고하고, 세션 만료로 인한 로그아웃에서는 로컬 데이터를 유지한다.

## 15-16. 로그인한 사용자가 바뀌어도 DB를 그대로 사용

이전 사용자의 데이터가 새 사용자에게 보이거나 서버로 올라간다. 소유자를 기록해서 다르면 비우거나, 사용자별 DB를 쓴다.

## 15-17. "연결됨"을 "서버에 닿음"으로 착각

공용 와이파이의 로그인 페이지나 서버 장애에서는 연결되어 있어도 요청이 실패한다. 연결 상태는 안내용이고 실제 상태는 동기화 결과(대기/실패)로 판단한다.

## 15-18. 첫 동기화 중에 "메모가 없어요"

처음 설치한 사용자에게 데이터가 없다고 잘못 안내한다. 로컬이 비어 있고 커서가 없으면 "불러오는 중"을 보여준다.

## 15-19. 커서 만료(410)와 tombstone 보관 기간을 무시

오래 오프라인이었던 기기에 서버에서 삭제된 항목이 영원히 남는다. 410을 받으면 전체 재동기화를 하고 서버에 없는 `Synced` 행을 정리한다.

## 15-20. 동기화 컬럼을 추가하면서 기존 행의 상태를 정하지 않음

마이그레이션으로 컬럼만 추가하면 기존 데이터의 `syncState`가 기본값이 되어, 이미 서버에 있는 데이터를 새 항목으로 다시 올리거나(`PendingUpsert` 기본값) 변경이 있는 데이터를 건너뛴다. 마이그레이션에서 기존 행의 상태를 명시적으로 정한다.

## 15-21. 취소 예외를 삼킴

`catch (e: Exception)`이 `CancellationException`까지 잡으면 WorkManager가 작업을 중단하지 못한다. 네트워크 계층에서는 `IOException`처럼 구체적인 예외만 잡는다.

## 15-22. 큰 첨부 파일을 같은 동기화 경로로 처리

이미지나 파일을 본문과 같은 요청에 실으면 push가 느려지고 실패율이 올라간다. 메타데이터 동기화와 파일 업로드(별도 큐, 이미지 업로드 문서 참고)를 분리한다.

<br>

# 16. 전체 예제 (복붙용)

## 16-1. 모델 / 계약

```kotlin
// SyncState, NoteField, NoteEntity, SyncMetadataEntity, SyncConverters  -> 5-1
// NoteDao                                                               -> 5-2
// Note, NoteSyncStatus, toDomain()                                      -> 5-3
// NoteDto, UpsertNoteRequest, ChangesResponse, ConflictBody, toEntity() -> 7-3
// RemoteResult, NoteRemoteDataSource, NoteApi                           -> 7-4

@Database(
    entities = [NoteEntity::class, SyncMetadataEntity::class],
    version = 1,
    exportSchema = true,
)
@TypeConverters(SyncConverters::class)
abstract class AppDatabase : RoomDatabase() {
    abstract fun noteDao(): NoteDao
}
```

## 16-2. 코드 위치

| 코드 | 위치 |
| --- | --- |
| `NoteRepository`, `OfflineFirstNoteRepository` | 6-1 |
| `SyncEngine` 골격, `push()`, `pushUpsert()`, `pushDelete()` | 8장 |
| `pull()`, `applyRemote()`, `finishFullResync()` | 9장 |
| `mergeNote()`, `resolveUpsertConflict()` | 10장 |
| `SyncWorker`, `SyncScheduler`, 로그아웃/로그인 처리 | 11장 |
| `SyncStatusMonitor`, `ConnectivityObserver` | 12장 |
| `NoteListViewModel`, `NoteEditorViewModel`, 화면 | 13장 |
| `FakeNoteRemote`, 엔진 테스트 | 14장 |

위 코드를 그대로 사용한다. `SyncEngine` 클래스 하나에 8장의 `push` 계열과 9장, 10장의 `pull` 계열 함수를 `private` 멤버로 넣는다.

## 16-3. Retrofit 기반 원격 데이터 소스

```kotlin
@Singleton
class RetrofitNoteRemoteDataSource @Inject constructor(
    private val api: NoteApi,
    private val json: Json,
) : NoteRemoteDataSource {

    override suspend fun upsert(note: NoteEntity): RemoteResult<NoteDto> = execute {
        api.upsert(note.id, UpsertNoteRequest(note.title, note.content, note.serverVersion))
    }

    override suspend fun delete(id: String, baseVersion: Long): RemoteResult<Unit> =
        execute(notFoundIsSuccess = true) { api.delete(id, baseVersion) }

    override suspend fun changes(cursor: String?, limit: Int): RemoteResult<ChangesResponse> =
        execute { api.changes(cursor, limit) }

    private suspend fun <T> execute(
        notFoundIsSuccess: Boolean = false,
        block: suspend () -> Response<T>,
    ): RemoteResult<T> {
        val response = try {
            block()
        } catch (e: IOException) {
            return RemoteResult.Transient(e)                 // 네트워크 오류. CancellationException은 잡지 않는다
        } catch (e: SerializationException) {
            return RemoteResult.Rejected(0, "응답을 해석할 수 없어요")
        }

        val code = response.code()
        @Suppress("UNCHECKED_CAST")
        return when {
            response.isSuccessful ->
                response.body()?.let { RemoteResult.Success(it) } ?: RemoteResult.Rejected(code, "빈 응답")

            notFoundIsSuccess && code == 404 -> RemoteResult.Success(Unit as T)

            code == 401 -> RemoteResult.Unauthorized

            code == 409 -> {
                val conflict = response.errorBody()?.string()
                    ?.let { runCatching { json.decodeFromString<ConflictBody>(it) }.getOrNull() }
                if (conflict != null) RemoteResult.Conflict(conflict.current)
                else RemoteResult.Rejected(code, "충돌 응답에 현재 값이 없어요")
            }

            code == 408 || code == 429 || code in 500..599 ->
                RemoteResult.Transient(HttpException(response))

            else -> RemoteResult.Rejected(code, response.message())
        }
    }
}
```

## 16-4. Hilt 모듈

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class SyncBindsModule {

    @Binds abstract fun bindNoteRepository(impl: OfflineFirstNoteRepository): NoteRepository
    @Binds abstract fun bindSyncScheduler(impl: WorkManagerSyncScheduler): SyncScheduler
    @Binds abstract fun bindRemoteDataSource(impl: RetrofitNoteRemoteDataSource): NoteRemoteDataSource
}

@Module
@InstallIn(SingletonComponent::class)
object SyncProvidesModule {

    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase =
        Room.databaseBuilder(context, AppDatabase::class.java, "app.db").build()

    @Provides
    fun provideNoteDao(db: AppDatabase): NoteDao = db.noteDao()

    @Provides
    @Singleton
    fun provideClock(): Clock = Clock.systemDefaultZone()

    @Provides
    @Singleton
    fun provideJson(): Json = Json { ignoreUnknownKeys = true }

    @Provides
    @Singleton
    fun provideNoteApi(@Named("auth") client: OkHttpClient, json: Json): NoteApi =
        Retrofit.Builder()
            .baseUrl("https://api.example.com/")
            .client(client)                                  // 인증 문서의 Authenticator가 붙은 클라이언트
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()
            .create(NoteApi::class.java)
}
```

## 16-5. 문자열 리소스

```xml
<!-- res/values/strings.xml -->
<string name="sync_syncing">동기화 중…</string>
<string name="sync_pending">%1$d개의 변경사항이 동기화를 기다리고 있어요</string>
<string name="sync_pending_offline">오프라인이에요. %1$d개의 변경사항은 안전하게 저장되었고 연결되면 동기화돼요</string>
<string name="sync_failed">동기화하지 못한 메모 %1$d개</string>
<string name="sync_initial">메모를 불러오는 중이에요</string>
<string name="notes_empty">아직 메모가 없어요</string>
<string name="action_retry">다시 시도</string>
```

## 16-6. 매니페스트

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

WorkManager 기본 초기화를 끄는 `provider` 설정은 11-6에 있다.

## 16-7. 의존성

```kotlin
// build.gradle.kts (app)
implementation("androidx.room:room-runtime:<최신 버전>")
implementation("androidx.room:room-ktx:<최신 버전>")                 // withTransaction
ksp("androidx.room:room-compiler:<최신 버전>")

implementation("androidx.work:work-runtime-ktx:<2.8 이상>")           // getWorkInfosForUniqueWorkFlow
implementation("androidx.hilt:hilt-work:<최신 버전>")
ksp("androidx.hilt:hilt-compiler:<최신 버전>")

implementation("com.squareup.retrofit2:retrofit:<최신 버전>")
implementation("com.jakewharton.retrofit:retrofit2-kotlinx-serialization-converter:<최신 버전>")
implementation("androidx.lifecycle:lifecycle-runtime-compose:<최신 버전>")
implementation("androidx.lifecycle:lifecycle-process:<최신 버전>")      // ProcessLifecycleOwner
implementation("androidx.compose.material3:material3:<1.3 이상>")      // PullToRefreshBox
implementation("androidx.hilt:hilt-navigation-compose:<최신 버전>")

testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:<최신 버전>")
testImplementation("androidx.room:room-testing:<최신 버전>")
testImplementation("org.robolectric:robolectric:<최신 버전>")
androidTestImplementation("androidx.work:work-testing:<최신 버전>")
```

`NoteField.entries`와 `SyncMode.entries`는 Kotlin 1.9 이상에서 사용할 수 있다. 낮은 버전이라면 `values()`로 바꾼다.

<br>

# 정리

1. 오프라인 우선의 핵심은 **읽기는 항상 Room, 쓰기는 로컬 먼저, 서버와 맞추는 일은 별도의 동기화 프로세스**라는 세 가지 규칙이다. UI는 네트워크를 기다리지 않고, 로딩과 에러 화면은 첫 동기화 같은 예외 상황에만 필요하다. 서버는 버전을 부여하는 최종 권한자이고, 충돌을 기기 시계로 판정하지 않는다.
2. 모든 행은 `syncState`(`Synced` / `PendingUpsert` / `PendingDelete` / `Failed`)로 서버와의 관계를 표현하고, `serverVersion`(내가 본 서버 버전), `localRevision`(로컬 편집 횟수), `dirtyFields`(내가 바꾼 필드)를 함께 가진다. ID는 **클라이언트 UUID**라서 오프라인에서도 항목을 만들 수 있고 재시도해도 중복되지 않는다.
3. **삭제는 tombstone**(`PendingDelete`)으로 시작해 서버 삭제가 확인된 뒤 행을 지운다. 바로 지우면 서버에 삭제 의도를 전달할 수 없고, 다음 pull에서 삭제한 항목이 되살아난다.
4. **Push는 `localRevision` 비교**로 안전하게 한다. 올리는 사이에 또 고쳤다면 `Synced`로 표시하지 않고 서버 버전만 갱신해서 다음 라운드에서 새 내용을 올린다. 서버 응답은 `Success / Conflict / Rejected / Transient / Unauthorized`로 분류해서, 일시 오류는 백오프로 재시도하고 영구 거부는 그 항목만 `Failed`로 두며 나머지는 계속한다.
5. **Pull은 커서로 증분**만 받고, 데이터 반영과 커서 저장을 **같은 Room 트랜잭션**에 넣는다. dirty 행은 덮어쓰지 않고, 이미 아는 버전이거나 더 오래된 변경은 무시해서 멱등하게 만든다. 커서가 만료(410)되면 전체 재동기화를 하고 서버에 없는 `Synced` 행을 정리한다.
6. **충돌은 버전(`baseVersion`)으로 감지하고 필드 단위로 병합**한다. 내가 바꾼 필드는 내 값을, 바꾸지 않은 필드는 서버 값을 쓰는 순수 함수(`mergeNote`)로 처리하고, 병합 결과가 서버와 같으면 다시 보내지 않고 `Synced`로 표시한다. 이 규칙이 응답을 잃어버린 재시도도 중복 없이 처리한다. 삭제와 수정이 충돌하면 데이터를 보존하는 쪽(수정 우선)으로 정한다.
7. 동기화는 WorkManager가 맡는다. `CONNECTED` 제약 덕분에 오프라인에서 요청한 작업이 연결되면 자동 실행되고, `APPEND_OR_REPLACE`로 실행 중에 들어온 요청이 버려지지 않게 한다. 로컬 변경 직후는 `PushOnly`, 앱 진입·주기·서버 푸시 신호는 `Full`로 구분하고, 입력은 ViewModel에서 debounce한다.
8. 계정 처리를 빼먹지 않는다. 사용자가 로그아웃할 때 미동기화 변경이 있으면 경고하고, 세션 만료는 로컬 데이터를 유지하며, 다른 계정으로 로그인하면 소유자 확인 후 DB를 비우거나 사용자별 DB를 쓴다.
9. UI는 "대기 중 N개 / 동기화 중 / 실패 N개 / 처음 동기화 중"을 구분해서 보여준다. 오프라인은 경고가 아니라 "안전하게 저장됨" 안내로 표현하고, 연결 상태는 힌트일 뿐 실제 상태는 동기화 결과로 판단한다. 첫 동기화 중에는 "메모가 없어요" 대신 "불러오는 중"을 보여준다.
10. 흔한 실수는 UI가 네트워크 응답을 직접 표시, 서버 성공 후에만 저장, 삭제를 즉시 `DELETE`, 서버 ID 대기, pull이 dirty 행 덮어쓰기, push 후 무조건 `Synced`, 커서를 DataStore에 분리 저장, 기기 시각 기반 충돌 판정, 일시/영구 오류 미구분, `KEEP`으로 요청 버림, 화면 종료 시 debounce 입력 유실, 로그아웃 시 미동기화 변경 삭제, 마이그레이션에서 기존 행 상태 미지정이다.
