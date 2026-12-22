---
title: ACID, BASE, and the guarantee a write actually needs
date: 2026-12-22
summary: Relational databases promise all-or-nothing transactions. Distributed stores often promise availability and a later catch-up. The useful question is which of those a given operation can live with.
tags: [PostgreSQL, Databases]
---

The first time a wallet balance disagreed with itself, two writes had both been allowed to succeed. For a few seconds the system had two answers to the same question, and both of them looked locally reasonable.

That is the problem ACID was named for, and the problem BASE was named as a way of living with.

## What ACID actually buys you

A relational transaction is a contract with four clauses.

**Atomicity.** The work either all lands or none of it does. Debit one account, credit another: if the credit fails, the debit is undone. The user never sees half a transfer.

**Consistency.** After the transaction, the database still satisfies the rules you declared. Foreign keys still point at real rows. A unique constraint still means unique. A check constraint still holds. This is consistency as in "the data still makes sense", which is a different meaning from the consistency in CAP.

**Isolation.** Concurrent transactions stay out of each other's unfinished work. Postgres defaults to Read Committed, which is enough for many screens and too weak for some money movements. Serializable is the level that makes concurrent transactions behave as if they ran one after another. It is also the level that will abort a transaction and ask you to retry.

**Durability.** Once the database says committed, a crash leaves the write in place. That promise lives in the write-ahead log, and in the moment the log is flushed to disk.

```sql
BEGIN;
UPDATE wallets SET balance = balance - 5000 WHERE id = 11 AND balance >= 5000;
UPDATE wallets SET balance = balance + 5000 WHERE id = 27;
INSERT INTO ledger (from_wallet, to_wallet, amount) VALUES (11, 27, 5000);
COMMIT;
```

If any statement fails, `ROLLBACK` puts the world back. That is the whole point of putting money movement in one transaction.

> A transaction is the smallest unit of truth your database is willing to remember.

## Isolation is the clause people skip

Atomicity and durability are easy to nod at. Isolation is where production surprises live.

Two requests can read the same balance, both decide there is enough money, and both write. Each transaction is internally tidy. Together they overdraw the wallet. The fix is a lock, a constraint, or a stricter isolation level, chosen on purpose.

```sql
SELECT balance FROM wallets WHERE id = 11 FOR UPDATE;
```

`FOR UPDATE` makes the second request wait. Waiting is the cost of a single honest number.

## What BASE is willing to give up

BASE showed up as a description of systems that chose a different contract, mostly large distributed stores that had to keep answering when a node or a network link failed.

**Basically Available.** The system stays up. A read may return a slightly stale value, or a write may be accepted by one replica before the others have seen it. Refusing the request until every replica agrees is a kind of downtime some products cannot afford.

**Soft state.** The stored value can change without a new user write, because replicas are still catching up. Soft state is the window in which two readers can disagree.

**Eventually consistent.** If writes stop, the replicas converge. Eventually is a promise about the end of the story. It is silent about how long the middle lasts, and the middle is what users experience.

A social feed can live in that window. A like count that is one behind for a second is fine. A wallet balance that is one transfer behind becomes a support ticket.

## The choice is per operation

Most real systems use both. The ledger that moves money sits in Postgres and commits under ACID. The search index, the activity feed, and the cache of public listings can lag, and they should: making them wait for a global lock would make the product feel broken in a different way.

"We are eventually consistent" is an admission that some reads can be stale. It still leaves open which reads, for how long, and what the interface says while they are.

On the wallet screen, pending is a real state. The ledger can be ACID and the user can still be waiting on a bank. BASE does not describe that wait. The bank is a second system, and the honest UI is the one that says the outcome is not yet known.

> Name the guarantee on the write path. If you cannot say whether a reader is allowed to see yesterday's value, the design is unfinished.

## A short test

Before choosing a store, or a transaction boundary, three questions are enough:

- If this write is only half applied, who is harmed?
- If two readers disagree for five seconds, who is harmed?
- If the system refuses the write until every replica agrees, who is harmed?

Money, inventory, and unique bookings usually fail the first two. Feeds, analytics, and caches usually fail the third. That split is ACID and BASE in the form that matters: which promise you are willing to keep, and which delay you are willing to show.
