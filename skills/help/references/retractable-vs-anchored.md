# Retractable and anchored

Committing a decision is not the same as freezing it forever, and the difference is the part people usually get wrong in both directions.

## The two states after commitment

**Retractable** — the decision is committed, but nothing else in the world has leaned on it yet. No other decision cites it, nobody has declared that something outside the ledger cites it, no evidence has been attached to it, none of its open questions have been settled. In that window, a ledger admin or owner can withdraw the commitment: the record returns to draft, its public number may be taken by a later decision, and both the original commitment and its withdrawal stay permanently visible in the ledger's history.

**Anchored** — something now relies on it, so it can no longer be withdrawn. Changing course is a new decision, as it always is, rather than a rewrite of this one: either amending the part that no longer holds, leaving the rest in force, or superseding the whole thing.

Three of those dependencies the ledger sees for itself, because they happen inside it. The fourth it cannot: a decision quoted in a design document, an email or a ticket is relied upon just as heavily, and nothing about that reaches Memolok. So it is **declared** — whoever writes the citation says that they have, and the record stops being withdrawable from then on. The declaration records only that a citation exists and roughly what kind of place it lives in. It never records where, because a stored location goes stale the moment a file moves and then reads as authoritative.

There is no undoing a declaration, which is the point of making one. Nothing verifies it either — Memolok cannot see your files or your mail — so it is a commitment made in good faith, and it is worth exactly as much as the discipline behind it.

## Why it is called a transaction

In law and accounting, a transaction is a single dated entry recording a commitment made at a specific moment: at time *t*, we did this. Once later work depends on that line, it is never rewritten in place. If a posting was premature and nothing has yet depended on it, the books can retract it — but the journal still shows that it was posted and withdrawn.

Decisions are treated exactly that way. The commitment date is the posting date, the record is the entry, and the ledger history is the journal that cannot be quietly tidied. A decision recorded after the fact also carries the date it was actually made, earlier than its posting, as a journal entry's transaction date can precede the day it was posted.

Engineers will recognize the family resemblance to a database commit, with one addition: a governed withdrawal path that stays open only while nothing has taken a dependency.

## What this is not

It is not a versioning system, and retraction is not an undo button for embarrassment. Withdrawing a commitment is itself a recorded act with a stated reason. The point of allowing it at all is narrow: a posting made in error, before anyone relied on it, should not force the ceremony of a full superseding decision — but it should still leave a trail.

Nothing here softens the rule in the other direction. An anchored record is never patched to look better, and a retractable one is never silently rewritten. The choice is withdraw-on-the-record, amend, or supersede; it is never edit-in-place.

Amending a decision is a form of relying on it, so amending a decision anchors it. A decision worth amending is usually in effect already, and taking it back would no longer be an honest correction; one posted in error is taken back first.

Whether a specific record is still retractable is a fact the ledger computes rather than a judgment call. Read it before promising anyone that something can be taken back.

Memolok also counts how many times each decision has been anchored, and shows the count beside its status to anyone who may read the ledger's observed outcomes, so the decisions most relied on can be found first. The count is history, not state: it never goes down, so a decision whose only reliance was later withdrawn can read *anchored twice so far* and still be retractable. Whether it is anchored now is the retractable reading, never the count.

## Referring to a decision from outside

A committed decision is referred to by its number, such as `MDR-7`, and wherever a reader cannot tell which ledger is meant, by its address: `https://app.memolok.ai/m/<ledger>/MDR-7`. The address opens the decision for anyone who can read that ledger, once they sign in, and tells everyone else nothing — not even whether it exists.

Writing that reference into a document, a ticket, a commit, or the notes your agent keeps for later sessions is the reliance described above, so it is declared first, and the decision can then never be withdrawn. That is as it should be. Once a decision has had effects — built, acted on, relied on — withdrawing it is no longer an honest correction, so staying retractable protects nothing and only leaves its number free to be taken by another decision. Your agent asks you first only about a decision just committed that may still have been posted in error. It does not leave a decision unnamed, or describe it in words, to keep it withdrawable.

A draft has no number yet, only a handle such as `MDRh12`. Discussing a draft with your teammates by its handle, or sending them its link, is how deliberation works, and it is yours to judge. It is a working reference, though, never a citation: a document, a ticket or a commit meant to stand for the decision waits for the number, because a draft may never become one.

---

When they want to withdraw or replace a sealed decision: **`revise-decision`**.
