# AUDIT.md

## Pre-Refactor Audit: Hard Delete Analysis

### Overview

LedgerApp currently uses hard deletes for all major business entities. Records are permanently removed from the database, making recovery, auditing, and regulatory compliance impossible.

---

## Hard Delete Inventory

### 1. Users Route

**File:** routes/users.js

**Approximate Line:** DELETE endpoint (`router.delete('/:id')`)

**Table Affected:** users

**Query:**

```sql
DELETE FROM users WHERE id = $1;
```

**Data Lost:**

Permanently removes a user record including personal information such as name and email. Once deleted, there is no way to recover the user account or prove that the account ever existed.

**Risk:**

High. Financial systems often require user records to remain available for audits, investigations, and historical transaction tracing.

---

### 2. Accounts Route

**File:** routes/accounts.js

**Approximate Line:** DELETE endpoint (`router.delete('/:id')`)

**Table Affected:** accounts

**Query:**

```sql
DELETE FROM accounts WHERE id = $1;
```

**Data Lost:**

Permanently removes an account record including account type, balance, and ownership relationship to a user.

**Risk:**

High. Account records are financial entities and may be required for regulatory reviews, dispute resolution, and historical account reconstruction.

---

### 3. Transactions Route

**File:** routes/transactions.js

**Approximate Line:** DELETE endpoint (`router.delete('/:id')`)

**Table Affected:** transactions

**Query:**

```sql
DELETE FROM transactions WHERE id = $1;
```

**Data Lost:**

Permanently removes transaction history including amount, transaction type, description, and account relationship.

**Risk:**

Critical. Financial transaction records are often legally required to be retained for multiple years and may be required during audits, fraud investigations, tax reviews, or compliance checks.

---

## Tables Requiring Soft Delete

The following tables currently use hard deletion and require a soft delete implementation:

* users
* accounts
* transactions

Each table should receive:

```sql
deleted_at TIMESTAMPTZ DEFAULT NULL
```

---

## Exclusions

No exclusion candidates were identified.

LedgerApp currently contains only business-critical entities (users, accounts, transactions). All of them have audit and recovery value and should support soft deletion.

No session tables, cache tables, OTP tables, or temporary data tables were found in the audited codebase.

---

## Audit Conclusion

The application currently performs three hard deletes affecting all core business entities. Soft deletion should be implemented across users, accounts, and transactions to preserve auditability, enable recovery, and support future regulatory requirements.
