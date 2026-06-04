# TRADEOFFS.md

## Soft Delete Design Analysis

### Why Soft Delete Was Chosen

LedgerApp manages financial records where historical data has long-term business and compliance value.

Instead of permanently removing records, deleted records are marked using:

```sql
deleted_at TIMESTAMPTZ DEFAULT NULL
```

This allows records to be hidden from normal application usage while remaining available for recovery and auditing.

---

# 1. When Soft Delete Is The Right Call

## Scenario A: User Account Recovery

A user accidentally deletes an account and later requests restoration.

With hard delete:

* Data is permanently lost.
* Recovery is impossible.

With soft delete:

```sql
UPDATE users
SET deleted_at = NULL
WHERE id = $1;
```

The account can be restored immediately.

---

## Scenario B: Financial Transaction Audits

A customer disputes a transaction that was previously deleted from the interface.

With hard delete:

* Evidence no longer exists.

With soft delete:

```sql
SELECT *
FROM transactions
WHERE account_id = $1;
```

Historical transaction records remain available for investigation and audit purposes.

---

# 2. When Hard Delete Is Still Appropriate

Soft delete is not appropriate for every type of data.

Examples include:

### Temporary Session Records

Session tokens have no long-term audit value and should be permanently removed after expiration.

### One-Time Authentication Codes

OTP records should be permanently deleted once expired for security reasons.

### GDPR Right To Erasure Requests

If regulations require complete removal of personally identifiable information, hard deletion may be necessary to satisfy legal requirements.

LedgerApp currently does not contain these table types, but future implementations should evaluate them separately.

---

# 3. Compliance Scenario

## Regulatory Audit Request

A financial regulator requests all historical transactions associated with a customer account during the previous 36 months.

With hard deletion:

* Deleted transactions cannot be produced.
* Audit evidence is incomplete.
* The company may face compliance penalties.

With soft deletion:

```sql
SELECT *
FROM transactions
WHERE account_id = $1;
```

or

```sql
SELECT *
FROM transactions
WHERE deleted_at IS NOT NULL;
```

The system can provide complete historical records including deleted transactions.

This satisfies audit requirements while preserving a complete evidence trail.

---

# Storage And Performance Analysis

## How Table Size Changes

Assume:

* 10,000 active transaction records
* 1,000 records deleted each month

After 12 months:

```text
10,000 active
+ 12,000 deleted
= 22,000 total rows
```

After 24 months:

```text
10,000 active
+ 24,000 deleted
= 34,000 total rows
```

The table continuously grows because deleted records remain stored.

---

## Performance Problem

Without a partial index, PostgreSQL must scan both active and deleted records.

Example:

```sql
SELECT *
FROM transactions
WHERE deleted_at IS NULL;
```

As deleted records accumulate, query performance degrades.

---

## Partial Index Solution

```sql
CREATE INDEX idx_transactions_active
ON transactions(id)
WHERE deleted_at IS NULL;
```

Similar indexes should be created for:

```sql
idx_users_active
idx_accounts_active
idx_transactions_active
```

The index only contains active records, reducing scan size and improving query performance.

---

## When Performance Becomes A Concern

For a small application with fewer than 10,000 rows, impact is minimal.

Performance concerns become noticeable when tables exceed approximately:

* 100,000+ rows without indexing
* 500,000+ rows with significant deleted-record accumulation

At that point, full scans become increasingly expensive and partial indexes become essential.

---

# Final Decision

Soft delete was selected for users, accounts, and transactions because LedgerApp manages business-critical financial records.

The ability to recover deleted data, preserve audit trails, and satisfy regulatory requirements outweighs the additional storage and query complexity introduced by soft deletion.
