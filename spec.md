# Money Manager Spec (Local-First + SQLite Backend, Multi-Account)

## 1. Overview

A full specification for a **money management system** combining a **local-first frontend** and a **SQLite backend**. Supports multiple accounts, slots (each $10k base), pool logic, FIFO lot matching, calibration, and dated transactions.

---

## 2. Core Concepts

### Account

* You can manage **multiple accounts** (e.g., "Brokerage-A", "Brokerage-B").
* Each account has its **own slots, pool, transactions, and cycles**.
* Reports can aggregate per account or across all accounts.

### Users & Authentication (NEW)

* Users authenticate via **Google OAuth** **或** **邮箱注册**（支持**邮箱验证码/魔法链接**，可选**密码**）。
* 一个用户可拥有/加入多个 `account`（通过 `account_user` 关联），并有角色：`owner`、`admin`、`member`（用于权限控制）。
* 会话使用 **服务器侧 Session**（`sessions` 表），通过 **HttpOnly+Secure** Cookie 维持；支持可选 **Refresh** 机制。

**登录方式**

1. **Google 登录**：前端跳转到 `/auth/google`，完成 OAuth 后回调 `/auth/google/callback`，后端创建/绑定用户并写入 Session。
2. **邮箱注册/登录**：

   * **魔法链接/验证码**（默认）：提交邮箱 → 发送一次性 `token`（链接或 6 位码）→ `/auth/verify` 完成登录；无需密码。
   * **密码模式**（可选）：注册时设置密码（**Argon2id** 哈希存储），登录时邮箱+密码。

### Portfolio / Slots

* Per account, total capital is divided into fixed-size **slots** (default $10,000).
* Slots dynamically change status: **active**, **occupied**, **destroyed**, **pending_fund**.
* Each slot has an individual ledger of buys/sells; the **pool** redistributes capital.

### Pool

* A per-account global reserve.
* **Gain:** when a slot closes profitably, reset to $10k, move excess to pool.
* **Loss:** move remaining cash to pool and destroy the slot.
* When pool ≥ $10k:

  * Revive destroyed slots (oldest first).
  * If none remain, create new slots ($10k each) until pool < $10k.

### Slot Lifecycle

| Status             | Meaning                          |
| ------------------ | -------------------------------- |
| Active (Available) | Funded ($10k), no open positions |
| Occupied           | Has open positions               |
| Destroyed          | No funding, awaiting revival     |
| Pending Fund       | < $10k buffer, cannot buy yet    |

### Position

* Derived from transactions.
* Tracks open shares, invested capital, avg cost, unrealized P/L.

---------|----------|
| Active (Available) | Funded ($10k), no open positions |
| Occupied | Has open positions |
| Destroyed | No funding, awaiting revival |
| Pending Fund | < $10k buffer, cannot buy yet |

### Position

* Derived from transactions.
* Tracks open shares, invested capital, avg cost, unrealized P/L.

---

## 3. Calibration Logic

User can calibrate **at any time** by declaring the current **total cash balance (slots-only)**.

* **Cash balance (slots-only)** = sum of remaining cash in all *active* slots (available + occupied). Destroyed slots excluded.
* **Portfolio cash (slots + pool)** = slots-only cash + pool (for cross-checks).

### Command

```
calibrate cash <amount> [--mode slots-only|portfolio] [--allow-partial-slot]
```

### Algorithm

1. Recompute remaining cash per slot.
2. Calculate total slots cash `S_slots` and difference `delta = target - S_slots`.
3. If `|delta| ≤ 0.05` → done.
4. If `delta > 0`:

   * Top up available slots up to $10k from pool.
   * Revive destroyed slots using $10k each from pool.
   * If allowed, create a **buffer slot** (<$10k, pending_fund) to match exactly.
5. If `delta < 0`:

   * Drain buffer first.
   * Defund available slots (10k each → pool).
   * If still unmatched due to occupied slots, warn user.
6. Verify and confirm slots-only cash matches target.

---

## 4. Transactions

Each transaction is scoped to an **account**.

```
{
  id, account, slot, type, symbol,
  shares, price, fee, tax,
  executed_at,   // date-time
  trade_date,    // YYYY-MM-DD optional (defaults from executed_at)
  note
}
```

### Types

* BUY
* SELL
* DIVIDEND
* FEE
* ADJUSTMENT

### Derived Fields

* `gross = shares * price`
* `net_cashflow` =

  * BUY → -(gross + fee + tax)
  * SELL → +(gross - fee - tax)
  * DIVIDEND → +gross

### Example Inputs

```
account use Brokerage-A
buy AAA 130 shares price 156.66 cash 20365.80 on 2025-10-21
sell AAA 130 shares price 100 cash 13000 on 2025-11-04
```

---

## 5. Slot Assignment (BUY)

Allocate buys across available slots sequentially.

Example:

```
BUY AAA 130 @156.66 cash 20365.80
```

Allocation:

* M1 → 63 shares ($9,869.58)
* M2 → 63 shares ($9,869.58)
* M3 → 4 shares ($626.64)
  → 3 occupied slots (M1, M2, M3)

---

## 6. FIFO SELL Logic

FIFO across all lots of the same symbol, earliest first across slots.

Example:

```
SELL AAA 130 @100 cash 13000
```

| Slot                           | Shares | Proceeds | Cost     | P/L       |
| ------------------------------ | ------ | -------- | -------- | --------- |
| M1                             | 63     | 6,300    | 9,869.58 | -3,569.58 |
| M2                             | 63     | 6,300    | 9,869.58 | -3,569.58 |
| M3                             | 4      | 400      | 626.64   | -226.64   |
| Total realized P/L = -7,365.80 |        |          |          |           |

---

## 7. Slot Closure & Pool Update

When a slot has no open positions:

| Condition | Action                                  |
| --------- | --------------------------------------- |
| Gain > 0  | Reset to $10k; gain → Pool; slot active |
| Loss ≤ 0  | Remaining → Pool; slot destroyed        |

Example:

* M1: $6,430.42 → destroyed → Pool +6,430.42
* M2: same
* M3: $9,773.36 → destroyed → Pool +9,773.36
  → Pool +22,634.20 → Revive M1, M2 → Pool 2,634.20

---

## 8. Command Grammar (CLI)

| Command                                                                           | Description           |                           |               |
| --------------------------------------------------------------------------------- | --------------------- | ------------------------- | ------------- |
| `account add <name>`                                                              | Create a new account  |                           |               |
| `account use <name>`                                                              | Switch account        |                           |               |
| `account list`                                                                    | Show all accounts     |                           |               |
| `calibrate cash <amount>`                                                         | Calibrate slot cash   |                           |               |
| `buy <symbol> <shares> price <x> cash <y> [on <YYYY-MM-DD>]`                      | Add BUY               |                           |               |
| `sell <symbol> <shares> price <x> cash <y> [on <YYYY-MM-DD>]`                     | Add SELL              |                           |               |
| `status [--account <name>                                                         | --all]`               | Show pool + slots summary |               |
| `history [--account <name>] [symbol <sym>] [slot <M#>] [from <date>] [to <date>]` | Transaction history   |                           |               |
| `export json                                                                      | csv [--account <name> | --all]`                   | Export ledger |
| `import json [--merge                                                             | --replace]`           | Import ledger             |               |

---

## 9. SQLite Database Schema

````sql
PRAGMA foreign_keys = ON;

-- Users & Auth
CREATE TABLE user (
  id INTEGER PRIMARY KEY,
  email TEXT UNIQUE,
  email_verified_at TEXT,
  password_hash TEXT,               -- only if password mode enabled (Argon2id)
  display_name TEXT,
  created_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE oauth_account (
  id INTEGER PRIMARY KEY,
  user_id INTEGER NOT NULL REFERENCES user(id) ON DELETE CASCADE,
  provider TEXT NOT NULL,           -- 'google'
  provider_user_id TEXT NOT NULL,
  created_at TEXT DEFAULT (datetime('now')),
  UNIQUE(provider, provider_user_id)
);

CREATE TABLE email_token (
  id INTEGER PRIMARY KEY,
  user_id INTEGER REFERENCES user(id) ON DELETE CASCADE,
  email TEXT NOT NULL,
  token TEXT NOT NULL,              -- one-time code or opaque token
  purpose TEXT NOT NULL,            -- 'verify'|'login'|'reset'
  expires_at TEXT NOT NULL,
  consumed_at TEXT,
  created_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE session (
  id TEXT PRIMARY KEY,              -- opaque random id (nanoid/uuid)
  user_id INTEGER NOT NULL REFERENCES user(id) ON DELETE CASCADE,
  created_at TEXT DEFAULT (datetime('now')),
  expires_at TEXT,
  last_seen_at TEXT
);

-- Accounts & membership
CREATE TABLE account (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  owner_user_id INTEGER REFERENCES user(id) ON DELETE SET NULL,
  created_at TEXT DEFAULT (datetime('now')),
  UNIQUE(name)
);

CREATE TABLE account_user (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  user_id INTEGER NOT NULL REFERENCES user(id) ON DELETE CASCADE,
  role TEXT NOT NULL DEFAULT 'member',  -- owner|admin|member
  created_at TEXT DEFAULT (datetime('now')),
  UNIQUE(account_id, user_id)
);

-- Portfolio config per account
CREATE TABLE portfolio (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  slot_unit NUMERIC DEFAULT 10000.0,
  cost_method TEXT DEFAULT 'FIFO',
  created_at TEXT DEFAULT (datetime('now'))
);

-- Slots
CREATE TABLE slot (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  name TEXT NOT NULL,               -- 'M1', 'M2', ...
  status TEXT NOT NULL,             -- active|destroyed|pending_fund
  created_at TEXT DEFAULT (datetime('now')),
  UNIQUE(account_id, name)
);

-- Transactions
CREATE TABLE txn (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  slot_id INTEGER REFERENCES slot(id) ON DELETE SET NULL,
  symbol TEXT,
  type TEXT NOT NULL,               -- BUY|SELL|DIVIDEND|FEE|ADJUSTMENT
  shares NUMERIC,
  price NUMERIC,
  fee NUMERIC DEFAULT 0,
  tax NUMERIC DEFAULT 0,
  gross_amount NUMERIC,
  net_cashflow NUMERIC NOT NULL,
  executed_at TEXT NOT NULL,        -- datetime
  trade_date TEXT,                  -- YYYY-MM-DD
  note TEXT
);

-- Lots (from BUY)
CREATE TABLE lot (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  slot_id INTEGER NOT NULL REFERENCES slot(id) ON DELETE CASCADE,
  symbol TEXT NOT NULL,
  buy_txn_id INTEGER NOT NULL REFERENCES txn(id) ON DELETE CASCADE,
  qty_original NUMERIC NOT NULL,
  qty_open NUMERIC NOT NULL,
  cost_per_share NUMERIC NOT NULL
);

-- Lot matches (created on SELL)
CREATE TABLE lot_match (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  sell_txn_id INTEGER NOT NULL REFERENCES txn(id) ON DELETE CASCADE,
  lot_id INTEGER NOT NULL REFERENCES lot(id) ON DELETE CASCADE,
  qty_matched NUMERIC NOT NULL,
  buy_cost_per_share NUMERIC NOT NULL,
  sell_price NUMERIC NOT NULL,
  realized_pnl NUMERIC NOT NULL
);

-- Pool movements audit
CREATE TABLE pool_ledger (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  type TEXT NOT NULL,               -- CYCLE_GAIN|CYCLE_LOSS_MOVED|REVIVE_SLOT|ADD_SLOT|CALIB_TOPUP|CALIB_DEFUND|ADJUST
  amount NUMERIC NOT NULL,
  meta TEXT,
  created_at TEXT DEFAULT (datetime('now'))
);

-- Indices
CREATE INDEX idx_session_user ON session(user_id);
CREATE INDEX idx_acc_user ON account_user(account_id, user_id);
CREATE INDEX idx_txn_acc_time ON txn(account_id, executed_at);
CREATE INDEX idx_lot_open ON lot(account_id, symbol, qty_open);
CREATE INDEX idx_match_sell ON lot_match(sell_txn_id);
CREATE INDEX idx_slot_status ON slot(account_id, status);
```sql
PRAGMA foreign_keys = ON;

CREATE TABLE account (
  id INTEGER PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,
  created_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE portfolio (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  slot_unit NUMERIC DEFAULT 10000.0,
  cost_method TEXT DEFAULT 'FIFO',
  created_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE slot (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  status TEXT NOT NULL,
  created_at TEXT DEFAULT (datetime('now')),
  UNIQUE(account_id, name)
);

CREATE TABLE txn (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  slot_id INTEGER REFERENCES slot(id) ON DELETE SET NULL,
  symbol TEXT,
  type TEXT NOT NULL,
  shares NUMERIC,
  price NUMERIC,
  fee NUMERIC DEFAULT 0,
  tax NUMERIC DEFAULT 0,
  gross_amount NUMERIC,
  net_cashflow NUMERIC NOT NULL,
  executed_at TEXT NOT NULL,
  trade_date TEXT,
  note TEXT
);

CREATE TABLE lot (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  slot_id INTEGER NOT NULL REFERENCES slot(id) ON DELETE CASCADE,
  symbol TEXT NOT NULL,
  buy_txn_id INTEGER NOT NULL REFERENCES txn(id) ON DELETE CASCADE,
  qty_original NUMERIC NOT NULL,
  qty_open NUMERIC NOT NULL,
  cost_per_share NUMERIC NOT NULL
);

CREATE TABLE lot_match (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  sell_txn_id INTEGER NOT NULL REFERENCES txn(id) ON DELETE CASCADE,
  lot_id INTEGER NOT NULL REFERENCES lot(id) ON DELETE CASCADE,
  qty_matched NUMERIC NOT NULL,
  buy_cost_per_share NUMERIC NOT NULL,
  sell_price NUMERIC NOT NULL,
  realized_pnl NUMERIC NOT NULL
);

CREATE TABLE pool_ledger (
  id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES account(id) ON DELETE CASCADE,
  type TEXT NOT NULL,
  amount NUMERIC NOT NULL,
  meta TEXT,
  created_at TEXT DEFAULT (datetime('now'))
);
````

---

## 10. API Design (FastAPI)

### Auth endpoints

| Endpoint                | Method | Description                                               |
| ----------------------- | ------ | --------------------------------------------------------- |
| `/auth/google`          | GET    | Start Google OAuth (redirect)                             |
| `/auth/google/callback` | GET    | OAuth callback; create/bind user; set session cookie      |
| `/auth/email/start`     | POST   | { email } → issue magic link / code; insert `email_token` |
| `/auth/email/verify`    | POST   | { email, token } → verify & login; create session         |
| `/auth/email/signup`    | POST   | { email, password? } → create user (if password mode)     |
| `/auth/login`           | POST   | { email, password } → login (if password mode)            |
| `/auth/logout`          | POST   | invalidate current session                                |
| `/me`                   | GET    | return current user profile & memberships                 |

> Sessions via HttpOnly+Secure cookie (`sid`), with server-side `session` record. CSRF tokens for state‑changing requests (double-submit cookie or header).

### App endpoints (auth required)

| Endpoint                      | Method | Description                               |
| ----------------------------- | ------ | ----------------------------------------- |
| `/accounts`                   | GET    | List accounts current user can access     |
| `/accounts`                   | POST   | Create account (user becomes owner)       |
| `/accounts/{id}/summary`      | GET    | Pool, slot counts, realized P/L           |
| `/accounts/{id}/calibrate`    | POST   | Calibrate slot cash                       |
| `/accounts/{id}/buy`          | POST   | Create BUY (auto-assign slots)            |
| `/accounts/{id}/sell`         | POST   | Create SELL (FIFO)                        |
| `/accounts/{id}/slots`        | GET    | Slots list (available/occupied/destroyed) |
| `/accounts/{id}/transactions` | GET    | History with realized P/L for SELL        |
| `/accounts/{id}/pool`         | GET    | Pool ledger & balance                     |

**Authorization rules**

* `owner`/`admin`: full write; `member`: write trades, read all; only `owner` may delete account.
* All endpoints filter by `account_id` ∧ membership in `account_user`.

-----------|---------|-------------|
| `/accounts` | GET | List all accounts |
| `/accounts` | POST | Create new account |
| `/accounts/{id}/summary` | GET | Pool, slot counts, total P/L |
| `/accounts/{id}/calibrate` | POST | Calibrate slot cash |
| `/accounts/{id}/buy` | POST | Create BUY transaction |
| `/accounts/{id}/sell` | POST | Create SELL transaction (FIFO) |
| `/accounts/{id}/slots` | GET | Slot list (available/occupied/destroyed) |
| `/accounts/{id}/transactions` | GET | Filtered transaction history |
| `/accounts/{id}/pool` | GET | Pool ledger & balance |

---

## 11. Persistence & Backup

* All accounts share one SQLite database file.
* Each account’s data (slots, pool, txns, lots) isolated by `account_id`.
* Frontend may cache commands offline and sync later.
* Export/import per account or global (JSON, CSV).

---

## 12. Implementation Notes

* FastAPI + SQLAlchemy (2.0) 或 SQLModel；Money 使用 `decimal.Decimal`；SQLite `NUMERIC` 存储为文本避免精度丢失。
* 打开 `PRAGMA journal_mode=WAL; PRAGMA foreign_keys=ON;`。
* 所有写操作包裹在事务中（买/卖/结算/校准均为单事务）。
* **密码模式**：使用 **Argon2id**（推荐 libsodium/argon2-cffi）。密码永不明文存储。
* **魔法链接/验证码**：`email_token` 带过期时间，单次使用；链接携带单向 Token（包含 `state` 防重放）。
* **Session**：HttpOnly+Secure Cookie + SameSite=Lax；定期滚动更新 `expires_at`；支持 `last_seen_at` 追踪。
* **CSRF**：对非幂等请求校验 CSRF（Header `X-CSRF-Token` + 同名 Cookie）。
* **OAuth**：state 参数防 CSRF；校验 `aud/iss`；将 Google `sub` 绑定到 `oauth_account`。
* 大型计算（汇总报表）可在后端执行，前端保持轻；或继续在前端 Worker 计算，再与后端核对。

---

## 13. Future Extensions

* Dividends & fees integration.
* Real-time market prices for unrealized P/L.
* Multi-currency support.
* Cloud sync (Supabase or REST proxy).
* Graphical dashboards & reports.
