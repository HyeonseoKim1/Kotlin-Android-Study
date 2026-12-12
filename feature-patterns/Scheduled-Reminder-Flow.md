# 예약 알림: Cloud Scheduler → 스케줄 함수 → FCM → Android

## 목차

1. 개요: 왜 "예약 알림"이 복잡한가
2. 전체 구조와 구성 요소
3. 가장 기본적인 구현: 로컬 예약
4. 상태 설계: 진실의 원천은 서버의 스케줄
5. Cloud Scheduler와 스케줄 함수의 동작
6. 스케줄 함수 구현 (서버 참고 코드)
7. 푸시 페이로드 계약
8. Android: 토큰 등록과 갱신
9. Android: 수신과 알림 표시
10. 알림 권한과 채널
11. 사용자 설정 동기화와 시간대
12. 신뢰성: Doze, 중복, 누락
13. MVI에서의 상태 관리
14. 테스트
15. 흔한 실수
16. 전체 예제 (복붙용)

<br>

# 1. 개요: 왜 "예약 알림"이 복잡한가

"매일 오전 9시에 알림을 보낸다"는 요구는 한 줄이지만, 실제로는 여러 시스템이 이어져 동작한다.

1. **시각을 누가 재는가**: 앱이 꺼져 있어도, 기기를 바꿔도, 앱을 지웠다 깔아도 알림이 와야 한다면 시계는 앱이 아니라 서버에 있어야 한다.
2. **서버는 무엇이 주기적으로 깨우는가**: Cloud Functions는 스스로 깨어나지 못한다. Google Cloud Scheduler가 정해진 주기마다 함수를 호출해 주어야 한다.
3. **누구에게 보낼 것인가**: 사용자와 기기(FCM 토큰)의 연결을 서버가 알아야 하고, 토큰은 수시로 바뀌고 죽는다.
4. **기기가 실제로 보여줄 수 있는가**: 알림 권한(Android 13+), 채널, 절전 모드(Doze), 제조사의 백그라운드 제한이 모두 관여한다.
5. **사용자의 시간대**: "오전 9시"는 사용자의 현지 시각이다. 서머타임과 여행으로 시간대가 바뀌는 경우도 있다.

해결 원칙은 세 가지다.

- **스케줄의 진실의 원천은 서버**다. 앱은 "언제 받고 싶은지"(설정)를 서버에 맡기고, 알림의 표시만 책임진다.
- 스케줄 함수는 **at-least-once 호출**을 전제로 **멱등하게** 만든다. 같은 알림이 두 번 발송되어도 사고가 되지 않도록 서버(리스)와 클라이언트(`deliveryId` 중복 제거)가 함께 막는다.
- 설정, 권한, 채널, 토큰 같은 **"받을 수 있는 상태"를 앱이 서버에 알려주고**, 서버는 받을 수 없는 기기에는 보내지 않는다.

데이터 흐름은 다음과 같다.

```text
[설정]  앱 -> Firestore(settings) -> 트리거 함수 -> nextFireAt 계산
[발송]  Cloud Scheduler(매 분) -> 스케줄 함수 -> nextFireAt이 지난 건 조회 -> 리스 획득 -> FCM 전송
[수신]  FCM -> FirebaseMessagingService.onMessageReceived -> 중복 제거 -> 알림 표시 -> 탭 -> 딥링크
```

이 문서는 서버 구조(5~7장)를 Android 개발자가 이해하는 데 필요한 만큼 정리하고, 나머지는 **Android(Kotlin) 쪽 구현**에 집중한다. 서버 코드는 Node.js(TypeScript)의 Firebase Functions 기준이다.

<br>

# 2. 전체 구조와 구성 요소

## 2-1. 구성도

```text
                         +----------------------+
                         |  Cloud Scheduler     |   cron: 매 분
                         +----------+-----------+
                                    | HTTP (서비스 계정 OIDC 인증)
                                    v
+---------------+   write   +----------------------+   read/write   +-----------------+
| Android 앱    | --------> | Firestore            | <------------- | Cloud Functions |
| - 설정        |           | - users/{uid}/settings|               | - onSchedule     |
| - 기기 등록   |           | - users/{uid}/devices |               | - onDocumentWritten|
+-------+-------+           | - reminders/{uid}    |                +--------+--------+
        ^                   +----------------------+                         |
        |  push                                                               | send
        |                                                                     v
        +------------------------------ FCM (Google Play services) <----------+
```

## 2-2. 구성 요소

| 구성 요소 | 역할 |
| --- | --- |
| Cloud Scheduler | 관리형 cron. 정해진 주기에 HTTP(2세대) 또는 Pub/Sub(1세대)로 함수를 호출 |
| 스케줄 함수 (`onSchedule`) | 호출될 때마다 발송 시각이 지난 알림을 찾아 FCM으로 전송 |
| 트리거 함수 (`onDocumentWritten`) | 사용자 설정이 바뀌면 다음 발송 시각(`nextFireAt`)을 계산해서 저장 |
| Firestore | 설정(`settings`), 스케줄(`reminders`), 기기(`devices`) 저장 |
| FCM | 기기로 푸시 전달 |
| `FirebaseMessagingService` | 푸시 수신, 토큰 갱신 감지 |
| `ReminderNotifier` | 채널 생성, 알림 구성, 딥링크 연결 |
| `PushTokenRepository` + `PushTokenSyncWorker` | 토큰과 "알림 수신 가능 상태"를 서버에 동기화 |
| `ReminderSettingsRepository` | 사용자 설정 저장/관찰 (Firestore) |
| `ReminderSettingsViewModel` | 설정 화면 상태와 권한 안내 |

## 2-3. 데이터 모델 (Firestore)

| 경로 | 쓰는 쪽 | 필드 |
| --- | --- | --- |
| `users/{uid}/settings/reminder` | **앱** | `enabled`, `timeOfDay`("09:00"), `timeZone`("Asia/Seoul"), `title`, `body` |
| `users/{uid}/devices/{deviceId}` | **앱** | `fcmToken`, `platform`, `appVersion`, `locale`, `timeZone`, `notificationsEnabled`, `updatedAt` |
| `reminders/{uid}` | **서버만** | `nextFireAt`, `title`, `body`, `timeZone`, `sendingUntil`(리스), `lastDeliveryId` |

앱이 쓰는 값(설정)과 서버가 계산하는 값(스케줄)을 **문서 자체를 나눠서** 앱이 `nextFireAt`이나 리스를 건드리지 못하게 한다. 보안 규칙도 이 구분을 그대로 따른다. (11-4)

<br>

# 3. 가장 기본적인 구현: 로컬 예약

서버 없이 앱이 직접 알람을 예약하는 가장 단순한 형태다.

```kotlin
fun scheduleLocalReminder(context: Context, triggerAtMillis: Long) {
    val alarmManager = context.getSystemService(AlarmManager::class.java)
    val pendingIntent = PendingIntent.getBroadcast(
        context,
        0,
        Intent(context, ReminderReceiver::class.java),
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
    )
    alarmManager.setExactAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, triggerAtMillis, pendingIntent)
}
```

동작은 하지만 곧 문제가 보인다.

- 기기를 **재부팅하면 알람이 사라진다.** `BOOT_COMPLETED`를 받아서 다시 예약해야 한다.
- 앱 데이터를 지우거나 **강제 종료(Force stop)** 하면 예약이 사라진다.
- **기기를 바꾸면** 알림이 따라오지 않는다. 같은 계정의 다른 기기와 동기화할 수 없다.
- 서버에서 내용을 바꾸거나 취소할 수 없다. (프로모션, 서버 데이터에 따른 동적 문구)
- 정확한 알람(`SCHEDULE_EXACT_ALARM`)은 Android 12 이상에서 권한과 정책 제약이 있다. 일반 앱에 기본으로 허용되지 않을 수 있다.

## 3-1. 로컬 예약 vs 서버 예약

| 요구 | 적합한 방식 |
| --- | --- |
| 정확한 시각이 핵심 (알람, 타이머, 캘린더) | **로컬 예약** (`AlarmManager`) |
| 서버 데이터에 따라 내용이 달라지는 알림 | **서버 예약** (이 문서) |
| 기기 간 동기화, 재설치 후에도 유지, 원격으로 취소/변경 | **서버 예약** |
| 오프라인에서도 동작해야 함 | **로컬 예약** |
| 수 분 정도의 오차는 괜찮음 | 서버 예약 가능 |

서버 예약은 **분 단위 정밀도**이고 네트워크와 FCM 경로에 의존한다. 초 단위 정시 보장이 필요하다면 로컬 알람을 쓰거나 둘을 함께 쓴다. (12-5)

<br>

# 4. 상태 설계: 진실의 원천은 서버의 스케줄

## 4-1. 같은 정보를 두 곳에 두면 안 되는 이유

```kotlin
// 안티패턴
// 로컬 SharedPreferences: isReminderOn = true, time = 09:00
// 서버 Firestore:         enabled = false, timeOfDay = 21:00
```

- 기기마다, 서버와 로컬이 서로 다른 값을 가진다.
- 설정을 바꾼 기기와 알림을 받는 기기가 다르면 어느 쪽이 맞는지 알 수 없다.

## 4-2. 값마다 원천을 하나로 정한다

| 값 | 진실의 원천 | 앱의 역할 |
| --- | --- | --- |
| 알림 켜기/끄기, 시각, 시간대 | Firestore `settings/reminder` | 쓰기, 관찰 (Firestore의 로컬 캐시가 곧 앱의 사본) |
| 다음 발송 시각, 리스 | Firestore `reminders/{uid}` (서버만) | 읽기 전용 (필요하면) |
| 기기 토큰과 수신 가능 여부 | Firestore `devices/{deviceId}` | 변화가 있을 때 갱신 |
| 알림을 보여줄 수 있는가 | **OS** (권한, 앱 알림 설정, 채널 설정) | 읽는다. 복사해서 저장하지 않는다 |

## 4-3. "실제로 받는다"는 두 조건의 AND

```text
실제로 받음 = 서버의 enabled == true  AND  OS에서 알림 표시 가능(Ready)
```

사용자가 설정에서 알림을 켜 두었는데 OS 권한이나 채널이 꺼져 있다면 알림은 오지 않는다. UI는 이 상태를 **경고 배너**로 보여주고 "설정에서 켜기"로 안내한다. (10장, 13장)

## 4-4. 모델

```kotlin
data class ReminderSettings(
    val enabled: Boolean,
    val timeOfDay: LocalTime,   // 사용자의 현지 시각 (예: 09:00)
    val zoneId: String,         // 예: "Asia/Seoul"
)

enum class NotificationReadiness {
    Ready,
    PermissionNeeded,       // Android 13+에서 POST_NOTIFICATIONS 미허용
    DisabledInSettings,     // 시스템 설정에서 앱 알림이 꺼져 있음
    ChannelBlocked,         // 이 알림 채널만 꺼져 있음
}
```

`java.time`은 minSdk 26 미만이면 코어 라이브러리 디서가링(`coreLibraryDesugaring`)이 필요하다.

<br>

# 5. Cloud Scheduler와 스케줄 함수의 동작

## 5-1. Cloud Scheduler가 하는 일

Cloud Scheduler는 **정해진 시각마다 대상(target)을 호출하는 관리형 cron**이다. Firebase 스케줄 함수를 배포하면 Firebase CLI가 Cloud Scheduler 작업(job)을 자동으로 만들어 준다.

```text
firebase deploy --only functions
   -> 스케줄 함수 배포
   -> Cloud Scheduler job 자동 생성/갱신 (이름은 보통 firebase-schedule-<함수명>-<리전>)
   -> 매 주기마다 함수 호출
```

| 항목 | 내용 |
| --- | --- |
| 주기 표현 | unix-cron (`* * * * *`, `0 9 * * *`) 또는 `every 5 minutes` 같은 표현 |
| 최소 주기 | 1분 |
| `timeZone` | **cron 식을 해석하는 시간대**다. 사용자의 시간대와 무관하다 |
| 필요한 것 | Blaze(종량제) 요금제, Cloud Scheduler API 등 필요한 API 활성화 |
| 전달 보장 | **at-least-once**. 드물게 지연되거나 중복 호출될 수 있다 |

자동 생성된 job을 콘솔에서 직접 수정하지 않는다. 다음 배포에서 덮어써진다.

## 5-2. 1세대와 2세대

| 구분 | 1세대 `functions.pubsub.schedule()` | 2세대 `onSchedule()` |
| --- | --- | --- |
| 호출 경로 | Scheduler → Pub/Sub 토픽 → 함수 | Scheduler → HTTP(서비스 계정 OIDC 인증) → 함수 |
| 가져오는 모듈 | `firebase-functions` | `firebase-functions/v2/scheduler` |
| 옵션 | 제한적 | `retryCount`, `timeoutSeconds`, `memory`, `region` 등 |
| 이벤트 객체 | `context` | `event.scheduleTime`, `event.jobName` |

새로 만든다면 2세대를 쓴다. 사용 중인 SDK 버전의 옵션은 공식 문서에서 확인한다.

## 5-3. 한 번의 실행(tick)

```text
00:00:00  Scheduler가 함수 호출 (이 시각이 event.scheduleTime)
00:00:01  콜드 스타트 포함 함수 시작
00:00:02  Firestore 조회: nextFireAt <= 지금
00:00:03  각 문서: 리스 획득 -> FCM 전송 -> 다음 발송 시각 계산 -> 리스 해제
00:00:10  함수 종료
00:00:12  FCM -> 기기 도착, 알림 표시
```

알림은 **설정한 시각보다 최대 한 주기(1분) + 실행/전송 지연만큼 늦을 수 있다.** 서버 예약 알림은 "9시 정각"이 아니라 "9시 직후"로 설계한다.

## 5-4. 폴링 방식을 쓰는 이유

| 방식 | 설명 | 평가 |
| --- | --- | --- |
| **Scheduler 하나 + 폴링** (이 문서) | 매 분 "발송할 때가 된 알림"을 조회 | 구현이 단순하고 사용자 수가 늘어도 Scheduler job은 1개 |
| 사용자마다 Scheduler job | 사용자별로 job 생성 | **쓰지 않는다.** job 수 한도와 관리 부담이 크다 |
| Cloud Tasks (알림마다 예약 작업) | 알림 하나당 `scheduleTime`을 가진 작업을 큐에 넣음 | 시각 정밀도와 확장성이 좋지만 큐/작업 관리가 필요하고 예약 가능 기간에 제한이 있다 |

사용자가 수만 명을 넘거나 분 단위 정밀도가 중요해지면 Cloud Tasks 방식을 검토한다. 그 전까지는 폴링이 가장 단순하다.

## 5-5. 비용과 한도

- 폴링은 **매 분 함수가 한 번 실행**되므로 한 달에 약 4만 3천 번 호출된다. 대부분의 무료 한도 안에 들어가지만 Firestore는 결과가 없는 쿼리도 최소 한 번의 읽기로 과금된다.
- Cloud Scheduler는 job 수에 따라 과금되며 일정 개수까지 무료 한도가 있다. 한도와 요금은 바뀔 수 있으니 공식 요금표를 확인한다.

<br>

# 6. 스케줄 함수 구현 (서버 참고 코드)

> Android 개발자가 서버와 맞출 계약을 이해하기 위한 참고 코드다. 프로젝트의 Node 런타임과 `firebase-functions`, `firebase-admin` 버전에 맞게 조정한다.

## 6-1. 설정 변경 시 다음 발송 시각 계산 (트리거 함수)

```ts
import { onDocumentWritten } from "firebase-functions/v2/firestore";
import { logger } from "firebase-functions/v2";
import { initializeApp } from "firebase-admin/app";
import { getFirestore, Timestamp } from "firebase-admin/firestore";
import { DateTime } from "luxon";

initializeApp();
const db = getFirestore();

export const syncReminderSchedule = onDocumentWritten(
  { document: "users/{uid}/settings/reminder", region: "asia-northeast3" },
  async (event) => {
    const uid = event.params.uid;
    const after = event.data?.after.data();
    const ref = db.collection("reminders").doc(uid);

    // 꺼졌거나 삭제됨 -> 스케줄 문서 삭제 (리스도 함께 사라진다)
    if (!after || !after.enabled) {
      await ref.delete();
      return;
    }

    const [hour, minute] = String(after.timeOfDay).split(":").map(Number);
    const zone = String(after.timeZone);

    const now = DateTime.now().setZone(zone);
    if (!now.isValid) {
      logger.warn("invalid timeZone", { uid, zone });
      return;
    }

    let next = now.set({ hour, minute, second: 0, millisecond: 0 });
    if (next <= now) next = next.plus({ days: 1 });   // 로컬 시각을 유지한 채 다음 날

    await ref.set(
      {
        nextFireAt: Timestamp.fromMillis(next.toMillis()),
        title: after.title ?? "",
        body: after.body ?? "",
        timeZone: zone,
      },
      { merge: true },
    );
  },
);
```

Firestore 트리거 함수의 리전은 Firestore 데이터베이스 위치와 함께 확인한다.

## 6-2. 스케줄 함수

```ts
import { onSchedule } from "firebase-functions/v2/scheduler";
import { FieldValue, Timestamp, DocumentReference } from "firebase-admin/firestore";
import { getMessaging, Message } from "firebase-admin/messaging";

const LEASE_MS = 2 * 60 * 1000;          // 처리 중 표시(리스) 유지 시간
const STALE_MS = 60 * 60 * 1000;         // 이보다 늦은 알림은 보내지 않고 건너뛴다
const BATCH_LIMIT = 300;

export const sendDueReminders = onSchedule(
  {
    schedule: "* * * * *",               // 매 분
    timeZone: "Asia/Seoul",              // cron 해석용. 사용자의 시간대와 무관
    region: "asia-northeast3",
    timeoutSeconds: 120,
    retryCount: 0,                       // 실패는 다음 분 실행이 이어받는다 (리스로 보호)
  },
  async (event) => {
    const now = Timestamp.now();
    logger.info("tick", { scheduleTime: event.scheduleTime });

    const due = await db
      .collection("reminders")
      .where("nextFireAt", "<=", now)    // 꺼진 사용자는 문서가 없으므로 조회되지 않는다
      .orderBy("nextFireAt")
      .limit(BATCH_LIMIT)
      .get();

    for (const doc of due.docs) {
      try {
        await processReminder(doc.ref, now);
      } catch (e) {
        logger.error("reminder failed", { id: doc.id, error: String(e) });   // 다음 분에 다시 시도된다
      }
    }
  },
);
```

## 6-3. 한 건 처리: 리스 → 전송 → 다음 시각

```ts
async function processReminder(ref: DocumentReference, now: Timestamp) {
  // 1) 리스(처리 중 표시) 획득. 동시에 실행되는 다른 tick이 같은 건을 처리하지 못하게 한다
  const claimed = await db.runTransaction(async (tx) => {
    const snap = await tx.get(ref);
    const d = snap.data();
    if (!d || !d.nextFireAt || d.nextFireAt.toMillis() > now.toMillis()) return null;
    if (d.sendingUntil && d.sendingUntil.toMillis() > now.toMillis()) return null;   // 다른 실행이 처리 중

    tx.update(ref, { sendingUntil: Timestamp.fromMillis(now.toMillis() + LEASE_MS) });
    return d;
  });
  if (!claimed) return;

  const userId = ref.id;
  const fireAtMillis: number = claimed.nextFireAt.toMillis();
  const deliveryId = `${userId}_${fireAtMillis}`;      // 같은 발송 건은 재시도해도 항상 같은 ID

  // 2) 너무 늦었다면 보내지 않는다 (서버 장애 후 오래된 알림이 몰려가는 것을 방지)
  if (now.toMillis() - fireAtMillis <= STALE_MS) {
    await sendToDevices(userId, deliveryId, fireAtMillis, claimed.title, claimed.body);
  } else {
    logger.warn("skip stale reminder", { userId, fireAtMillis });
  }

  // 3) 다음 발송 시각: 현재 이후의 첫 번째 같은 로컬 시각 (DST 안전)
  let next = DateTime.fromMillis(fireAtMillis, { zone: claimed.timeZone });
  while (next.toMillis() <= now.toMillis()) next = next.plus({ days: 1 });

  await ref.update({
    nextFireAt: Timestamp.fromMillis(next.toMillis()),
    lastDeliveryId: deliveryId,
    sendingUntil: FieldValue.delete(),
  });
}
```

전송에 실패해서 예외가 나면 3)까지 가지 못하므로 `nextFireAt`은 그대로이고 리스가 2분 뒤 만료된다. 다음 분의 tick은 리스가 살아 있는 동안 건너뛰고, 만료되면 다시 시도한다. 이때 일부 기기에 이미 보냈다면 중복이 생길 수 있지만 `deliveryId`가 같으므로 클라이언트가 걸러낸다. (9-4)

## 6-4. 기기로 전송

```ts
async function sendToDevices(
  userId: string,
  deliveryId: string,
  fireAtMillis: number,
  title: string,
  body: string,
) {
  const devices = await db
    .collection("users").doc(userId).collection("devices")
    .where("notificationsEnabled", "==", true)        // 알림을 보여줄 수 없는 기기는 제외
    .get();
  if (devices.empty) return;

  const messages: Message[] = devices.docs.map((d) => ({
    token: d.get("fcmToken") as string,
    data: {                                           // data 값은 모두 문자열이어야 한다
      type: "reminder",
      userId,
      deliveryId,
      title,
      body,
      deepLink: `myapp://reminder/${userId}`,
      fireAt: String(fireAtMillis),
      schemaVersion: "1",
    },
    android: {
      priority: "high",
      ttl: 60 * 60 * 1000,                            // 1시간 안에 전달되지 않으면 폐기 (ms)
    },
  }));

  const res = await getMessaging().sendEach(messages);   // 한 번에 최대 500건

  // 죽은 토큰 정리
  const removals: Promise<unknown>[] = [];
  res.responses.forEach((r, i) => {
    const code = r.error?.code;
    if (
      code === "messaging/registration-token-not-registered" ||
      code === "messaging/invalid-registration-token"
    ) {
      removals.push(devices.docs[i].ref.delete());
    }
  });
  await Promise.all(removals);

  // 모든 전송이 일시적 오류로 실패했다면 예외를 던져서 다음 tick이 다시 시도하게 한다
  if (res.successCount === 0 && removals.length < messages.length) {
    throw new Error(`FCM send failed: ${res.failureCount}`);
  }
}
```

기기가 500대를 넘는 사용자는 드물지만, 사용자 수가 많아지면 `sendEach`를 500건 단위로 나눠서 호출한다.

## 6-5. 배포와 수동 실행

```bash
firebase deploy --only functions:sendDueReminders,functions:syncReminderSchedule
```

배포한 스케줄 함수는 Google Cloud 콘솔의 Cloud Scheduler 화면에서 해당 job의 **강제 실행(Force run)** 으로 즉시 한 번 호출해 볼 수 있다.

<br>

# 7. 푸시 페이로드 계약

서버와 앱이 주고받는 데이터의 모양이다. 이 계약을 문서로 고정해야 서버와 앱을 따로 배포해도 깨지지 않는다.

## 7-1. notification 메시지 vs data 메시지

| 구분 | notification 메시지 | data 메시지 (data-only) |
| --- | --- | --- |
| 앱이 **백그라운드**일 때 | 시스템 트레이가 자동 표시. `onMessageReceived`는 **호출되지 않는다** | 항상 `onMessageReceived` 호출 |
| 앱이 포그라운드일 때 | `onMessageReceived` 호출 | `onMessageReceived` 호출 |
| 중복 제거, 로컬 로직, 문구 가공 | 불가 | **가능** |
| 알림 구성 책임 | 시스템 | 앱 |
| 앱이 **강제 종료**된 상태 | 전달되지 않음 | 전달되지 않음 |
| 제조사 절전 정책 | 비교적 유리하다고 알려져 있음 | 일부 기기에서 백그라운드 수신이 제한될 수 있음 |

**예약 알림은 data 메시지 + 높은 우선순위**를 권장한다. 중복 제거(`deliveryId`), 계정 확인(`userId`), 딥링크 검증, 권한/채널 확인을 모두 앱이 처리해야 하기 때문이다.

## 7-2. 필드 정의

| 키 | 필수 | 예 | 의미 |
| --- | --- | --- | --- |
| `type` | O | `reminder` | 메시지 종류. 알 수 없는 값은 앱이 무시 |
| `userId` | O | `abc123` | 이 알림의 대상 사용자. 앱은 현재 로그인한 사용자와 다르면 버림 |
| `deliveryId` | O | `abc123_1731400800000` | 발송 건의 고유 ID. 중복 제거 키 |
| `title` / `body` | 둘 중 하나 이상 | `복용 시간이에요` | 표시할 문구 |
| `deepLink` | X | `myapp://reminder/abc123` | 탭하면 열 화면. 앱 스킴이 아니면 무시 |
| `fireAt` | X | `1731400800000` | 원래 발송 예정 시각(epoch ms) |
| `schemaVersion` | X | `1` | 계약 버전. 새 필드는 추가만 하고 앱은 모르는 키를 무시 |

모든 값은 **문자열**이다. FCM의 `data`는 문자열 키-값만 허용하고 전체 크기가 약 4KB로 제한된다.

## 7-3. Android 우선순위와 TTL

| 설정 | 값 | 이유 |
| --- | --- | --- |
| `priority` | `high` | Doze 상태에서도 즉시 전달. **알림이 실제로 표시되어야 한다.** 표시되지 않는 high 메시지는 우선순위가 낮아질 수 있다 |
| `ttl` | 1시간 | 늦게 도착한 예약 알림은 의미가 없으므로 폐기. 서버의 `STALE_MS`와 맞춘다 |

## 7-4. 문구를 누가 결정하는가

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| 서버가 문구를 만들어서 `title`/`body`로 전달 | 앱 배포 없이 문구 변경, 사용자 입력 문구 전달 가능 | 앱 내 언어 변경과 어긋날 수 있음 (서버는 기기의 `locale`을 참고) |
| 서버는 키만 전달(`titleKey`)하고 앱이 문자열 리소스로 표시 | 앱의 현재 언어와 항상 일치 | 새 문구는 앱 업데이트 필요 |

사용자가 직접 입력한 제목은 서버가 전달하고, 시스템 문구는 키 방식을 쓰는 혼합도 가능하다.

<br>

# 8. Android: 토큰 등록과 갱신

## 8-1. 토큰이 바뀌는 때

`onNewToken`은 다음 경우에 호출된다.

- 앱을 처음 설치하고 실행했을 때
- 앱을 삭제 후 재설치, 또는 앱 데이터를 지웠을 때
- 기기 복원, 새 기기로 이전했을 때
- FCM이 토큰을 갱신했을 때

토큰은 **로그인 전에 발급될 수도** 있다. 이때 서버에 등록할 사용자가 없으므로 로그인 후에 다시 등록해야 한다.

## 8-2. 등록 시점

| 시점 | 동작 |
| --- | --- |
| `onNewToken` | 즉시 동기화 작업 예약 |
| 로그인 직후 | 동기화 (로그인 전에 발급된 토큰 반영) |
| 앱 시작 | 변화가 있거나 오래되었으면 동기화 |
| 알림 권한/채널 상태 변화 | `notificationsEnabled` 갱신 |
| 시간대 변화 | `timeZone` 갱신 |
| 로그아웃 | 서버의 이 기기 등록 삭제 + 토큰 삭제 (8-6) |

FCM은 토큰을 **주기적으로(대략 한 달에 한 번) 갱신해서 서버의 타임스탬프를 최신으로 유지**하라고 권장하고, 오래 사용되지 않은 토큰은 만료될 수 있다. 서버에서도 `updatedAt`이 너무 오래된 기기는 정리한다.

## 8-3. 기기 식별: `deviceId`

FCM 토큰은 자주 바뀌므로 토큰 자체를 문서 ID로 쓰면 같은 기기의 문서가 계속 쌓인다. 앱이 설치될 때 한 번 만든 **UUID(`deviceId`)** 를 문서 ID로 쓰고, 토큰은 필드로 갱신(upsert)한다.

## 8-4. 동기화 판단: 순수 함수

```kotlin
data class RegistrationSnapshot(
    val token: String,
    val notificationsEnabled: Boolean,
    val timeZoneId: String,
    val atMillis: Long,
)

/** 서버에 다시 써야 하는지 판단한다. 불필요한 쓰기를 막는다 */
fun shouldSync(
    last: RegistrationSnapshot?,
    current: RegistrationSnapshot,
    maxAgeMillis: Long = 7L * 24 * 60 * 60 * 1000,
): Boolean =
    last == null ||
        last.token != current.token ||
        last.notificationsEnabled != current.notificationsEnabled ||
        last.timeZoneId != current.timeZoneId ||
        current.atMillis - last.atMillis >= maxAgeMillis
```

## 8-5. 로컬 저장소

```kotlin
interface PushRegistrationStore {
    suspend fun deviceId(): String                       // 없으면 UUID를 만들어 저장
    suspend fun lastSynced(): RegistrationSnapshot?
    suspend fun saveSynced(snapshot: RegistrationSnapshot)
    suspend fun clear()
}

private val Context.pushDataStore by preferencesDataStore(name = "push_registration")

@Singleton
class DataStorePushRegistrationStore @Inject constructor(
    @ApplicationContext context: Context,
) : PushRegistrationStore {

    private val dataStore = context.pushDataStore

    override suspend fun deviceId(): String {
        dataStore.data.first()[KEY_DEVICE_ID]?.let { return it }
        val created = UUID.randomUUID().toString()
        dataStore.edit { it[KEY_DEVICE_ID] = it[KEY_DEVICE_ID] ?: created }
        return dataStore.data.first()[KEY_DEVICE_ID] ?: created
    }

    override suspend fun lastSynced(): RegistrationSnapshot? {
        val p = dataStore.data.first()
        return RegistrationSnapshot(
            token = p[KEY_TOKEN] ?: return null,
            notificationsEnabled = p[KEY_ENABLED] ?: return null,
            timeZoneId = p[KEY_ZONE] ?: return null,
            atMillis = p[KEY_AT] ?: return null,
        )
    }

    override suspend fun saveSynced(snapshot: RegistrationSnapshot) {
        dataStore.edit {
            it[KEY_TOKEN] = snapshot.token
            it[KEY_ENABLED] = snapshot.notificationsEnabled
            it[KEY_ZONE] = snapshot.timeZoneId
            it[KEY_AT] = snapshot.atMillis
        }
    }

    override suspend fun clear() {
        // deviceId는 유지한다 (같은 설치의 식별자)
        dataStore.edit {
            it.remove(KEY_TOKEN); it.remove(KEY_ENABLED); it.remove(KEY_ZONE); it.remove(KEY_AT)
        }
    }

    private companion object {
        val KEY_DEVICE_ID = stringPreferencesKey("device_id")
        val KEY_TOKEN = stringPreferencesKey("token")
        val KEY_ENABLED = booleanPreferencesKey("notifications_enabled")
        val KEY_ZONE = stringPreferencesKey("time_zone")
        val KEY_AT = longPreferencesKey("synced_at")
    }
}
```

`deviceId`는 `ANDROID_ID` 같은 기기 식별자가 아니라 **앱이 만든 UUID**를 쓴다. 앱을 지우면 새 UUID가 만들어지고, 이전 문서는 서버가 토큰 만료로 정리한다.

## 8-6. PushTokenRepository

```kotlin
interface UserIdProvider {
    fun currentUserId(): String?     // 로그인한 사용자의 ID. 로그인 전이면 null
}

interface PushTokenRepository {
    suspend fun syncCurrentToken(force: Boolean = false)
    suspend fun unregister()
}

@Singleton
class FirestorePushTokenRepository @Inject constructor(
    @ApplicationContext private val context: Context,
    private val userIdProvider: UserIdProvider,
    private val store: PushRegistrationStore,
) : PushTokenRepository {

    private val firestore get() = FirebaseFirestore.getInstance()

    override suspend fun syncCurrentToken(force: Boolean) {
        val uid = userIdProvider.currentUserId() ?: return              // 로그인 전이면 로그인 후에 다시 호출된다
        val token = FirebaseMessaging.getInstance().token.await()       // 항상 최신 토큰을 직접 읽는다

        val current = RegistrationSnapshot(
            token = token,
            notificationsEnabled = context.notificationReadiness() == NotificationReadiness.Ready,
            timeZoneId = TimeZone.getDefault().id,
            atMillis = System.currentTimeMillis(),
        )
        if (!force && !shouldSync(store.lastSynced(), current)) return

        val deviceId = store.deviceId()
        firestore.collection("users").document(uid)
            .collection("devices").document(deviceId)
            .set(
                mapOf(
                    "fcmToken" to current.token,
                    "platform" to "android",
                    "appVersion" to context.appVersionName(),
                    "locale" to Locale.getDefault().toLanguageTag(),
                    "timeZone" to current.timeZoneId,
                    "notificationsEnabled" to current.notificationsEnabled,
                    "updatedAt" to FieldValue.serverTimestamp(),
                ),
                SetOptions.merge(),
            )
            .await()

        store.saveSynced(current)
    }

    /** 로그아웃 직전에 호출한다 (인증이 살아 있을 때) */
    override suspend fun unregister() {
        val uid = userIdProvider.currentUserId()
        if (uid != null) {
            runCatching {
                firestore.collection("users").document(uid)
                    .collection("devices").document(store.deviceId())
                    .delete()
                    .await()
            }
        }
        // 이 토큰을 폐기한다. 서버에 문서가 남아 있어도 이후 전송은 "등록되지 않은 토큰" 오류가 되어 정리된다
        runCatching { FirebaseMessaging.getInstance().deleteToken().await() }
        store.clear()
    }
}

private fun Context.appVersionName(): String =
    packageManager.getPackageInfo(packageName, 0).versionName ?: ""
```

`unregister()`는 **로그아웃으로 인증 정보를 지우기 전에** 호출해야 한다. 인증이 사라진 뒤의 삭제 요청은 보안 규칙에 막힌다. 삭제에 실패해도 `deleteToken()`이 이전 토큰을 무효화하므로, 다음 사용자가 이전 사용자의 알림을 받는 일은 막을 수 있다. 수신 측에서도 `userId`를 한 번 더 확인한다. (9-3)

## 8-7. 동기화 작업 (WorkManager)

토큰 동기화는 네트워크가 있어야 하고 실패하면 다시 시도해야 하므로 `WorkManager`로 처리한다.

```kotlin
@HiltWorker
class PushTokenSyncWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted params: WorkerParameters,
    private val repository: PushTokenRepository,
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result = try {
        repository.syncCurrentToken(force = inputData.getBoolean(KEY_FORCE, false))
        Result.success()
    } catch (e: CancellationException) {
        throw e
    } catch (e: Exception) {
        if (runAttemptCount < MAX_ATTEMPTS) Result.retry() else Result.failure()
    }

    companion object {
        private const val KEY_FORCE = "force"
        private const val MAX_ATTEMPTS = 5

        fun enqueue(context: Context, force: Boolean = false) {
            val request = OneTimeWorkRequestBuilder<PushTokenSyncWorker>()
                .setConstraints(
                    Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build()
                )
                .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
                .setInputData(workDataOf(KEY_FORCE to force))
                .build()
            WorkManager.getInstance(context)
                .enqueueUniqueWork("push_token_sync", ExistingWorkPolicy.REPLACE, request)
        }
    }
}
```

`onNewToken`에서 토큰 값을 Worker에 넘기지 않고, Worker가 실행될 때 `FirebaseMessaging.getInstance().token`으로 **그 시점의 최신 토큰**을 읽는다. 대기 중에 토큰이 또 바뀌어도 오래된 값을 등록하지 않는다.

<br>

# 9. Android: 수신과 알림 표시

## 9-1. 수신 서비스

```kotlin
@AndroidEntryPoint
class ReminderMessagingService : FirebaseMessagingService() {

    @Inject lateinit var notifier: ReminderNotifier
    @Inject lateinit var deliveryLog: DeliveryLog
    @Inject lateinit var userIdProvider: UserIdProvider

    override fun onNewToken(token: String) {
        PushTokenSyncWorker.enqueue(applicationContext, force = true)
    }

    override fun onMessageReceived(message: RemoteMessage) {
        val payload = ReminderPayload.from(message.data) ?: return        // 알 수 없는 메시지는 무시

        // 로그아웃했거나 다른 계정으로 로그인한 기기에는 표시하지 않는다
        if (payload.userId != userIdProvider.currentUserId()) return

        // 같은 발송 건이 두 번 와도 한 번만 표시한다 (짧은 로컬 I/O라 허용)
        val isNew = runBlocking { deliveryLog.markIfNew(payload.deliveryId) }
        if (!isNew) return

        notifier.show(payload)
    }
}
```

```xml
<!-- AndroidManifest.xml -->
<service
    android:name=".push.ReminderMessagingService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>
```

`onMessageReceived`는 약 10초 안에 끝내야 한다. 무거운 작업(동기화, 이미지 다운로드)은 하지 말고 `WorkManager`에 넘긴다.

## 9-2. 페이로드 파싱: 순수 함수

```kotlin
data class ReminderPayload(
    val userId: String,
    val deliveryId: String,
    val title: String,
    val body: String,
    val deepLink: String,
    val fireAtMillis: Long?,
) {
    companion object {
        private const val TYPE = "reminder"
        private const val LINK_PREFIX = "myapp://"
        const val DEFAULT_LINK = "myapp://home"

        /** 계약에 맞지 않으면 null. 모르는 키는 무시한다 */
        fun from(data: Map<String, String>): ReminderPayload? {
            if (data["type"] != TYPE) return null
            val userId = data["userId"]?.takeIf { it.isNotBlank() } ?: return null
            val deliveryId = data["deliveryId"]?.takeIf { it.isNotBlank() } ?: return null

            val title = data["title"].orEmpty()
            val body = data["body"].orEmpty()
            if (title.isBlank() && body.isBlank()) return null

            // 우리 앱의 딥링크만 허용한다. 그 외에는 기본 화면
            val link = data["deepLink"]?.takeIf { it.startsWith(LINK_PREFIX) } ?: DEFAULT_LINK

            return ReminderPayload(userId, deliveryId, title, body, link, data["fireAt"]?.toLongOrNull())
        }
    }
}
```

딥링크를 서버가 보내주는 대로 열면 외부 URL이나 다른 앱으로 이동시킬 수 있다. 앱의 스킴으로 시작하는 값만 받는다.

## 9-3. 알림 표시

```kotlin
object ReminderChannel {
    const val ID = "reminder_v1"       // 중요도를 바꿔야 한다면 새 ID(reminder_v2)를 만든다 (10-3)

    fun ensure(context: Context) {
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.O) return
        val channel = NotificationChannel(
            ID,
            context.getString(R.string.channel_reminder_name),
            NotificationManager.IMPORTANCE_HIGH,
        ).apply { description = context.getString(R.string.channel_reminder_description) }
        context.getSystemService(NotificationManager::class.java).createNotificationChannel(channel)
    }
}

@Singleton
class ReminderNotifier @Inject constructor(
    @ApplicationContext private val context: Context,
) {
    @SuppressLint("MissingPermission")   // 아래에서 알림 가능 여부를 직접 확인한다
    fun show(payload: ReminderPayload) {
        if (context.notificationReadiness() != NotificationReadiness.Ready) return
        ReminderChannel.ensure(context)

        val openIntent = Intent(Intent.ACTION_VIEW, Uri.parse(payload.deepLink))
            .setPackage(context.packageName)

        val contentIntent = PendingIntent.getActivity(
            context,
            payload.deliveryId.hashCode(),                 // 건마다 다른 requestCode
            openIntent,
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
        )

        val notification = NotificationCompat.Builder(context, ReminderChannel.ID)
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle(payload.title)
            .setContentText(payload.body)
            .setStyle(NotificationCompat.BigTextStyle().bigText(payload.body))
            .setCategory(NotificationCompat.CATEGORY_REMINDER)
            .setPriority(NotificationCompat.PRIORITY_HIGH)       // Android 7.1 이하용
            .setAutoCancel(true)
            .setContentIntent(contentIntent)
            .apply { payload.fireAtMillis?.let { setWhen(it) } }
            .build()

        // tag = deliveryId: 같은 건이 다시 오면 새 알림이 아니라 기존 알림을 갱신한다
        NotificationManagerCompat.from(context).notify(payload.deliveryId, NOTIFICATION_ID, notification)
    }

    private companion object {
        const val NOTIFICATION_ID = 1001
    }
}
```

## 9-4. 중복 제거

서버가 같은 건을 두 번 보내는 경우는 드물지만 일어날 수 있다. (리스가 만료되어 재시도, `at-least-once` 호출) 두 겹으로 막는다.

| 방어선 | 방식 | 한계 |
| --- | --- | --- |
| `notify(tag = deliveryId, ...)` | 같은 태그의 알림은 새 알림이 아니라 갱신 | 사용자가 첫 알림을 이미 지웠다면 다시 나타남 |
| `DeliveryLog` | 최근 처리한 `deliveryId`를 저장해서 두 번째는 표시하지 않음 | 저장 개수를 제한해야 함 |

```kotlin
private val Context.deliveryDataStore by preferencesDataStore(name = "delivery_log")

@Singleton
class DeliveryLog @Inject constructor(
    @ApplicationContext context: Context,
) {
    private val dataStore = context.deliveryDataStore

    /** 처음 보는 deliveryId면 기록하고 true, 이미 처리했다면 false */
    suspend fun markIfNew(deliveryId: String): Boolean {
        var isNew = false
        dataStore.edit { prefs ->
            val ids = prefs[KEY]?.split(",")?.filter { it.isNotEmpty() } ?: emptyList()
            if (deliveryId !in ids) {
                isNew = true
                prefs[KEY] = (ids + deliveryId).takeLast(MAX_ENTRIES).joinToString(",")
            }
        }
        return isNew
    }

    private companion object {
        val KEY = stringPreferencesKey("recent_delivery_ids")
        const val MAX_ENTRIES = 30
    }
}
```

`deliveryId`는 `사용자ID_발송시각`이라 쉼표가 들어가지 않는다. 다른 형식을 쓴다면 구분자를 바꾼다.

## 9-5. 딥링크 연결

```xml
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:launchMode="singleTop">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="myapp" android:host="reminder" />
    </intent-filter>
</activity>
```

Compose Navigation에서는 목적지에 `navDeepLink { uriPattern = "myapp://reminder/{id}" }`를 연결한다. 알림을 탭했을 때 `PendingIntent.getActivity`로 **Activity를 직접 시작**해야 한다. Android 12 이상은 `BroadcastReceiver`나 `Service`를 거쳐 Activity를 여는 "트램폴린" 방식을 막는다.

<br>

# 10. 알림 권한과 채널

## 10-1. 알림이 보이려면 세 가지가 모두 필요하다

| 조건 | 설명 |
| --- | --- |
| 권한 | Android 13(API 33) 이상은 `POST_NOTIFICATIONS` 런타임 권한이 필요 |
| 앱 알림 설정 | 사용자가 시스템 설정에서 앱의 알림을 끄지 않았을 것 |
| 채널 설정 | Android 8(API 26) 이상은 해당 알림 채널이 꺼져 있지 않을 것 |

## 10-2. 알림 가능 여부 판단

```kotlin
/** 세 조건을 하나의 상태로 합친다. 순수 함수라 단위 테스트가 쉽다 */
fun resolveReadiness(
    permissionGranted: Boolean,
    appNotificationsEnabled: Boolean,
    channelImportance: Int?,          // 채널이 없거나 API 26 미만이면 null
): NotificationReadiness = when {
    !permissionGranted -> NotificationReadiness.PermissionNeeded
    !appNotificationsEnabled -> NotificationReadiness.DisabledInSettings
    channelImportance == NotificationManager.IMPORTANCE_NONE -> NotificationReadiness.ChannelBlocked
    else -> NotificationReadiness.Ready
}

fun Context.notificationReadiness(): NotificationReadiness {
    val permissionGranted = Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU ||
        ContextCompat.checkSelfPermission(this, Manifest.permission.POST_NOTIFICATIONS) ==
        PackageManager.PERMISSION_GRANTED

    val channelImportance = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        getSystemService(NotificationManager::class.java)
            .getNotificationChannel(ReminderChannel.ID)?.importance
    } else null

    return resolveReadiness(
        permissionGranted = permissionGranted,
        appNotificationsEnabled = NotificationManagerCompat.from(this).areNotificationsEnabled(),
        channelImportance = channelImportance,
    )
}
```

이 값이 `Ready`가 아니면 서버에 `notificationsEnabled = false`로 알려서 **서버가 보내지 않게** 한다. 표시할 수 없는 high 우선순위 메시지는 FCM이 우선순위를 낮출 수 있고, 불필요한 전송 비용도 든다.

## 10-3. 채널 규칙

- 채널은 **앱 시작 시(`Application.onCreate`) 미리 만든다.** 채널이 없으면 `channelImportance`를 읽을 수 없고, 서비스에서 처음 만들면 첫 알림이 지연될 수 있다.
- 채널을 한 번 만든 뒤에는 **앱이 중요도를 올릴 수 없다.** 사용자의 선택이기 때문이다. 중요도를 바꿔야 한다면 새 채널 ID(`reminder_v2`)를 만들고 이전 채널을 삭제한다.
- 같은 ID로 `createNotificationChannel`을 다시 호출하면 이름과 설명만 갱신된다. 앱 언어를 바꿨다면 호출해서 이름을 갱신한다.

```kotlin
@HiltAndroidApp
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        ReminderChannel.ensure(this)
    }
}
```

## 10-4. 권한 요청 시점

알림 권한은 앱을 켜자마자 요청하지 않는다. **사용자가 "예약 알림"을 켜려는 순간**에 요청하면 이유가 분명해서 허용률이 높다. (온보딩/권한 문서의 "맥락 기반 요청") 거부되면 알림 설정은 켜지 않고 이유를 안내한다.

## 10-5. 설정 화면으로 보내기

```kotlin
fun Context.openAppNotificationSettings() {
    startActivity(
        Intent(Settings.ACTION_APP_NOTIFICATION_SETTINGS)
            .putExtra(Settings.EXTRA_APP_PACKAGE, packageName)
    )
}

fun Context.openChannelNotificationSettings(channelId: String) {
    startActivity(
        Intent(Settings.ACTION_CHANNEL_NOTIFICATION_SETTINGS)
            .putExtra(Settings.EXTRA_APP_PACKAGE, packageName)
            .putExtra(Settings.EXTRA_CHANNEL_ID, channelId)
    )
}
```

| 상태 | 안내 |
| --- | --- |
| `PermissionNeeded` | 권한 요청. 영구 거부라면 앱 알림 설정으로 |
| `DisabledInSettings` | 앱 알림 설정으로 |
| `ChannelBlocked` | 해당 채널 설정으로 |

사용자가 설정에서 돌아오면 `ON_RESUME`에서 상태를 다시 읽는다. 설정 화면에서 값을 바꾼 것을 앱은 이벤트로 알 수 없다.

<br>

# 11. 사용자 설정 동기화와 시간대

## 11-1. 설정 저장소

앱은 `users/{uid}/settings/reminder` 문서에 설정을 쓰고, 서버의 트리거 함수가 이 문서를 보고 `nextFireAt`을 계산한다.

```kotlin
sealed interface SaveResult {
    data object Synced : SaveResult      // 서버가 확인함
    data object Queued : SaveResult      // 오프라인이라 대기 중. 연결되면 전송됨
}

data class SyncedSettings(
    val settings: ReminderSettings?,     // 문서가 없으면 null
    val hasPendingWrites: Boolean,       // 아직 서버에 반영되지 않은 로컬 변경이 있음
)

interface ReminderSettingsRepository {
    fun observe(uid: String): Flow<SyncedSettings>
    suspend fun save(uid: String, settings: ReminderSettings): SaveResult
}

@Singleton
class FirestoreReminderSettingsRepository @Inject constructor() : ReminderSettingsRepository {

    private fun doc(uid: String) = FirebaseFirestore.getInstance()
        .collection("users").document(uid)
        .collection("settings").document("reminder")

    override fun observe(uid: String): Flow<SyncedSettings> = callbackFlow {
        val registration = doc(uid).addSnapshotListener(MetadataChanges.INCLUDE) { snap, error ->
            if (error != null) { close(error); return@addSnapshotListener }
            trySend(
                SyncedSettings(
                    settings = snap?.toSettings(),
                    hasPendingWrites = snap?.metadata?.hasPendingWrites() == true,
                )
            )
        }
        awaitClose { registration.remove() }
    }

    override suspend fun save(uid: String, settings: ReminderSettings): SaveResult {
        val task = doc(uid).set(
            mapOf(
                "enabled" to settings.enabled,
                "timeOfDay" to settings.timeOfDay.format(DateTimeFormatter.ofPattern("HH:mm")),
                "timeZone" to settings.zoneId,
            ),
            SetOptions.merge(),
        )
        // Firestore의 쓰기 await는 서버가 확인할 때까지 끝나지 않는다. 오프라인에서는 무한 대기하므로
        // 시간 제한을 두고, 시간 안에 끝나지 않으면 "대기 중"으로 취급한다 (쓰기는 SDK가 큐에 보관한다)
        val synced = withTimeoutOrNull(3_000) { task.await(); true } ?: false
        return if (synced) SaveResult.Synced else SaveResult.Queued
    }
}

private fun DocumentSnapshot.toSettings(): ReminderSettings? {
    if (!exists()) return null
    val time = getString("timeOfDay")?.let { runCatching { LocalTime.parse(it) }.getOrNull() } ?: return null
    return ReminderSettings(
        enabled = getBoolean("enabled") ?: false,
        timeOfDay = time,
        zoneId = getString("timeZone") ?: ZoneId.systemDefault().id,
    )
}
```

Firestore는 로컬 캐시에 먼저 반영하므로 `observe()`의 리스너가 **쓰자마자 새 값을 방출**하고 `hasPendingWrites = true`가 된다. 서버가 확인하면 `false`로 한 번 더 방출된다. 별도의 낙관적 업데이트 코드를 만들지 않아도 된다. 쓰기가 보안 규칙에 거부되면 로컬 값도 원래대로 돌아가고 `await()`가 예외를 던진다.

## 11-2. 다음 발송 시각 계산: 서버와 같은 규칙

설정 화면에 "다음 알림: 내일 오전 9:00"을 보여주려면 앱도 같은 계산을 한다. 서버가 `nextFireAt`을 저장하더라도 미리보기는 로컬에서 계산하면 오프라인에서도 즉시 보인다.

```kotlin
fun nextFireAt(now: Instant, timeOfDay: LocalTime, zone: ZoneId): Instant {
    val today = now.atZone(zone).toLocalDate()
    val todayFire = today.atTime(timeOfDay).atZone(zone)
    return if (todayFire.toInstant().isAfter(now)) {
        todayFire.toInstant()
    } else {
        today.plusDays(1).atTime(timeOfDay).atZone(zone).toInstant()   // +24시간이 아니라 "다음 날의 같은 로컬 시각"
    }
}
```

`+24시간`으로 계산하면 서머타임 전환일에 한 시간씩 어긋난다. 반드시 **날짜를 더한 뒤 그 날의 로컬 시각으로** 계산한다. 존재하지 않는 시각(서머타임 시작 때의 건너뛴 시각)은 `java.time`이 앞으로 밀어서 해석하고, 두 번 존재하는 시각은 먼저 오는 쪽을 택한다. 서버의 luxon도 같은 방향으로 동작하는지 테스트로 맞춘다.

## 11-3. 시간대

| 정책 | 동작 | 적합한 경우 |
| --- | --- | --- |
| **설정한 시간대에 고정** | 설정을 저장할 때의 시간대를 계속 사용 | 약 복용처럼 "어디에 있든 이 시간대 기준" |
| **기기 시간대를 따라감** | 시간대가 바뀌면 설정의 `timeZone`을 갱신 | 매일 아침 9시 알림처럼 "내가 있는 곳 기준" |

기기 시간대를 따라가는 정책이라면 **앱을 켤 때** 저장된 시간대와 `ZoneId.systemDefault()`를 비교해서 다르면 설정을 다시 저장한다.

```kotlin
suspend fun syncTimeZoneIfNeeded(uid: String, current: ReminderSettings, followDevice: Boolean) {
    val deviceZone = ZoneId.systemDefault().id
    if (followDevice && current.enabled && current.zoneId != deviceZone) {
        repository.save(uid, current.copy(zoneId = deviceZone))
    }
}
```

시간대 변경 브로드캐스트(`ACTION_TIMEZONE_CHANGED`)를 받는 방법도 있지만 앱을 켤 때 확인하는 것이 단순하고, 앱이 꺼져 있는 동안의 변경도 다음 실행에서 반영된다. 서버는 사용자가 앱을 열기 전까지는 이전 시간대로 발송한다는 점을 감안한다.

## 11-4. Firestore 보안 규칙

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // 앱이 쓰는 설정: 본인만, 형식 검증
    match /users/{uid}/settings/reminder {
      allow read: if request.auth != null && request.auth.uid == uid;
      allow write: if request.auth != null && request.auth.uid == uid
        && request.resource.data.timeOfDay.matches('^([01][0-9]|2[0-3]):[0-5][0-9]$')
        && request.resource.data.enabled is bool;
    }

    // 앱이 쓰는 기기 등록: 본인만
    match /users/{uid}/devices/{deviceId} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }

    // 서버만 쓰는 스케줄: 본인은 읽기만 (Admin SDK는 규칙을 거치지 않는다)
    match /reminders/{uid} {
      allow read: if request.auth != null && request.auth.uid == uid;
      allow write: if false;
    }
  }
}
```

앱이 `nextFireAt`이나 `sendingUntil`을 직접 쓸 수 없게 막는 것이 핵심이다. 클라이언트가 이 값을 쓸 수 있으면 다른 사람의 발송 시각을 조작하거나 알림 폭탄을 만들 수 있다.

<br>

# 12. 신뢰성: Doze, 중복, 누락

## 12-1. 푸시가 도착하지 못하는 경우

| 상황 | 결과 | 대응 |
| --- | --- | --- |
| 앱이 **강제 종료**(설정에서 강제 중지)됨 | 사용자가 다시 앱을 실행하기 전까지 FCM이 전달되지 않음 | 정상 동작이다. 앱을 열 때 누락분을 확인 (12-4) |
| 기기가 **Doze(절전)** 상태 | 높은 우선순위만 즉시 전달 | `priority: high` + 반드시 알림을 표시 |
| 제조사의 **백그라운드 제한/배터리 최적화** | data 메시지 수신이 지연되거나 막히는 기기가 있음 | 앱 정보 화면에서 배터리 제한 해제를 안내 (선택) |
| 네트워크 없음 | `ttl` 동안 FCM이 보관했다가 연결되면 전달, 지나면 폐기 | `ttl`을 알림의 유효 시간에 맞춤 |
| 알림 권한/채널 꺼짐 | 도착해도 표시하지 않음 | 10장의 상태를 서버에 알려서 전송 자체를 막음 |
| 토큰 만료/삭제 | 서버가 `not-registered` 오류를 받음 | 서버가 토큰 문서를 삭제하고 앱이 다음 실행에서 재등록 |

**FCM 전송 성공은 기기 도착이나 알림 표시를 보장하지 않는다.** 서버의 `successCount`는 "FCM이 메시지를 받아들였다"는 뜻이다.

## 12-2. Doze와 우선순위

- 높은 우선순위 메시지가 도착하면 앱은 짧은 시간 동안 실행되고 네트워크를 쓸 수 있다. 이 시간에 `onMessageReceived`에서 **알림 표시만 하고** 끝낸다.
- 높은 우선순위로 보냈는데 알림이 표시되지 않는 일이 반복되면 FCM이 우선순위를 낮출 수 있다. 서버가 표시 불가 기기를 제외하는 이유다.
- Doze를 직접 확인하려면 다음 명령으로 강제로 진입시킨다.

```bash
adb shell dumpsys deviceidle force-idle
# ... 푸시 전송 후 확인 ...
adb shell dumpsys deviceidle unforce
```

## 12-3. 중복 방지: 세 겹

| 계층 | 방식 |
| --- | --- |
| 서버 | Firestore 트랜잭션으로 **리스** 획득. 동시에 실행된 tick이 같은 건을 처리하지 못함 |
| 서버 | `deliveryId = 사용자ID_발송시각`. 재시도해도 항상 같은 ID |
| 클라이언트 | `DeliveryLog`와 `notify(tag = deliveryId)`로 같은 ID는 한 번만 표시 |

## 12-4. 누락 보완

푸시는 "알려주는 수단"이지 "기록"이 아니다. 놓쳤을 때 사용자가 확인할 수 있는 곳이 필요하다.

| 방식 | 설명 |
| --- | --- |
| **인박스(알림 기록)** | 서버가 발송할 때 `users/{uid}/inbox/{deliveryId}` 문서를 남기고, 앱의 "알림" 화면이 이를 보여줌. 알림을 놓쳐도 앱을 열면 확인 가능 |
| 앱 실행 시 확인 | 서버의 `lastDeliveryId`를 읽어 마지막으로 표시한 `deliveryId`와 다르면 "놓친 알림이 있어요"를 안내 |
| 로컬 폴백 알람 | 중요한 알림은 서버 예약과 별개로 로컬 알람을 함께 걸고, 푸시가 먼저 도착하면 로컬을 취소 |

## 12-5. 정확도 요구별 선택

| 요구 | 선택 |
| --- | --- |
| 분 단위 오차 허용, 기기 간 동기화 필요 | 서버 예약 (이 문서) |
| 정시에 반드시 울려야 함 (알람) | 로컬 `AlarmManager`, 필요하면 서버 푸시를 보조로 |
| 둘 다 중요 | 서버 예약 + 로컬 폴백 (중복은 `deliveryId`/알림 태그로 제거) |

## 12-6. 서버 모니터링

- 스케줄 함수의 로그(`tick`, 처리 건수, 실패 건수, 건너뛴 건수)를 구조화해서 남기고, 실패율에 알림을 건다.
- Cloud Scheduler job의 실행 결과(성공/실패)와 함수의 오류 로그를 함께 본다.
- 일정 시간 동안 `tick` 로그가 없으면(스케줄러나 함수 장애) 경보가 울리게 한다.

<br>

# 13. MVI에서의 상태 관리

## 13-1. 무엇을 어디에 두는가

| 종류 | 위치 | 이유 |
| --- | --- | --- |
| 설정(켜짐, 시각, 시간대) | `UiState` (Firestore `observe`로 파생) | 원천은 서버 문서 하나 |
| 동기화 상태(대기 중) | `UiState` | `hasPendingWrites`에서 파생 |
| 알림 가능 상태(`NotificationReadiness`) | `UiState` (UI가 읽어서 Intent로 전달) | OS에서만 알 수 있는 값을 화면이 읽어 오면 ViewModel이 판단 |
| 다음 알림 시각(미리보기) | `UiState` (`nextFireAt()`으로 계산) | 설정에서 파생되는 값 |
| 권한 요청, 설정 이동 | `Effect` | 1회성 명령 |
| "켜기를 눌렀지만 권한이 없어서 보류 중" | ViewModel 내부 필드 | 권한을 받으면 이어서 켜기 위한 제어용 값 |

## 13-2. 계약

```kotlin
data class ReminderSettingsState(
    val isLoading: Boolean = true,
    val enabled: Boolean = false,
    val timeOfDay: LocalTime = LocalTime.of(9, 0),
    val zoneId: String = ZoneId.systemDefault().id,
    val readiness: NotificationReadiness = NotificationReadiness.Ready,
    val isPendingSync: Boolean = false,
    val nextFireAt: ZonedDateTime? = null,     // enabled일 때만 계산
) {
    /** 설정은 켜져 있지만 OS가 막고 있어서 실제로는 받지 못하는 상태 */
    val isBlockedByOs: Boolean
        get() = enabled && readiness != NotificationReadiness.Ready
}

sealed interface ReminderSettingsIntent {
    data class ToggleEnabled(val enabled: Boolean) : ReminderSettingsIntent
    data class ChangeTime(val time: LocalTime) : ReminderSettingsIntent
    data class ReadinessUpdated(val readiness: NotificationReadiness) : ReminderSettingsIntent    // ON_RESUME마다
    data class PermissionResult(val granted: Boolean, val permanentlyDenied: Boolean) : ReminderSettingsIntent
    data object ClickFixNotifications : ReminderSettingsIntent                                   // 경고 배너의 버튼
}

sealed interface ReminderSettingsEffect {
    data object RequestNotificationPermission : ReminderSettingsEffect
    data object OpenAppNotificationSettings : ReminderSettingsEffect
    data object OpenChannelNotificationSettings : ReminderSettingsEffect
    data class ShowMessage(@StringRes val messageRes: Int) : ReminderSettingsEffect
}
```

## 13-3. ViewModel

```kotlin
@HiltViewModel
class ReminderSettingsViewModel @Inject constructor(
    private val repository: ReminderSettingsRepository,
    private val userIdProvider: UserIdProvider,
    private val clock: Clock,
) : ViewModel() {

    private val _state = MutableStateFlow(ReminderSettingsState())
    val state = _state.asStateFlow()

    private val _effect = Channel<ReminderSettingsEffect>(Channel.BUFFERED)
    val effect = _effect.receiveAsFlow()

    private val uid: String? = userIdProvider.currentUserId()

    /** 켜려고 했지만 권한/설정이 막혀 있어서 보류한 상태. 해결되면 이어서 켠다 */
    private var pendingEnable = false

    init {
        uid?.let { id ->
            viewModelScope.launch {
                repository.observe(id).collect { synced ->
                    val settings = synced.settings
                    _state.update {
                        it.copy(
                            isLoading = false,
                            enabled = settings?.enabled ?: false,
                            timeOfDay = settings?.timeOfDay ?: it.timeOfDay,
                            zoneId = settings?.zoneId ?: it.zoneId,
                            isPendingSync = synced.hasPendingWrites,
                        ).withPreview()
                    }
                }
            }
        }
    }

    fun onIntent(intent: ReminderSettingsIntent) {
        when (intent) {
            is ReminderSettingsIntent.ToggleEnabled -> toggle(intent.enabled)

            is ReminderSettingsIntent.ChangeTime ->
                save(_state.value.enabled, intent.time)

            is ReminderSettingsIntent.ReadinessUpdated -> {
                _state.update { it.copy(readiness = intent.readiness) }
                // 설정에서 돌아와 이제 가능해졌다면 보류했던 "켜기"를 이어서 처리
                if (pendingEnable && intent.readiness == NotificationReadiness.Ready) {
                    pendingEnable = false
                    save(enabled = true, time = _state.value.timeOfDay)
                }
            }

            is ReminderSettingsIntent.PermissionResult -> when {
                intent.granted -> Unit                         // 이어서 ReadinessUpdated가 오면서 처리된다
                intent.permanentlyDenied -> send(ReminderSettingsEffect.OpenAppNotificationSettings)
                else -> {
                    pendingEnable = false
                    send(ReminderSettingsEffect.ShowMessage(R.string.reminder_permission_denied))
                }
            }

            ReminderSettingsIntent.ClickFixNotifications -> when (_state.value.readiness) {
                NotificationReadiness.PermissionNeeded -> send(ReminderSettingsEffect.RequestNotificationPermission)
                NotificationReadiness.DisabledInSettings -> send(ReminderSettingsEffect.OpenAppNotificationSettings)
                NotificationReadiness.ChannelBlocked -> send(ReminderSettingsEffect.OpenChannelNotificationSettings)
                NotificationReadiness.Ready -> Unit
            }
        }
    }

    private fun toggle(enabled: Boolean) {
        if (!enabled) {
            pendingEnable = false
            save(enabled = false, time = _state.value.timeOfDay)
            return
        }
        when (_state.value.readiness) {
            NotificationReadiness.Ready -> save(enabled = true, time = _state.value.timeOfDay)
            NotificationReadiness.PermissionNeeded -> {
                pendingEnable = true
                send(ReminderSettingsEffect.RequestNotificationPermission)
            }
            NotificationReadiness.DisabledInSettings -> {
                pendingEnable = true
                send(ReminderSettingsEffect.OpenAppNotificationSettings)
            }
            NotificationReadiness.ChannelBlocked -> {
                pendingEnable = true
                send(ReminderSettingsEffect.OpenChannelNotificationSettings)
            }
        }
    }

    private fun save(enabled: Boolean, time: LocalTime) {
        val id = uid ?: return
        val settings = ReminderSettings(enabled, time, _state.value.zoneId)
        viewModelScope.launch {
            try {
                repository.save(id, settings)          // Queued여도 로컬에는 이미 반영되고 observe로 돌아온다
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                send(ReminderSettingsEffect.ShowMessage(R.string.reminder_save_failed))
            }
        }
    }

    private fun ReminderSettingsState.withPreview(): ReminderSettingsState = copy(
        nextFireAt = if (enabled) {
            nextFireAt(clock.instant(), timeOfDay, ZoneId.of(zoneId)).atZone(ZoneId.of(zoneId))
        } else null
    )

    private fun send(effect: ReminderSettingsEffect) {
        viewModelScope.launch { _effect.send(effect) }
    }
}
```

설정을 저장하는 `save()`는 상태를 직접 바꾸지 않는다. Firestore의 로컬 캐시가 값을 반영하면 `observe`가 새 상태를 만들어 주는 **단방향 흐름**을 유지한다.

## 13-4. 화면

```kotlin
@Composable
fun ReminderSettingsScreen(viewModel: ReminderSettingsViewModel = hiltViewModel()) {
    val context = LocalContext.current
    val activity = remember(context) { context.findActivity() }
    val state by viewModel.state.collectAsStateWithLifecycle()
    val snackbarHostState = remember { SnackbarHostState() }
    var showTimePicker by rememberSaveable { mutableStateOf(false) }

    val permissionLauncher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->
        val permanentlyDenied = !granted && Build.VERSION.SDK_INT >= 33 &&
            !ActivityCompat.shouldShowRequestPermissionRationale(
                activity, Manifest.permission.POST_NOTIFICATIONS
            )
        viewModel.onIntent(ReminderSettingsIntent.PermissionResult(granted, permanentlyDenied))
        viewModel.onIntent(ReminderSettingsIntent.ReadinessUpdated(context.notificationReadiness()))
    }

    // 시작할 때, 그리고 설정 앱에서 돌아올 때마다 다시 확인
    LifecycleEventEffect(Lifecycle.Event.ON_RESUME) {
        viewModel.onIntent(ReminderSettingsIntent.ReadinessUpdated(context.notificationReadiness()))
    }

    LaunchedEffect(Unit) {
        viewModel.effect.collect { effect ->
            when (effect) {
                ReminderSettingsEffect.RequestNotificationPermission ->
                    if (Build.VERSION.SDK_INT >= 33) {
                        permissionLauncher.launch(Manifest.permission.POST_NOTIFICATIONS)
                    }
                ReminderSettingsEffect.OpenAppNotificationSettings -> context.openAppNotificationSettings()
                ReminderSettingsEffect.OpenChannelNotificationSettings ->
                    context.openChannelNotificationSettings(ReminderChannel.ID)
                is ReminderSettingsEffect.ShowMessage ->
                    snackbarHostState.showSnackbar(context.getString(effect.messageRes))
            }
        }
    }

    Scaffold(snackbarHost = { SnackbarHost(snackbarHostState) }) { padding ->
        Column(
            modifier = Modifier.padding(padding).fillMaxSize().padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(16.dp),
        ) {
            if (state.isBlockedByOs) {
                NotificationBlockedBanner(
                    readiness = state.readiness,
                    onFix = { viewModel.onIntent(ReminderSettingsIntent.ClickFixNotifications) },
                )
            }

            Row(
                modifier = Modifier.fillMaxWidth(),
                verticalAlignment = Alignment.CenterVertically,
                horizontalArrangement = Arrangement.SpaceBetween,
            ) {
                Text(stringResource(R.string.reminder_enable), style = MaterialTheme.typography.titleMedium)
                Switch(
                    checked = state.enabled,
                    onCheckedChange = { viewModel.onIntent(ReminderSettingsIntent.ToggleEnabled(it)) },
                    enabled = !state.isLoading,
                )
            }

            OutlinedButton(
                onClick = { showTimePicker = true },
                enabled = state.enabled,
            ) {
                Text(state.timeOfDay.format(DateTimeFormatter.ofLocalizedTime(FormatStyle.SHORT)))
            }

            state.nextFireAt?.let {
                Text(
                    text = stringResource(
                        R.string.reminder_next,
                        it.format(DateTimeFormatter.ofLocalizedDateTime(FormatStyle.MEDIUM, FormatStyle.SHORT)),
                    ),
                    style = MaterialTheme.typography.bodyMedium,
                )
            }

            if (state.isPendingSync) {
                Text(stringResource(R.string.reminder_sync_pending), style = MaterialTheme.typography.bodySmall)
            }
        }
    }

    if (showTimePicker) {
        ReminderTimePickerDialog(
            initial = state.timeOfDay,
            onConfirm = {
                showTimePicker = false
                viewModel.onIntent(ReminderSettingsIntent.ChangeTime(it))
            },
            onDismiss = { showTimePicker = false },
        )
    }
}

@Composable
private fun NotificationBlockedBanner(readiness: NotificationReadiness, onFix: () -> Unit) {
    val messageRes = when (readiness) {
        NotificationReadiness.PermissionNeeded -> R.string.reminder_blocked_permission
        NotificationReadiness.DisabledInSettings -> R.string.reminder_blocked_settings
        NotificationReadiness.ChannelBlocked -> R.string.reminder_blocked_channel
        NotificationReadiness.Ready -> return
    }
    Surface(color = MaterialTheme.colorScheme.errorContainer, shape = MaterialTheme.shapes.medium) {
        Row(
            modifier = Modifier.padding(start = 16.dp, end = 8.dp),
            verticalAlignment = Alignment.CenterVertically,
        ) {
            Text(stringResource(messageRes), modifier = Modifier.weight(1f))
            TextButton(onClick = onFix) { Text(stringResource(R.string.action_fix)) }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
private fun ReminderTimePickerDialog(
    initial: LocalTime,
    onConfirm: (LocalTime) -> Unit,
    onDismiss: () -> Unit,
) {
    val pickerState = rememberTimePickerState(
        initialHour = initial.hour,
        initialMinute = initial.minute,
        is24Hour = DateFormat.is24HourFormat(LocalContext.current),
    )
    AlertDialog(
        onDismissRequest = onDismiss,
        confirmButton = {
            TextButton(onClick = { onConfirm(LocalTime.of(pickerState.hour, pickerState.minute)) }) {
                Text(stringResource(R.string.action_ok))
            }
        },
        dismissButton = { TextButton(onClick = onDismiss) { Text(stringResource(R.string.action_cancel)) } },
        text = { TimePicker(state = pickerState) },
    )
}
```

`findActivity()`는 이전 문서(이미지 업로드, 온보딩)와 같은 함수를 쓴다.

<br>

# 14. 테스트

## 14-1. 순수 함수: 다음 발송 시각

```kotlin
class NextFireAtTest {

    private val seoul = ZoneId.of("Asia/Seoul")
    private val newYork = ZoneId.of("America/New_York")

    private fun at(year: Int, month: Int, day: Int, hour: Int, minute: Int, zone: ZoneId) =
        ZonedDateTime.of(year, month, day, hour, minute, 0, 0, zone).toInstant()

    @Test fun 아직_오늘_시각_전이면_오늘() {
        val next = nextFireAt(at(2026, 12, 12, 8, 59, seoul), LocalTime.of(9, 0), seoul).atZone(seoul)
        assertEquals(LocalDate.of(2026, 12, 12), next.toLocalDate())
    }

    @Test fun 정각이면_다음_날() {
        val next = nextFireAt(at(2026, 12, 12, 9, 0, seoul), LocalTime.of(9, 0), seoul).atZone(seoul)
        assertEquals(LocalDate.of(2026, 12, 13), next.toLocalDate())
    }

    @Test fun 서머타임_시작일에_존재하지_않는_시각은_앞으로_밀린다() {
        val next = nextFireAt(at(2026, 3, 7, 20, 0, newYork), LocalTime.of(2, 30), newYork).atZone(newYork)
        assertEquals(LocalDate.of(2026, 3, 8), next.toLocalDate())
        assertEquals(LocalTime.of(3, 30), next.toLocalTime())
    }

    @Test fun 서머타임_종료일에_두_번_존재하는_시각은_먼저_오는_쪽() {
        val next = nextFireAt(at(2026, 10, 31, 23, 0, newYork), LocalTime.of(1, 30), newYork).atZone(newYork)
        assertEquals(LocalDate.of(2026, 11, 1), next.toLocalDate())
        assertEquals(ZoneOffset.ofHours(-4), next.offset)
    }

    @Test fun 하루_뒤가_아니라_다음_날의_같은_로컬_시각() {
        // 서머타임 시작 전날 9시 -> 다음 날 9시는 23시간 뒤
        val now = at(2026, 3, 7, 9, 0, newYork)
        val next = nextFireAt(now, LocalTime.of(9, 0), newYork)
        assertEquals(23L, Duration.between(now, next).toHours())
    }
}
```

서버(luxon)의 계산도 같은 입력으로 같은 결과가 나오는지 서버 단위 테스트에서 확인한다. 앱과 서버의 계산이 달라지면 미리보기와 실제 발송 시각이 어긋난다.

## 14-2. 순수 함수: 페이로드, 상태 판별, 동기화 판단

```kotlin
class ReminderPayloadTest {

    private val valid = mapOf(
        "type" to "reminder", "userId" to "u1", "deliveryId" to "u1_100",
        "title" to "제목", "body" to "본문", "deepLink" to "myapp://reminder/u1",
    )

    @Test fun 올바른_페이로드는_파싱된다() = assertNotNull(ReminderPayload.from(valid))

    @Test fun type이_다르면_null() = assertNull(ReminderPayload.from(valid + ("type" to "promo")))

    @Test fun deliveryId가_없으면_null() = assertNull(ReminderPayload.from(valid - "deliveryId"))

    @Test fun userId가_없으면_null() = assertNull(ReminderPayload.from(valid - "userId"))

    @Test fun 제목과_본문이_모두_비어_있으면_null() =
        assertNull(ReminderPayload.from(valid + ("title" to "") + ("body" to "")))

    @Test fun 앱_스킴이_아닌_딥링크는_기본_화면으로_바뀐다() {
        val payload = ReminderPayload.from(valid + ("deepLink" to "https://evil.example.com"))
        assertEquals(ReminderPayload.DEFAULT_LINK, payload?.deepLink)
    }

    @Test fun 모르는_키는_무시한다() =
        assertNotNull(ReminderPayload.from(valid + ("futureField" to "x")))
}

class ResolveReadinessTest {
    @Test fun 권한이_없으면_PermissionNeeded() =
        assertEquals(NotificationReadiness.PermissionNeeded, resolveReadiness(false, true, 4))

    @Test fun 앱_알림이_꺼져_있으면_DisabledInSettings() =
        assertEquals(NotificationReadiness.DisabledInSettings, resolveReadiness(true, false, 4))

    @Test fun 채널이_꺼져_있으면_ChannelBlocked() =
        assertEquals(NotificationReadiness.ChannelBlocked, resolveReadiness(true, true, NotificationManager.IMPORTANCE_NONE))

    @Test fun 모두_괜찮으면_Ready() =
        assertEquals(NotificationReadiness.Ready, resolveReadiness(true, true, 4))

    @Test fun 채널을_읽을_수_없어도_나머지가_괜찮으면_Ready() =
        assertEquals(NotificationReadiness.Ready, resolveReadiness(true, true, null))
}

class ShouldSyncTest {
    private val base = RegistrationSnapshot("t1", true, "Asia/Seoul", atMillis = 1_000_000)

    @Test fun 처음이면_동기화() = assertTrue(shouldSync(null, base))

    @Test fun 바뀐_게_없고_최근이면_건너뛴다() =
        assertFalse(shouldSync(base, base.copy(atMillis = base.atMillis + 60_000)))

    @Test fun 토큰이_바뀌면_동기화() = assertTrue(shouldSync(base, base.copy(token = "t2")))

    @Test fun 알림_가능_상태가_바뀌면_동기화() =
        assertTrue(shouldSync(base, base.copy(notificationsEnabled = false)))

    @Test fun 시간대가_바뀌면_동기화() =
        assertTrue(shouldSync(base, base.copy(timeZoneId = "America/New_York")))

    @Test fun 일주일이_지나면_동기화() =
        assertTrue(shouldSync(base, base.copy(atMillis = base.atMillis + 7L * 24 * 60 * 60 * 1000)))
}
```

## 14-3. ViewModel: Fake로 시나리오 검증

```kotlin
class FakeReminderSettingsRepository : ReminderSettingsRepository {
    private val flow = MutableStateFlow(SyncedSettings(null, false))
    var saved: ReminderSettings? = null
    var failSave = false

    override fun observe(uid: String): Flow<SyncedSettings> = flow

    override suspend fun save(uid: String, settings: ReminderSettings): SaveResult {
        if (failSave) error("save failed")
        saved = settings
        flow.value = SyncedSettings(settings, hasPendingWrites = false)   // 로컬 캐시 반영을 흉내
        return SaveResult.Synced
    }
}

private fun viewModel(repo: ReminderSettingsRepository) = ReminderSettingsViewModel(
    repository = repo,
    userIdProvider = object : UserIdProvider { override fun currentUserId() = "u1" },
    clock = Clock.fixed(Instant.parse("2026-12-12T00:00:00Z"), ZoneOffset.UTC),
)
```

```kotlin
@Test
fun 알림이_가능하면_켜기가_바로_저장된다() = runTest {
    val repo = FakeReminderSettingsRepository()
    val vm = viewModel(repo)
    vm.onIntent(ReminderSettingsIntent.ReadinessUpdated(NotificationReadiness.Ready))

    vm.onIntent(ReminderSettingsIntent.ToggleEnabled(true))

    assertEquals(true, repo.saved?.enabled)
    assertTrue(vm.state.value.enabled)
}

@Test
fun 권한이_없으면_저장하지_않고_권한_요청을_보낸다() = runTest {
    val repo = FakeReminderSettingsRepository()
    val vm = viewModel(repo)
    vm.onIntent(ReminderSettingsIntent.ReadinessUpdated(NotificationReadiness.PermissionNeeded))

    vm.onIntent(ReminderSettingsIntent.ToggleEnabled(true))

    assertNull(repo.saved)
    assertEquals(ReminderSettingsEffect.RequestNotificationPermission, vm.effect.first())
}

@Test
fun 권한을_받은_뒤_Ready가_되면_보류했던_켜기가_저장된다() = runTest {
    val repo = FakeReminderSettingsRepository()
    val vm = viewModel(repo)
    vm.onIntent(ReminderSettingsIntent.ReadinessUpdated(NotificationReadiness.PermissionNeeded))
    vm.onIntent(ReminderSettingsIntent.ToggleEnabled(true))

    vm.onIntent(ReminderSettingsIntent.PermissionResult(granted = true, permanentlyDenied = false))
    vm.onIntent(ReminderSettingsIntent.ReadinessUpdated(NotificationReadiness.Ready))

    assertEquals(true, repo.saved?.enabled)
}

@Test
fun 권한을_거부하면_켜지지_않고_보류도_해제된다() = runTest {
    val repo = FakeReminderSettingsRepository()
    val vm = viewModel(repo)
    vm.onIntent(ReminderSettingsIntent.ReadinessUpdated(NotificationReadiness.PermissionNeeded))
    vm.onIntent(ReminderSettingsIntent.ToggleEnabled(true))
    vm.effect.first()                                           // 권한 요청 Effect 소비

    vm.onIntent(ReminderSettingsIntent.PermissionResult(granted = false, permanentlyDenied = false))
    vm.onIntent(ReminderSettingsIntent.ReadinessUpdated(NotificationReadiness.Ready))   // 나중에 설정에서 켰다 해도

    assertNull(repo.saved)                                      // 보류가 해제되어 자동으로 켜지지 않는다
}

@Test
fun 영구_거부면_앱_알림_설정으로_보낸다() = runTest {
    val vm = viewModel(FakeReminderSettingsRepository())
    vm.onIntent(ReminderSettingsIntent.ReadinessUpdated(NotificationReadiness.PermissionNeeded))
    vm.onIntent(ReminderSettingsIntent.ToggleEnabled(true))
    vm.effect.first()

    vm.onIntent(ReminderSettingsIntent.PermissionResult(granted = false, permanentlyDenied = true))

    assertEquals(ReminderSettingsEffect.OpenAppNotificationSettings, vm.effect.first())
}

@Test
fun 켜져_있는데_OS가_막고_있으면_isBlockedByOs() = runTest {
    val repo = FakeReminderSettingsRepository()
    val vm = viewModel(repo)
    vm.onIntent(ReminderSettingsIntent.ReadinessUpdated(NotificationReadiness.Ready))
    vm.onIntent(ReminderSettingsIntent.ToggleEnabled(true))

    vm.onIntent(ReminderSettingsIntent.ReadinessUpdated(NotificationReadiness.ChannelBlocked))

    assertTrue(vm.state.value.isBlockedByOs)
}

@Test
fun 저장에_실패하면_에러를_알린다() = runTest {
    val repo = FakeReminderSettingsRepository().apply { failSave = true }
    val vm = viewModel(repo)
    vm.onIntent(ReminderSettingsIntent.ReadinessUpdated(NotificationReadiness.Ready))

    vm.onIntent(ReminderSettingsIntent.ToggleEnabled(true))

    assertEquals(ReminderSettingsEffect.ShowMessage(R.string.reminder_save_failed), vm.effect.first())
}
```

`viewModelScope`를 쓰므로 `Dispatchers.setMain(UnconfinedTestDispatcher())`를 테스트 규칙으로 설정한다.

## 14-4. 알림 표시: Robolectric

`ReminderNotifier`는 Android 프레임워크를 쓰므로 Robolectric으로 검증한다.

- 같은 `deliveryId`로 `show()`를 두 번 호출해도 활성 알림이 **하나**다. (`ShadowNotificationManager`의 `allNotifications`)
- 알림 권한이 없거나 채널이 꺼져 있으면 알림이 표시되지 않는다.
- `contentIntent`의 `data`가 페이로드의 딥링크이고 `package`가 앱의 패키지다.

## 14-5. 서버: 스케줄 함수 확인

| 방법 | 설명 |
| --- | --- |
| 순수 로직 단위 테스트 | 다음 시각 계산, 리스 판정, 오래된 알림 판정 같은 로직을 함수로 분리해서 Jest/Vitest로 테스트 |
| Firebase 에뮬레이터 | Firestore, Functions 에뮬레이터로 트리거 함수와 보안 규칙을 확인. 스케줄 함수는 에뮬레이터가 **자동으로 주기 실행하지 않으므로** Functions shell 등으로 직접 호출 |
| 배포 환경 | Cloud Scheduler 콘솔의 **강제 실행(Force run)** 으로 즉시 한 번 호출 |

## 14-6. 기기로 직접 푸시 보내보기

Firebase 콘솔의 테스트 메시지는 notification 메시지로 나가서 앱이 백그라운드일 때 `onMessageReceived`를 거치지 않는다. **data 메시지는 HTTP v1 API로 직접 보낸다.**

```bash
curl -X POST "https://fcm.googleapis.com/v1/projects/<PROJECT_ID>/messages:send" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d '{
    "message": {
      "token": "<DEVICE_TOKEN>",
      "data": {
        "type": "reminder",
        "userId": "<UID>",
        "deliveryId": "test_001",
        "title": "테스트 알림",
        "body": "data 메시지로 보낸 알림이에요",
        "deepLink": "myapp://reminder/test",
        "schemaVersion": "1"
      },
      "android": { "priority": "HIGH" }
    }
  }'
```

사용하는 계정에 FCM 전송 권한이 있어야 한다.

## 14-7. 수동 확인 체크리스트

- 앱이 **포그라운드 / 백그라운드 / 최근 앱에서 밀어서 종료** 상태일 때 모두 알림이 뜬다. (설정에서 "강제 중지"한 상태는 전달되지 않는 것이 정상이다.)
- 같은 `deliveryId`로 두 번 보내도 알림은 하나다.
- 다른 계정으로 로그인한 기기에 이전 계정의 알림이 오지 않는다. (`userId` 불일치 시 무시)
- 로그아웃 후에는 서버의 기기 등록이 지워지고 알림이 오지 않는다.
- 알림 권한을 거부/영구 거부했을 때 켜기가 보류되고, 설정에서 허용하고 돌아오면 이어서 켜진다.
- 시스템 설정에서 앱 알림 또는 채널을 끄면 설정 화면에 경고 배너가 뜨고, 서버의 `notificationsEnabled`가 `false`가 된다.
- 비행기 모드에서 설정을 바꾸면 "동기화 대기 중"이 보이고, 연결 후 반영된다.
- 시간대를 바꾸고 앱을 켜면 (기기 시간대를 따르는 정책이라면) 설정의 시간대가 갱신된다.
- 서머타임이 있는 시간대로 설정하고 전환일 전후의 발송 시각을 확인한다.
- Doze 강제 진입 상태에서 푸시가 도착한다.
- 푸시를 보낸 뒤 기기를 오프라인으로 두었다가 `ttl` 안에/밖에 연결했을 때 동작이 다르다.
- 알림을 탭하면 딥링크 화면이 열리고, 뒤로 가기가 자연스럽다.
- 앱 언어를 바꾼 뒤 채널 이름이 갱신된다.

<br>

# 15. 흔한 실수

## 15-1. Scheduler 주기보다 정밀한 시각을 기대

매 분 호출이면 알림은 설정 시각보다 최대 1분 이상 늦을 수 있다. 정시가 핵심이면 로컬 알람을 쓰거나 함께 쓴다.

## 15-2. 스케줄 함수가 멱등하지 않음

Cloud Scheduler는 at-least-once라서 같은 호출이 두 번 올 수 있다. 조회 후 바로 보내지 말고 **리스를 먼저 획득**하고, 같은 발송 건은 같은 `deliveryId`를 쓴다.

## 15-3. 클라이언트가 `nextFireAt`을 직접 씀

앱이 스케줄을 직접 쓰면 값 조작과 알림 폭탄 위험이 있다. 앱은 설정만 쓰고, 서버의 트리거 함수가 `nextFireAt`을 계산한다. 보안 규칙으로 서버 전용 문서의 쓰기를 막는다.

## 15-4. `+24시간`으로 다음 시각 계산

서머타임 전환일에 한 시간씩 어긋난다. 날짜를 더한 뒤 그 날의 로컬 시각으로 계산한다.

## 15-5. Scheduler의 `timeZone`을 사용자 시간대로 착각

그 값은 cron 식을 해석하는 시간대일 뿐이다. 사용자의 현지 시각은 데이터(`timeZone` 필드)로 들고 서버가 계산한다.

## 15-6. 사용자마다 Scheduler job을 만듦

job 수 한도와 관리 부담 때문에 확장되지 않는다. job 하나가 매 분 "발송할 때가 된 알림"을 조회하는 방식을 쓰거나, 정밀도가 필요하면 Cloud Tasks를 쓴다.

## 15-7. 죽은 토큰을 정리하지 않음

`registration-token-not-registered` 응답을 받아도 토큰을 지우지 않으면 매번 실패 전송이 쌓인다. 오류 코드를 보고 서버가 삭제한다.

## 15-8. 토큰을 사용자당 하나만 저장

여러 기기를 쓰는 사용자는 한 기기에만 알림을 받는다. `deviceId`를 문서 ID로 하는 기기별 문서를 둔다.

## 15-9. 로그아웃해도 서버의 기기 등록이 남음

다른 사람이 같은 기기에 로그인하면 이전 사용자의 알림을 받을 수 있다. 로그아웃 **전에** 서버 등록을 삭제하고 `deleteToken()`을 호출하며, 수신 측에서도 `userId`가 현재 사용자와 같은지 확인한다.

## 15-10. notification 메시지에서 `onMessageReceived`를 기대

앱이 백그라운드이면 시스템이 알림을 대신 표시하고 `onMessageReceived`는 호출되지 않는다. 중복 제거나 계정 확인이 필요한 예약 알림은 data 메시지로 보낸다.

## 15-11. data 값에 숫자나 객체를 넣음

FCM의 `data`는 문자열 키-값만 허용한다. 숫자는 문자열로 바꿔 보내고 앱에서 파싱한다.

## 15-12. 알림 채널을 만들지 않음

Android 8 이상은 채널이 없으면 알림이 표시되지 않는다. 앱 시작 시 채널을 만들고, 중요도를 바꿔야 하면 새 채널 ID를 만든다.

## 15-13. 알림을 보여줄 수 없는데 서버는 계속 전송

권한/채널 상태를 서버에 알리지 않으면 표시되지 않는 high 메시지가 쌓여 우선순위가 낮아질 수 있다. `notificationsEnabled`를 동기화하고 서버가 제외한다.

## 15-14. `PendingIntent` 플래그와 requestCode

`FLAG_IMMUTABLE`이 없으면 Android 12 이상에서 예외가 난다. 모든 알림이 같은 `requestCode`를 쓰면 이전 `PendingIntent`가 덮어써진다. 발송 건마다 다른 값을 쓴다.

## 15-15. 알림 탭에서 트램폴린 사용

`BroadcastReceiver`나 `Service`를 거쳐 Activity를 열면 Android 12 이상에서 막힌다. `PendingIntent.getActivity`로 Activity를 바로 시작한다.

## 15-16. 딥링크를 검증 없이 엶

서버가 보낸 URL을 그대로 열면 외부 사이트나 다른 앱으로 보낼 수 있다. 앱의 스킴으로 시작하는 값만 허용한다.

## 15-17. `onMessageReceived`에서 무거운 작업

약 10초 안에 끝내야 한다. 동기화, 이미지 다운로드는 `WorkManager`로 넘긴다.

## 15-18. Firestore 쓰기를 오프라인에서 `await`

서버가 확인할 때까지 끝나지 않아서 오프라인에서는 무한 대기한다. 시간 제한을 두고 "대기 중"으로 처리하며, 로컬 캐시와 `hasPendingWrites`로 상태를 보여준다.

## 15-19. 토큰을 한 번 등록하고 갱신하지 않음

토큰은 바뀌고, 오래 사용되지 않으면 만료된다. 변화가 있거나 일정 기간이 지나면 다시 동기화한다.

## 15-20. 에뮬레이터에서 스케줄이 자동 실행되기를 기대

Functions 에뮬레이터는 스케줄 함수를 주기적으로 실행하지 않는다. 직접 호출하거나 배포 환경에서 Cloud Scheduler 강제 실행을 쓴다.

## 15-21. 전송 성공을 도착으로 착각

`successCount`는 FCM이 메시지를 받아들였다는 뜻이다. 기기 도착이나 표시를 보장하지 않으므로 인박스나 앱 실행 시 확인 같은 보완책을 둔다.

<br>

# 16. 전체 예제 (복붙용)

## 16-1. 모델 / 계약

```kotlin
data class ReminderSettings(
    val enabled: Boolean,
    val timeOfDay: LocalTime,
    val zoneId: String,
)

enum class NotificationReadiness { Ready, PermissionNeeded, DisabledInSettings, ChannelBlocked }

// ReminderPayload, resolveReadiness()    -> 9-2, 10-2
// RegistrationSnapshot, shouldSync()     -> 8-4
// nextFireAt()                           -> 11-2
// ReminderSettingsState/Intent/Effect    -> 13-2
```

## 16-2. 코드 위치

| 코드 | 위치 |
| --- | --- |
| Firestore 데이터 모델 | 2-3 |
| 트리거 함수 `syncReminderSchedule` | 6-1 |
| 스케줄 함수 `sendDueReminders`, `processReminder`, `sendToDevices` | 6-2 ~ 6-4 |
| 페이로드 계약 | 7장 |
| `PushRegistrationStore`, `PushTokenRepository`, `PushTokenSyncWorker` | 8-5 ~ 8-7 |
| `ReminderMessagingService` | 9-1 |
| `ReminderPayload.from()` | 9-2 |
| `ReminderChannel`, `ReminderNotifier` | 9-3 |
| `DeliveryLog` | 9-4 |
| `notificationReadiness()`, 설정 화면 이동 함수 | 10-2, 10-5 |
| `ReminderSettingsRepository` | 11-1 |
| 보안 규칙 | 11-4 |
| `ReminderSettingsViewModel`, `ReminderSettingsScreen` | 13-3, 13-4 |

위 코드를 그대로 사용한다.

## 16-3. 매니페스트

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.INTERNET" />

<application android:name=".App" ...>

    <!-- notification 메시지가 오는 경우를 위한 기본값 -->
    <meta-data
        android:name="com.google.firebase.messaging.default_notification_channel_id"
        android:value="reminder_v1" />
    <meta-data
        android:name="com.google.firebase.messaging.default_notification_icon"
        android:resource="@drawable/ic_notification" />

    <service
        android:name=".push.ReminderMessagingService"
        android:exported="false">
        <intent-filter>
            <action android:name="com.google.firebase.MESSAGING_EVENT" />
        </intent-filter>
    </service>

    <activity
        android:name=".MainActivity"
        android:exported="true"
        android:launchMode="singleTop">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
        <intent-filter>
            <action android:name="android.intent.action.VIEW" />
            <category android:name="android.intent.category.DEFAULT" />
            <category android:name="android.intent.category.BROWSABLE" />
            <data android:scheme="myapp" android:host="reminder" />
        </intent-filter>
    </activity>
</application>
```

## 16-4. Hilt 모듈

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class PushBindsModule {

    @Binds abstract fun bindPushRegistrationStore(impl: DataStorePushRegistrationStore): PushRegistrationStore
    @Binds abstract fun bindPushTokenRepository(impl: FirestorePushTokenRepository): PushTokenRepository
    @Binds abstract fun bindReminderSettingsRepository(impl: FirestoreReminderSettingsRepository): ReminderSettingsRepository
}

@Module
@InstallIn(SingletonComponent::class)
object PushProvidesModule {

    @Provides
    @Singleton
    fun provideClock(): Clock = Clock.systemDefaultZone()

    // UserIdProvider는 앱의 인증 구현에 맞게 제공한다. 예: FirebaseAuth.getInstance().currentUser?.uid
    @Provides
    @Singleton
    fun provideUserIdProvider(): UserIdProvider = object : UserIdProvider {
        override fun currentUserId(): String? = FirebaseAuth.getInstance().currentUser?.uid
    }
}
```

로그인 직후와 앱 시작 시에 동기화를 예약한다.

```kotlin
// 로그인 성공 직후
PushTokenSyncWorker.enqueue(context, force = true)

// 앱 시작 (Application.onCreate 또는 MainActivity)
PushTokenSyncWorker.enqueue(context)       // 변화가 없으면 shouldSync()가 건너뛴다

// 로그아웃 (인증 정보를 지우기 전에)
pushTokenRepository.unregister()
```

## 16-5. 서버 의존성과 배포

```bash
# functions 폴더
npm install firebase-functions firebase-admin luxon
npm install --save-dev typescript @types/luxon

firebase deploy --only functions
```

## 16-6. 문자열 리소스

```xml
<!-- res/values/strings.xml -->
<string name="channel_reminder_name">예약 알림</string>
<string name="channel_reminder_description">설정한 시간에 보내는 알림이에요</string>
<string name="reminder_enable">예약 알림 받기</string>
<string name="reminder_next">다음 알림: %1$s</string>
<string name="reminder_sync_pending">동기화 대기 중이에요. 연결되면 반영돼요</string>
<string name="reminder_permission_denied">알림 권한이 필요해요</string>
<string name="reminder_save_failed">설정을 저장하지 못했어요</string>
<string name="reminder_blocked_permission">알림 권한이 꺼져 있어서 알림을 받을 수 없어요</string>
<string name="reminder_blocked_settings">시스템 설정에서 앱 알림이 꺼져 있어요</string>
<string name="reminder_blocked_channel">이 알림 종류가 꺼져 있어요</string>
<string name="action_fix">해결하기</string>
<string name="action_ok">확인</string>
<string name="action_cancel">취소</string>
```

## 16-7. 의존성

```kotlin
// build.gradle.kts (app)
implementation(platform("com.google.firebase:firebase-bom:<최신 버전>"))
implementation("com.google.firebase:firebase-messaging")
implementation("com.google.firebase:firebase-firestore")
implementation("com.google.firebase:firebase-auth")
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-play-services:<최신 버전>")   // Task.await()

implementation("androidx.work:work-runtime-ktx:<최신 버전>")
implementation("androidx.hilt:hilt-work:<최신 버전>")
implementation("androidx.datastore:datastore-preferences:<최신 버전>")
implementation("androidx.lifecycle:lifecycle-runtime-compose:<최신 버전>")
implementation("androidx.hilt:hilt-navigation-compose:<최신 버전>")

// java.time을 minSdk 26 미만에서 쓴다면
coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:<최신 버전>")

testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:<최신 버전>")
testImplementation("org.robolectric:robolectric:<최신 버전>")
```

<br>

# 정리

1. 예약 알림은 **시계를 서버에 두는 구조**다. Cloud Scheduler가 정해진 주기(최소 1분)로 스케줄 함수를 호출하고, 함수가 "발송할 때가 된 알림"을 찾아 FCM으로 보내며, Android 앱은 수신과 표시를 책임진다. 정확한 정시가 핵심이라면 로컬 `AlarmManager`를 쓰거나 서버 예약과 함께 쓴다.
2. 데이터의 원천을 나눈다. 앱은 **설정**(`enabled`, `timeOfDay`, `timeZone`)만 쓰고, 서버의 트리거 함수가 **`nextFireAt`**을 계산해서 서버 전용 문서에 저장한다. 보안 규칙으로 앱이 스케줄과 리스를 쓰지 못하게 막는다.
3. Cloud Scheduler는 **at-least-once**로 호출하므로 스케줄 함수는 **멱등**해야 한다. Firestore 트랜잭션으로 **리스**를 먼저 획득하고, 발송 건마다 `사용자ID_발송시각` 형태의 **`deliveryId`** 를 만들며, 너무 늦은 알림은 보내지 않고 건너뛴다. 다음 시각은 `+24시간`이 아니라 "다음 날의 같은 로컬 시각"으로 계산해서 서머타임에도 어긋나지 않게 한다.
4. 푸시는 **data 메시지 + 높은 우선순위**로 보낸다. 앱이 `deliveryId` 중복 제거, `userId` 확인, 딥링크 검증, 권한/채널 확인을 직접 처리하기 위해서다. 모든 값은 문자열이고, 알림이 실제로 표시되어야 한다.
5. 토큰은 **앱이 만든 `deviceId`** 로 기기별 문서에 upsert한다. `onNewToken`, 로그인 직후, 앱 시작, 권한/시간대 변화에서 동기화하고 `shouldSync()`로 불필요한 쓰기를 막으며, 동기화는 `WorkManager`로 재시도한다. 로그아웃에서는 인증이 살아 있을 때 서버 등록을 삭제하고 `deleteToken()`을 호출한다.
6. 알림이 보이려면 **권한(Android 13+) + 앱 알림 설정 + 채널 설정**이 모두 필요하다. 이를 `NotificationReadiness` 하나로 합쳐서 판단하고, `Ready`가 아니면 서버에 `notificationsEnabled = false`로 알려서 보내지 않게 한다. 설정 화면은 "켜져 있지만 OS가 막고 있는" 상태를 경고 배너로 보여주고 해당 설정 화면으로 안내한다.
7. 알림 표시는 `notify(tag = deliveryId, ...)`와 `DeliveryLog`로 중복을 막고, `PendingIntent.getActivity`로 Activity를 직접 시작한다(`FLAG_IMMUTABLE`, 건마다 다른 requestCode). 채널은 앱 시작 시 만들고, 중요도를 바꿔야 하면 새 채널 ID를 쓴다.
8. 설정은 Firestore의 로컬 캐시와 `hasPendingWrites`로 낙관적 UI와 "동기화 대기 중" 표시를 해결한다. 쓰기 `await`는 오프라인에서 끝나지 않으므로 시간 제한을 둔다. 미리보기용 `nextFireAt()`은 앱과 서버가 같은 규칙을 쓰도록 테스트로 맞춘다.
9. FCM 전송 성공은 기기 도착이나 표시를 보장하지 않는다. 강제 종료, Doze, 제조사 제한, 네트워크 단절에서 누락될 수 있으므로 **인박스**나 앱 실행 시 확인 같은 보완책을 둔다. 서버는 tick 로그와 실패율을 모니터링하고, 죽은 토큰을 정리한다.
10. 흔한 실수는 정밀도 과신, 비멱등 함수, 클라이언트의 스케줄 직접 쓰기, `+24시간` 계산, Scheduler `timeZone` 혼동, 사용자별 Scheduler job, 죽은 토큰 방치, 사용자당 토큰 하나, 로그아웃 시 등록 미삭제, notification 메시지에 `onMessageReceived` 기대, 채널 미생성, 알림 불가 기기에 전송, `PendingIntent` 플래그 누락, 트램폴린, 딥링크 무검증, 오프라인 `await`, 에뮬레이터 자동 실행 기대다.
