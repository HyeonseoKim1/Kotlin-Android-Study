# In-App Purchases & Subscriptions

Google Play Billing, 구독 상태 관리, 구매 검증 및 서버 연동을 다루는
Android 인앱 결제 구현 실무 가이드입니다.

## 목차

1.  인앱 결제 전체 구조
2.  Google Play Billing 핵심 개념
3.  Gradle 의존성 및 Play Console 설정
4.  상품과 구독 모델 설계
5.  BillingClient 연결과 생명주기
6.  상품 정보 조회
7.  일회성 상품 구매 처리
8.  구독 구매 및 결제 옵션
9.  구매 결과와 acknowledge 처리
10. 구독 상태와 entitlement 관리
11. 구매 복원 및 재조회
12. 서버 검증과 Google Play Developer API
13. Real-time Developer Notifications
14. 구독 갱신·취소·유예·환불 처리
15. 오류 처리·테스트·보안·운영
16. 통합 아키텍처 및 체크리스트

------------------------------------------------------------------------

## 1. 인앱 결제 전체 구조

인앱 결제는 앱에서 구매 UI를 띄우는 것만으로 끝나지 않는다. 구매 토큰을
서버에서 검증하고, 사용자에게 제공할 권한(entitlement)을 서버에서
관리해야 한다.

``` text
Android App
  ├─ BillingClient 연결 / 상품 조회 / 구매 실행
  └─ Purchase + purchaseToken
           |
           v
Backend Server
  ├─ 사용자 인증 및 토큰 검증
  ├─ Google Play Developer API
  ├─ 구매 원장 및 entitlement 갱신
  └─ 앱에 이용 권한 응답
           ^
           |
Google Play → Pub/Sub → RTDN subscriber
```

핵심 원칙: - 앱에서 받은 구매 성공 결과만으로 프리미엄 권한을 확정하지
않는다. - `purchaseToken`은 서버로 전달해 Google Play 서버 API로
검증한다. - 상품 구매와 실제 이용 권한(entitlement)을 분리한다. - 앱
재설치, 기기 변경, 갱신·취소에도 서버 상태가 일관되게 유지되도록 한다. -
구매 토큰과 서비스 계정 키를 로그나 클라이언트에 노출하지 않는다.

## 2. Google Play Billing 핵심 개념

  개념               설명
  ------------------ -------------------------------------------
  Product            Play Console에 등록한 판매 상품
  One-time product   한 번 결제하는 상품
  Subscription       정기 결제 상품
  Base plan          구독 기간·갱신 방식·가격 구조
  Offer              무료 체험, 할인 등 혜택
  ProductDetails     앱에서 조회하는 상품 정보
  Purchase           구매 결과와 구매 토큰을 포함
  purchaseToken      구매를 식별하고 서버 검증에 사용하는 토큰
  Acknowledge        구매 확인 처리
  Entitlement        앱에서 허용할 기능·권한

`PurchaseState`: - `PENDING`: 결제 대기. 권한 제공 금지 - `PURCHASED`:
구매 완료. 서버 검증 진행 - `UNSPECIFIED_STATE`: 알 수 없는 상태

상품 ID가 같더라도 사용자별 구독 상태는 다를 수 있다. 상품 정보와 구독
entitlement를 같은 데이터로 취급하지 않는다.

## 3. Gradle 의존성 및 Play Console 설정

Billing Library 버전은 Play 정책과 API 변경에 영향을 받으므로 출시
시점의 공식 릴리스 노트에서 최신 요구 버전을 확인한다.

`gradle/libs.versions.toml`

``` toml
[versions]
billing = "8.3.0"

[libraries]
google-play-billing = { module = "com.android.billingclient:billing-ktx", version.ref = "billing" }
```

`app/build.gradle.kts`

``` kotlin
dependencies {
    implementation(libs.google.play.billing)
}
```

버전은 예시다. Play Console의 target 요구사항 및 프로젝트 호환성을
확인한다.

### Play Console 설정

1.  앱을 Play Console에 등록한다.
2.  일회성 상품 또는 구독 상품을 생성한다.
3.  상품 ID를 정의한다.
4.  구독은 Base plan과 필요한 Offer를 등록한다.
5.  가격, 지역, 판매 가능 여부를 설정한다.
6.  테스트 계정과 라이선스 테스터를 등록한다.
7.  내부 테스트 트랙 등에서 구매 흐름을 검증한다.

운영 중인 상품 ID를 임의로 변경하면 기존 구매와 entitlement 매핑이 꼬일
수 있다.

## 4. 상품과 구독 모델 설계

  항목        일회성 상품            구독
  ----------- ---------------------- ---------------------
  결제        한 번                  정기 결제
  권한        영구 또는 소비성       유효 기간 동안
  예          기능 영구 해제, 코인   월간·연간 프리미엄
  서버 관리   소유 및 소비 상태      갱신·만료·유예·취소

상품 ID 예시:

``` text
premium_lifetime
coin_pack_100
premium_monthly
premium_yearly
```

-   Base plan: 월간·연간 등 기본 계약
-   Offer: 무료 체험, 할인, 신규 사용자 혜택
-   Offer token: 선택한 Offer를 구매 요청에 전달하는 토큰

서버 entitlement 예시:

``` kotlin
data class Entitlement(
    val featureId: String,
    val isActive: Boolean,
    val expiresAt: Instant?,
    val sourceProductId: String?,
    val updatedAt: Instant
)
```

앱은 상품 ID 자체보다 서버가 계산한 entitlement를 기준으로 기능 접근을
허용한다.

## 5. BillingClient 연결과 생명주기

`BillingClient`는 Google Play Billing 서비스와 통신한다. 연결 상태를
관리하고 끊어졌을 때 재연결할 수 있어야 한다.

``` kotlin
class PlayBillingManager(
    context: Context,
    listener: PurchasesUpdatedListener
) {
    val billingClient = BillingClient.newBuilder(context)
        .setListener(listener)
        .enablePendingPurchases(
            PendingPurchasesParams.newBuilder()
                .enableOneTimeProducts()
                .build()
        )
        .enableAutoServiceReconnection()
        .build()
}
```

Billing Library 버전에 따라 `PendingPurchasesParams` 설정 API가 달라질
수 있다. 선불 요금제 등 추가 결제 유형을 지원한다면 해당 설정도
확인한다.

### 연결 시작

``` kotlin
fun startConnection(
    client: BillingClient,
    onReady: () -> Unit,
    onError: (BillingResult) -> Unit
) {
    client.startConnection(object : BillingClientStateListener {
        override fun onBillingSetupFinished(result: BillingResult) {
            if (result.responseCode == BillingClient.BillingResponseCode.OK) {
                onReady()
            } else {
                onError(result)
            }
        }

        override fun onBillingServiceDisconnected() {
            // 다음 작업 전 연결 상태 확인 및 재연결
        }
    })
}
```

BillingClient는 결제 기능 범위의 Repository 또는 manager가 소유한다. 앱
종료 또는 소유 객체 해제 시 `endConnection()`을 호출하고, 구매 리스너가
특정 화면 수명에 종속되지 않도록 한다.

## 6. 상품 정보 조회

### 일회성 상품 조회

``` kotlin
val product = QueryProductDetailsParams.Product.newBuilder()
    .setProductId("premium_lifetime")
    .setProductType(BillingClient.ProductType.INAPP)
    .build()

val params = QueryProductDetailsParams.newBuilder()
    .setProductList(listOf(product))
    .build()

billingClient.queryProductDetailsAsync(params) { result, queryResult ->
    if (result.responseCode == BillingClient.BillingResponseCode.OK) {
        val details = queryResult.productDetailsList
        // UI 모델로 변환
    }
}
```

### 구독 상품 조회

``` kotlin
val product = QueryProductDetailsParams.Product.newBuilder()
    .setProductId("premium_monthly")
    .setProductType(BillingClient.ProductType.SUBS)
    .build()
```

### 가격 및 Offer 표시

일회성 상품은 Play Billing이 반환한 formatted price를 사용한다.

``` kotlin
val priceText =
    productDetails.oneTimePurchaseOfferDetails?.formattedPrice
```

구독은 여러 pricing phase를 가질 수 있다.

``` kotlin
val offers = productDetails.subscriptionOfferDetails.orEmpty()
offers.forEach { offer ->
    val offerToken = offer.offerToken
    val phases = offer.pricingPhases.pricingPhaseList
}
```

무료 체험, 할인 기간, 정가 갱신 금액과 주기를 UI에서 구분해 표시한다.
가격 문자열을 앱에서 임의로 조합하지 않는다.

`ProductDetails`는 장기간 캐시해 재사용하지 않는 것이 좋다. 구매 직전에
최신 상품 정보를 조회하거나 유효한 조회 결과를 사용한다.

## 7. 일회성 상품 구매 처리

``` kotlin
fun launchOneTimePurchase(
    activity: Activity,
    billingClient: BillingClient,
    productDetails: ProductDetails
) {
    val productParams =
        BillingFlowParams.ProductDetailsParams.newBuilder()
            .setProductDetails(productDetails)
            .build()

    val params = BillingFlowParams.newBuilder()
        .setProductDetailsParamsList(listOf(productParams))
        .build()

    val result = billingClient.launchBillingFlow(activity, params)
    // responseCode를 확인해 구매 UI 실행 결과 처리
}
```

`launchBillingFlow()`는 Activity가 필요하다. Application Context나
백그라운드 서비스에서 결제 UI를 직접 실행하지 않는다.

### 구매 결과

``` kotlin
override fun onPurchasesUpdated(
    result: BillingResult,
    purchases: MutableList<Purchase>?
) {
    when (result.responseCode) {
        BillingClient.BillingResponseCode.OK ->
            purchases.orEmpty().forEach(::handlePurchase)

        BillingClient.BillingResponseCode.USER_CANCELED -> {
            // 사용자가 취소: 일반 오류와 구분
        }

        else -> {
            // 오류 상태 표시 및 안전한 재시도
        }
    }
}
```

## 8. 구독 구매 및 결제 옵션

구독 구매는 상품 상세 정보와 선택한 Base plan 또는 Offer token을
사용한다.

``` kotlin
fun launchSubscriptionPurchase(
    activity: Activity,
    billingClient: BillingClient,
    productDetails: ProductDetails,
    offerToken: String
) {
    val productParams =
        BillingFlowParams.ProductDetailsParams.newBuilder()
            .setProductDetails(productDetails)
            .setOfferToken(offerToken)
            .build()

    val params = BillingFlowParams.newBuilder()
        .setProductDetailsParamsList(listOf(productParams))
        .build()

    billingClient.launchBillingFlow(activity, params)
}
```

Offer 선택 시 확인: - 사용자가 선택한 Base plan이 맞는가? - 해당
사용자에게 반환된 Offer인가? - Offer token이 최신 ProductDetails에서
가져온 값인가? - 무료 체험 종료 후 정기 결제 금액과 주기를 표시했는가? -
할인 종료 후 갱신 가격을 표시했는가?

구독 업그레이드·다운그레이드는 기존 구매 토큰과 교체 모드 등 추가 정보가
필요하다. 신규 구매 흐름과 분리해 구현한다.

## 9. 구매 결과와 acknowledge 처리

``` text
Purchase callback
 ├─ PENDING → 결제 완료 대기, 권한 제공 금지
 └─ PURCHASED
      └─ purchaseToken 서버 전달
           └─ 서버 검증 성공
                ├─ entitlement 반영
                └─ acknowledge / consume
```

``` kotlin
fun handlePurchase(purchase: Purchase) {
    when (purchase.purchaseState) {
        Purchase.PurchaseState.PENDING -> {
            // 결제 완료 전 권한 제공 금지
        }
        Purchase.PurchaseState.PURCHASED -> {
            verifyPurchaseOnServer(purchase)
        }
        else -> {
            // 미확정 상태 처리
        }
    }
}
```

구매를 확인(acknowledge)하지 않으면 일정 시간 이후 자동 환불될 수 있다.
일반적으로 구매 완료 후 3일 이내에 acknowledge 또는 소비 처리가
필요하다.

-   비소비성 일회성 상품: 서버 검증 후 acknowledge
-   구독: 서버 검증 후 acknowledge
-   소비성 상품: 서버 지급 처리 후 consume

서버에서 검증과 entitlement 반영을 완료한 뒤 Developer API로 acknowledge
또는 consume하는 구조를 권장한다. 중복 지급 방지를 위해 토큰 단위 멱등
처리를 구현한다.

## 10. 구독 상태와 entitlement 관리

구독 상태는 단순한 Boolean으로 표현하기 어렵다.

  -----------------------------------------------------------------------
  상태                    의미                    일반적인 처리
  ----------------------- ----------------------- -----------------------
  Active                  정상 구독               이용 권한 제공

  Canceled                자동 갱신 취소, 만료    만료 시점까지 제공 가능
                          전일 수 있음            

  In grace period         결제 문제 유예 기간     정책에 따라 권한 유지

  On hold                 결제 보류               일반적으로 권한 중지

  Paused                  사용자가 일시중지       일시중지 기간 권한 중지

  Expired                 구독 만료               권한 중지

  Pending                 결제 대기               권한 제공 금지
  -----------------------------------------------------------------------

취소와 만료는 같은 의미가 아니다. 자동 갱신을 취소해도 현재 결제 기간이
끝나기 전까지 이용 권한이 남을 수 있다.

``` kotlin
data class UserEntitlement(
    val userId: String,
    val featureKey: String,
    val active: Boolean,
    val validUntil: Instant?,
    val sourceProductId: String?,
    val updatedAt: Instant
)
```

서버 데이터 예시:

``` text
users/{userId}/entitlements/{featureKey}
    active: true
    validUntil: 2027-01-30T00:00:00Z
    productId: premium_monthly
    source: google_play
    updatedAt: ...
```

클라이언트가 entitlement 문서를 직접 수정할 수 없도록 보안 규칙을
설정한다.

## 11. 구매 복원 및 재조회

앱 재설치, 새 기기 로그인, 구매 callback 누락에 대비해 기존 구매를
조회한다.

``` kotlin
val params = QueryPurchasesParams.newBuilder()
    .setProductType(BillingClient.ProductType.SUBS)
    .build()

billingClient.queryPurchasesAsync(params) { result, purchases ->
    if (result.responseCode == BillingClient.BillingResponseCode.OK) {
        purchases.forEach { purchase ->
            // 서버 검증 요청
        }
    }
}
```

일회성 상품은 `ProductType.INAPP`으로 별도 조회한다.

복원 처리 원칙: - 앱 시작 또는 계정 로그인 시 구매 재조회 - 조회된
토큰을 서버에 전달 - 이미 처리한 토큰이면 멱등하게 응답 - 소비성 상품은
소비 완료 여부와 잔액 원장을 서버에서 관리 - 구매가 조회되지 않았다고
즉시 entitlement를 삭제하지 않음 - 구독 만료는 서버 검증 결과를 기준으로
판단

Google Play 계정과 앱 자체 로그인 계정은 자동으로 같은 개념이 아니다.
구매를 어느 앱 계정에 연결할지 정책을 명확히 정한다.

## 12. 서버 검증과 Google Play Developer API

클라이언트에서 전달한 `purchaseToken`을 서버에서 검증한다. 앱에서 받은
구매 결과만 믿고 권한을 부여하면 위조·재전송·계정 연결 문제에 취약하다.

### 권장 검증 흐름

1.  앱이 `purchaseToken`, 상품 ID, 구매 유형을 서버에 전달한다.
2.  서버가 인증된 앱 사용자와 요청을 연결한다.
3.  서버가 Google Play Developer API를 호출한다.
4.  package name, product ID, 토큰 및 구매 상태를 검증한다.
5.  이미 처리된 토큰인지 확인한다.
6.  구매 원장과 entitlement를 트랜잭션으로 갱신한다.
7.  필요한 경우 acknowledge 또는 consume한다.
8.  앱에 entitlement 결과를 반환한다.

### API 선택

  -----------------------------------------------------------------------
  구매 유형                           Google API
  ----------------------------------- -----------------------------------
  일회성 상품                         `purchases.products.get` 또는 최신
                                      one-time product API

  구독                                `purchases.subscriptionsv2.get`

  acknowledge                         상품/구독별 acknowledge API

  consume                             `purchases.products.consume`
  -----------------------------------------------------------------------

신규 구현에서는 공식 문서에서 현재 권장 API와 endpoint를 확인한다.

### 검증 항목

-   package name이 운영 앱과 일치하는가?
-   상품 ID가 서버에서 허용한 상품인가?
-   purchaseToken이 유효한가?
-   구매 상태가 완료 상태인가?
-   구독 만료 시각과 취소·보류 상태는 무엇인가?
-   이미 다른 앱 계정에 연결된 토큰인가?
-   테스트 구매와 운영 구매를 구분했는가?

Google 서비스 계정 자격 증명을 앱에 포함하지 않는다. 서버에서 최소 권한
계정을 사용하고 토큰 원문을 일반 로그에 남기지 않는다.

## 13. Real-time Developer Notifications

RTDN은 Google Play 구독 및 구매 상태 변경을 서버에 알려주는 Pub/Sub 기반
알림이다.

``` text
Google Play
   → Google Cloud Pub/Sub
      → Backend subscriber
          ├─ notification type 확인
          ├─ purchaseToken 추출
          ├─ Developer API로 최신 상태 재조회
          └─ entitlement 갱신
```

RTDN 메시지 자체만으로 최종 권한을 결정하지 않는다. 알림을 받은 뒤
Developer API에서 최신 상태를 다시 조회한다.

처리 원칙: - 메시지 중복 수신을 고려한다. - 메시지 순서가 보장된다고
가정하지 않는다. - API 재조회 결과를 기준으로 상태를 갱신한다. - 처리
완료 전 Pub/Sub 메시지를 acknowledge하지 않도록 설계한다. - 실패 시
재시도와 dead-letter 정책을 고려한다.

대표 이벤트에는 구매·갱신, 취소, 유예 기간 진입, 결제 보류, 일시중지,
만료, 환불 등이 있다.

## 14. 구독 갱신·취소·유예·환불 처리

  시나리오      상태 변화                   앱 처리
  ------------- --------------------------- ----------------------------------
  정상 갱신     다음 결제 기간으로 연장     만료 시각 갱신
  사용자 취소   자동 갱신 해제              유효 기간까지 이용 허용 가능
  결제 실패     Grace period 또는 on hold   정책에 따라 권한 유지·중지
  일시중지      Paused                      일시중지 기간 권한 중지
  만료          Expired                     entitlement 비활성화
  환불·취소     구매 취소                   검증 후 권한 회수 또는 잔액 조정

취소 즉시 권한을 제거하면 안 된다. 현재 결제 기간의 만료 시각까지 권한이
유지될 수 있다.

환불 시에는 Developer API로 최신 상태를 확인하고 RTDN을 통해 변경 사실을
감지한다. 소비성 상품은 지급 원장과 사용 내역을 고려해 회수 정책을
적용한다.

앱은 구독 상태와 다음 결제 또는 만료 정보를 보여주고, 사용자가 구독 관리
화면으로 이동할 수 있는 진입점을 제공한다.

## 15. 오류 처리·테스트·보안·운영

  -----------------------------------------------------------------------
  응답 코드               의미                    대응
  ----------------------- ----------------------- -----------------------
  `OK`                    성공                    결과 처리

  `USER_CANCELED`         사용자 취소             일반 오류와 구분

  `SERVICE_UNAVAILABLE`   서비스 사용 불가        재시도 안내

  `BILLING_UNAVAILABLE`   결제 기능 사용 불가     Play Store·기기 상태
                                                  확인

  `ITEM_UNAVAILABLE`      상품 구매 불가          상품·지역·테스트 설정
                                                  확인

  `DEVELOPER_ERROR`       요청 구성 오류          파라미터 및 설정 점검

  `ITEM_ALREADY_OWNED`    이미 소유               기존 구매 조회

  `ITEM_NOT_OWNED`        소유하지 않음           구매 상태 재조회

  `NETWORK_ERROR`         네트워크 오류           안전한 재시도
  -----------------------------------------------------------------------

### 테스트 체크리스트

**구매** - \[ \] 상품 목록 조회 성공·실패 - \[ \] 가격 및 Offer 표시 -
\[ \] 구매 성공과 사용자 취소 - \[ \] 네트워크 단절 - \[ \] Pending 결제
후 완료 - \[ \] 이미 구매한 상품 재조회

**구독** - \[ \] 월간·연간 Base plan - \[ \] 무료 체험 및 할인 Offer -
\[ \] 갱신 - \[ \] 취소 후 만료 전 이용 - \[ \] 결제 실패와 유예 기간 -
\[ \] 일시중지 및 재개 - \[ \] 만료와 환불

**서버** - \[ \] 유효하지 않은 토큰 - \[ \] 다른 package name - \[ \]
중복 purchaseToken - \[ \] 다른 사용자 계정에 연결된 토큰 - \[ \] RTDN
중복·순서 변경 - \[ \] Google API 장애 및 재시도

운영 보안: - 구매 검증은 서버에서 수행한다. - entitlement 변경은 서버만
허용한다. - 구매 토큰을 로그에 원문으로 남기지 않는다. - 서비스 계정
키를 앱에 포함하지 않는다. - 구독 상태 변경 이력을 감사 가능한 형태로
저장한다.

## 16. 통합 아키텍처 및 체크리스트

``` text
Compose UI
   |
ViewModel
   |
BillingRepository
   ├─ BillingClient
   │   ├─ ProductDetails 조회
   │   ├─ launchBillingFlow
   │   └─ PurchasesUpdatedListener
   |
   └─ PurchaseVerificationRepository
          |
       Backend API
          ├─ 사용자 인증
          ├─ Google Play Developer API
          ├─ Purchase ledger
          ├─ Entitlement service
          └─ RTDN subscriber
```

### 서버 데이터 모델 예시

``` text
purchase_records
- id
- user_id
- package_name
- product_id
- purchase_token_hash
- purchase_state
- order_id
- purchased_at
- expires_at
- acknowledged
- verified_at

entitlements
- user_id
- feature_key
- active
- valid_until
- source_product_id
- updated_at
```

구매 토큰 원문을 저장해야 한다면 암호화·접근 통제·보존 기간을 적용한다.
중복 검증용으로 해시 또는 안전한 식별 키를 활용한다.

### 최종 체크리스트

**Play Console** - \[ \] 상품 ID를 확정하고 앱·서버에서 동일하게
사용한다. - \[ \] 구독 Base plan과 Offer를 설정했다. - \[ \]
국가·가격·판매 상태를 확인했다. - \[ \] 라이선스 테스터와 테스트 트랙을
준비했다.

**Android** - \[ \] BillingClient 연결과 재연결을 처리한다. - \[ \] 상품
정보를 조회하고 가격을 그대로 표시한다. - \[ \] 구독 Offer token을
전달한다. - \[ \] PENDING 상태에서 권한을 제공하지 않는다. - \[ \] 구매
callback과 기존 구매 조회를 처리한다. - \[ \] BillingClient 수명과
리스너를 관리한다.

**서버** - \[ \] purchaseToken을 서버에서 검증한다. - \[ \] package
name과 product ID를 확인한다. - \[ \] 중복 토큰과 계정 연결을
방지한다. - \[ \] acknowledge/consume을 적절히 처리한다. - \[ \]
entitlement를 서버에서 계산한다. - \[ \] RTDN을 연결하고 Developer API로
재검증한다. - \[ \] 갱신·취소·유예·보류·만료·환불을 처리한다.

**운영** - \[ \] 검증 실패 시 권한 부여 정책을 정했다. - \[ \] Google
API 장애와 Pub/Sub 재시도를 처리한다. - \[ \] 구독 관리 화면과 고객 문의
경로를 제공한다. - \[ \] 구매 토큰과 서비스 계정 키를 보호한다. - \[ \]
테스트 구매와 운영 구매를 구분한다.

------------------------------------------------------------------------

## 참고 자료

-   [Google Play Billing Library
    overview](https://developer.android.com/google/play/billing)
-   [Integrate the Google Play Billing
    Library](https://developer.android.com/google/play/billing/integrate)
-   [Subscriptions](https://developer.android.com/google/play/billing/subscriptions)
-   [Google Play Developer
    API](https://developers.google.com/android-publisher)
-   [Real-time Developer
    Notifications](https://developer.android.com/google/play/billing/rtdn-reference)
-   [Billing
    security](https://developer.android.com/google/play/billing/security)

> Billing Library 버전, Play Console 정책 및 Developer API는 변경될 수
> 있다. 배포 전 공식 문서에서 최신 Billing Library 요구사항, 구독 상태
> 정의, API endpoint 및 acknowledge 기한을 다시 확인한다.
