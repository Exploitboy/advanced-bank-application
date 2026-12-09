# ApexBank — Advanced Banking Transaction Backend

A production-grade banking transaction backend built with **Node.js**, **TypeScript**, **Fastify**, **Zod**, **Prisma ORM**, and **MongoDB**.

## Core Capabilities

- **Double-Entry Ledger (`BigInt` / Int64 minor units):** Every deposit, withdrawal, transfer, scheduled transfer, and reversal generates balanced `DEBIT` and `CREDIT` ledger entries inside a single MongoDB multi-document ACID transaction with zero floating-point math.
- **Optimistic CAS & Write-Conflict Retry:** Atomic conditional `updateMany` checks on `version`, `status`, and `balance >= debit` paired with automatic bounded retry on MongoDB `WriteConflict` (`P2034`) prevent overdrafts and lost updates under parallel transfers.
- **Idempotency Keys:** Financial mutation routes require `Idempotency-Key` headers, storing canonical request hashes and cached responses to safely handle network retries (`409 Conflict` on payload mismatch or concurrent in-flight requests).
- **Authentication, RBAC & Step-Up MFA:**
  - `argon2` password hashing + JWT access tokens + DB-backed rotating refresh tokens with **token reuse detection** (revokes the entire token family).
  - Role-Based Access Control (`CUSTOMER`, `TELLER`, `ADMIN`, `AUDITOR`).
  - Encrypted TOTP MFA (`AES-256-GCM` at rest) with step-up verification (`X-MFA-Code`) for high-value withdrawals and transfers.
- **Velocity & Account Controls:** Daily UTC transfer limit enforcement, account freezing/closing (`ACTIVE` / `FROZEN` / `CLOSED`), and offsetting transaction reversals.
- **Scheduled & Recurring Transfers:** `ONCE`, `DAILY`, `WEEKLY`, and `MONTHLY` schedules executed by a background worker using optimistic claiming.
- **Signed Webhooks:** `HMAC-SHA256` signed event deliveries (`X-Bank-Signature: t=...,v1=...`) with exponential backoff retries and dead-letter tracking.
- **Immutable Audit Logs:** Append-only audit trail across authentication, MFA, account status changes, and financial transactions.
- **OpenAPI 3.1 Docs:** Interactive Swagger UI served at `/docs`.

---

## Quick Start with MongoDB

### 1. Ensure MongoDB is Running as a Replica Set
Prisma requires a MongoDB **Replica Set** (or MongoDB Atlas) for multi-document ACID transactions (`$transaction`).

For a **local Windows MongoDB installation**, configure a single-node replica set (`rs0`):
1. In your `mongod.cfg` (typically `C:\Program Files\MongoDB\Server\<version>\bin\mongod.cfg`), add:
   ```yaml
   replication:
     replSetName: "rs0"
   ```
2. Restart the MongoDB Windows service (`Restart-Service MongoDB`).
3. Initialize the replica set once in `mongosh`:
   ```javascript
   rs.initiate()
   ```

*(Alternatively, `docker compose up -d` starts MongoDB 7 with `rs0` preconfigured.)*

### 2. Environment Configuration
```powershell
Copy-Item .env.example .env
```
Set `DATABASE_URL` in `.env` (default local replica set):
```env
DATABASE_URL="mongodb://localhost:27017/banking_db?replicaSet=rs0"
```

### 3. Install, Push Schema & Seed
```powershell
npm install
npx prisma generate
npm run prisma:push
npm run prisma:seed
```

Seeded accounts:
- **Admin:** `admin@bank.local` / `BankAdmin@2026!`
- **Auditor:** `auditor@bank.local` / `BankAdmin@2026!`
- **Customer 1:** `alice@example.com` / `Customer@2026!` (Account `1000000001`)
- **Customer 2:** `bob@example.com` / `Customer@2026!` (Account `1000000002`)

### 4. Run the Server
```powershell
npm run dev
```
- API base URL: `http://localhost:3000`
- Swagger UI: `http://localhost:3000/docs`
- Health / Readiness: `GET /health`, `GET /ready`

---

## API Endpoints Overview

| Module | Method & Path | Description |
| :--- | :--- | :--- |
| **Auth** | `POST /api/v1/auth/register` | Register a customer account |
| | `POST /api/v1/auth/login` | Login (supports `mfaCode`) |
| | `POST /api/v1/auth/refresh` | Rotate refresh token |
| | `POST /api/v1/auth/logout` | Revoke refresh token family |
| | `POST /api/v1/auth/mfa/setup` | Generate TOTP secret & URI |
| | `POST /api/v1/auth/mfa/verify` | Enable TOTP MFA |
| **Accounts** | `POST /api/v1/accounts` | Open CHECKING or SAVINGS account |
| | `GET /api/v1/accounts` | List accounts |
| | `GET /api/v1/accounts/:accountId/statement` | Paginated ledger statement & reconciliation |
| | `PATCH /api/v1/accounts/:accountId/status` | Freeze/unfreeze/close account (`ADMIN`/`TELLER`) |
| **Transactions** | `POST /api/v1/transactions/deposit` | Deposit (`Idempotency-Key` required) |
| | `POST /api/v1/transactions/withdraw` | Withdraw (`Idempotency-Key`, `X-MFA-Code` above threshold) |
| | `POST /api/v1/transactions/transfer` | Atomic P2P transfer (`Idempotency-Key`, `X-MFA-Code` above threshold) |
| | `POST /api/v1/transactions/:transactionId/reverse` | Reverse posted transaction (`ADMIN`/`TELLER`) |
| | `GET /api/v1/transactions` | List transactions |
| **Schedules** | `POST /api/v1/schedules` | Create scheduled/recurring transfer |
| | `GET /api/v1/schedules` | List scheduled transfers |
| | `PATCH /api/v1/schedules/:scheduleId/status` | Pause, resume, or cancel schedule |
| **Webhooks** | `POST /api/v1/webhooks` | Register webhook endpoint |
| | `GET /api/v1/webhooks/:webhookId/deliveries` | Inspect webhook delivery attempts |
| **Audit** | `GET /api/v1/audit` | Query immutable audit logs (`ADMIN`/`AUDITOR`) |

---

## Testing

```powershell
# Run unit & HTTP schema/validation tests (no database required)
npm test

# Run full MongoDB integration & parallel concurrency tests
$env:RUN_INTEGRATION_TESTS="true"; npm test
```
