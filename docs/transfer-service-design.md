# Wallet Transfer Service Design

## Problem

We are building a wallet-to-wallet transfer service that must be safe, consistent, and reliable under real-world conditions.

It should handle:

- Concurrent requests safely
- Duplicate requests (idempotency)
- Atomic money transfers
- Correct ledger tracking (double-entry system)
- Failure recovery without inconsistencies

---

## API

### POST /transfers

Used to transfer money between two wallets.

Request:

```json
{
  "idempotencyKey": "abc123",
  "fromWalletId": 1,
  "toWalletId": 2,
  "amount": 100
}
```

Response: 

```json
{
  "transferId": 1,
  "status": "PROCESSED"
}
```

---
# Transfer States

PENDING

PROCESSED

FAILED

Valid transitions ->

PENDING → PROCESSED

PENDING → FAILED

---

# Database Tables

1. wallets -> stores wallet balances

2. transfers -> stores transfer records

3. ledger_entries -> stores debit/credit transactions

4. idempotency_records -> prevents duplicate processing

---

# Balance Handling

Wallet balance is stored in the wallets table.

All balance updates and ledger writes happen inside a single database transaction to ensure consistency.

---

# Idempotency 

Use idempotency_records table.

Duplicate requests:

1. lookup idempotency key
2. if found return original response
3. otherwise process transfer

Unique constraint on idempotency_key prevents duplicate execution.

---

# Concurrency Control

Use:

SELECT ... FOR UPDATE

to lock wallets.

Lock wallets in deterministic order to avoid deadlocks.

---

# Transaction Flow

Single transaction:

1. Create transfer (PENDING)
2. Lock both wallets
3. Validate sufficient balance
4. Debit source wallet
5. Credit destination wallet
6. Insert debit ledger entry
7. Insert credit ledger entry
8. Mark transfer PROCESSED
9. Store idempotency record

If anything fails, the entire transaction is rolled back.

---

# Failure scenarios

Insufficient balance

→ FAILED

Database error

→ Rollback

Duplicate requests

→ Return original response

Network retries

→ Safe because of idempotency key

---

# Testing Strategy

We should validate :

- successful transfer
- insufficient balance
- duplicate requests
- idempotency
- ledger correctness
- concurrent transfers
- no double spending