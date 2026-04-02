# Netgold — Coin-Based Paid Video Call App Blueprint

A production-ready blueprint for building a **dating + live interaction** app where users buy coins and spend them on paid 1:1 video calls.

---

## 1) Product Scope (MVP → Scale)

### Core MVP user flows
1. **User onboarding with mobile OTP**
   - Sign up/login via phone number.
   - Age gate + profile setup + preferences.
2. **Wallet / coin economy**
   - Buy coin packs through App Store / Play Store in-app purchases.
   - See balance and transaction history.
3. **Discovery**
   - Swipe/list cards with profile + online status + call rate.
4. **Paid video call**
   - Caller starts session with available callee.
   - Metered billing by second/minute from caller wallet.
   - Low balance warning, auto-end on insufficient coins.
5. **Safety and trust**
   - Report/block users, moderation queue, abuse controls.
6. **Admin operations**
   - Fraud checks, user management, disputes, payouts reporting.

### Post-MVP
- Matchmaking algorithms, recommendations, ranking.
- Creator tiers, dynamic pricing, subscriptions.
- Referral system and promo coins.
- AI moderation and real-time content safety scoring.

---

## 2) Recommended Tech Stack

### Mobile frontend
- **React Native (Expo or bare)** with TypeScript.
- State/query: **Zustand + TanStack Query**.
- Realtime: WebSocket/Socket.IO client.
- Video SDK: **Agora** / **Twilio Video** / **Vonage**.

### Backend
- **NestJS (TypeScript)** or **FastAPI (Python)**.
- API style: REST for core + WebSocket for presence/call lifecycle.
- Background jobs: **BullMQ + Redis** (or Celery + Redis).

### Data & infra
- **PostgreSQL** (primary relational DB).
- **Redis** (presence, rate limits, short-lived session state).
- **Object storage** (S3/GCS) for media.
- **Kafka/RabbitMQ** (optional at scale for event streaming).

### Auth / OTP
- OTP provider: **Twilio Verify** / **MessageBird** / **Firebase Auth Phone**.
- JWT access + refresh tokens.
- Device fingerprint + optional risk scoring.

### Payments
- Mobile IAP: **Apple StoreKit** + **Google Play Billing** (mandatory for digital goods in most regions).
- Server-side receipt validation + ledger updates.

### Deployment
- Dockerized services on **Kubernetes** or ECS.
- CI/CD: GitHub Actions.
- Observability: OpenTelemetry + Prometheus + Grafana + Sentry.

---

## 3) High-Level Architecture

```text
Mobile App
  ├─ REST API Gateway (Auth, Profiles, Wallet, Discovery)
  ├─ Realtime Gateway (Presence, Call signaling, Meter events)
  ├─ Video Provider (Agora/Twilio)
  ├─ Payment Validation Service (App Store / Play receipts)
  ├─ Wallet & Ledger Service (double-entry)
  ├─ Call Billing Service (start/stop/meter/settlement)
  ├─ Moderation Service (reports, blocks, risk)
  ├─ Notification Service (FCM/APNs)
  └─ Admin Console API

State Stores:
  - PostgreSQL (source of truth)
  - Redis (ephemeral realtime state)
  - S3/GCS (assets)
```

---

## 4) Domain Model (Database)

Use PostgreSQL with strict constraints + transactional integrity.

### Core tables
- `users`
  - `id`, `phone_e164` (unique), `status`, `is_banned`, `created_at`
- `user_profiles`
  - `user_id` (PK/FK), `display_name`, `dob`, `bio`, `gender`, `country`, `avatar_url`
- `auth_sessions`
  - refresh/session tracking, device metadata, revocation.
- `otp_challenges`
  - phone, provider challenge id, expiry, attempt counters.

### Wallet & ledger (critical)
- `wallets`
  - `id`, `user_id` (unique), `coin_balance`, `updated_at`
- `ledger_accounts`
  - user wallet account, platform revenue account, promo liability account.
- `ledger_entries`
  - immutable double-entry records: `tx_id`, `account_id`, `debit`, `credit`, `currency`, metadata.
- `coin_packages`
  - SKU mapping to app stores.
- `purchase_receipts`
  - raw receipt/token, validation status, store transaction id (unique).

### Calls & billing
- `call_sessions`
  - `id`, `caller_id`, `callee_id`, `status`, `started_at`, `ended_at`, `provider_room_id`
- `call_rates`
  - per-user pricing rules: coin/min, effective window.
- `call_meter_ticks`
  - periodic usage snapshots for auditability.
- `call_settlements`
  - final computed charge, platform fee, creator earning, references to ledger tx.

### Social + safety
- `matches` / `likes`
- `reports`
- `blocks`
- `moderation_actions`
- `kyc_records` (if payouts required)

### Auditing
- `audit_logs` for privileged actions.

---

## 5) OTP Authentication Flow (Mobile)

1. User enters phone number.
2. Backend creates `otp_challenges` record + calls provider send OTP.
3. User submits code.
4. Backend verifies with provider and local rate limits.
5. On success:
   - upsert user,
   - issue access token (short TTL) + refresh token (rotating),
   - record session/device.
6. Enforce anti-abuse:
   - IP/phone/device throttles,
   - OTP attempt caps,
   - temporary lockouts.

Security details:
- Never trust client OTP status.
- Hash sensitive tokens in DB.
- Bind refresh tokens to device/session.

---

## 6) Coin Economy & Billing Logic

### Purchase flow
1. Client completes IAP purchase.
2. Client sends receipt/token to backend.
3. Backend validates with Apple/Google.
4. Idempotency check on store transaction id.
5. On valid receipt:
   - Create immutable ledger tx (platform liability increases, user coin asset increases).
   - Update wallet balance from ledger-derived transaction (or atomically cached field).

### Paid call flow
1. Caller requests call to callee.
2. Pre-flight checks:
   - both users active/not blocked,
   - caller has minimum reserve,
   - callee available.
3. Call starts.
4. Meter job every N seconds:
   - calculate incremental cost,
   - reserve/deduct coins transactionally,
   - emit low-balance event.
5. End call:
   - settle final amount,
   - split revenue: creator earning + platform fee,
   - post final ledger entries.

### Non-negotiables
- **Double-entry ledger only** for money-like balance.
- Idempotent handlers for receipts and call lifecycle events.
- Reconciliation jobs between provider usage logs and internal billing.

---

## 7) API Surface (Example)

### Auth
- `POST /v1/auth/otp/request`
- `POST /v1/auth/otp/verify`
- `POST /v1/auth/refresh`
- `POST /v1/auth/logout`

### Profiles & discovery
- `GET /v1/me`
- `PATCH /v1/me/profile`
- `GET /v1/discovery/feed`
- `POST /v1/social/like`
- `POST /v1/social/block`

### Wallet / purchases
- `GET /v1/wallet`
- `GET /v1/wallet/transactions`
- `GET /v1/coins/packages`
- `POST /v1/purchases/validate`

### Calls
- `POST /v1/calls/request`
- `POST /v1/calls/{id}/accept`
- `POST /v1/calls/{id}/reject`
- `POST /v1/calls/{id}/end`
- `GET /v1/calls/{id}`

### Safety
- `POST /v1/reports`

### Admin (RBAC protected)
- `GET /v1/admin/users`
- `POST /v1/admin/moderation/actions`
- `GET /v1/admin/finance/reconciliation`

---

## 8) Realtime Events (WebSocket)

- `presence:update`
- `call:incoming`
- `call:accepted`
- `call:rejected`
- `call:meter_tick`
- `wallet:low_balance`
- `call:ended`

Use signed auth at socket connect; validate room access server-side.

---

## 9) Fraud, Safety, Compliance

- Phone/device/IP reputation scoring.
- Velocity checks (rapid account creation, purchase spikes, repeated chargebacks).
- Geo anomalies and emulator detection.
- Reporting + trust & safety dashboards.
- Content moderation pipeline (manual + ML-assisted).
- Data privacy and retention policies (GDPR/CCPA aware if applicable).
- Age verification and adult-content policy compliance per region/store rules.

---

## 10) DevOps & Reliability

- SLO targets for API latency and call setup success.
- Blue/green or canary deployments.
- Circuit breakers around payment and OTP providers.
- Backpressure and queue retries with DLQ.
- Disaster recovery:
  - PITR backups for Postgres,
  - infra as code,
  - recovery runbooks.

---

## 11) Suggested Monorepo Layout

```text
/apps
  /mobile
  /admin-web
/services
  /api-gateway
  /realtime-gateway
  /wallet-service
  /billing-service
  /payment-service
  /moderation-service
/packages
  /shared-types
  /eslint-config
  /tsconfig
/infrastructure
  /terraform
  /k8s
/docs
  /adr
  /api
```

---

## 12) 12-Week Execution Plan

### Phase 1 (Weeks 1–2): Foundations
- Repo, CI/CD, environments.
- Auth OTP + session management.
- Profile service + basic discovery.

### Phase 2 (Weeks 3–5): Wallet + Purchases
- Ledger implementation.
- IAP receipt validation service.
- Wallet UI + transaction history.

### Phase 3 (Weeks 6–8): Calls + Metering
- Video provider integration.
- Call signaling + lifecycle state machine.
- Meter billing + settlement.

### Phase 4 (Weeks 9–10): Safety + Admin
- Report/block systems.
- Admin dashboards for moderation + finance.

### Phase 5 (Weeks 11–12): Hardening + Launch
- Load tests, chaos tests, reconciliation.
- Security review, store compliance checks.
- Beta rollout and KPI monitoring.

---

## 13) Launch KPIs

- OTP verification success rate.
- Purchase conversion rate.
- Call connect success rate.
- Avg paid minutes/user/day.
- Billing discrepancy rate (should trend to ~0).
- Report rate and moderation SLA.
- Day 1/7/30 retention.

---

## 14) Immediate Next Steps

1. Pick video provider (Agora/Twilio) based on target geographies and cost.
2. Finalize coin pricing, platform fee, creator payout model.
3. Implement wallet ledger first before call billing.
4. Build end-to-end happy path:
   - OTP login → buy coins → place call → metered deduction → settlement.
5. Add reconciliation and fraud checks before scaling paid traffic.

If you want, the next step can be a **starter implementation** (NestJS + Postgres schema + React Native screens + call/billing state machine skeleton).
