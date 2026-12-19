---
name: commit-decision
description: >-
  Seal a Memolok decision record as Accepted or Rejected. Use when the record is already written to the ledger and not yet sealed, and the user says to make it final: "lock it in", "accept this", "reject that path", "seal it", "we're going with that", etc. Not on the ledger yet → `record-decision`; already sealed → `revise-decision`.
argument-hint: "[accept | reject] <record>"
---

# /memolok:commit-decision — Seal at t₀

Takes a staged record across t₀. The server records when it sealed, assigns the ledger number, and seals the body as the record of what was decided and why, so a later change of course is a new record rather than an edit. When the decision was made is the sealing moment unless you state an earlier one.

## Usage

```
/memolok:commit-decision [accept | reject] <which record>
```

Examples:

- `/memolok:commit-decision accept the caching decision`
- `/memolok:commit-decision lock in MDR for the storage layout`
- `/memolok:commit-decision reject the microservices migration`
- `/memolok:commit-decision` — when the record just drafted is the obvious subject

## Step 0 — Load the method

Load the **`memolok-method`** skill and its `facilitation.md` reference. Rule C governs this entire skill: t₀ is a separate, explicit ceremony, never bundled into a recap.

## Non-negotiables

- Never invent `mdlGuid`, `mdrHandle`, or `mdrNumber` — the server mints them
- All prose is `{ "markdown": "...", "lang": "en" }`
- **Commit only when the user asked to, in their own words** — never because your draft reads firm
- Say "captured" only after the write succeeded
- Cite `MDR-{n}` once admitted (in the form **`memolok-citations`** gives for where it is written), `MDRh{handle}` or a head Claim paraphrase while staged (only in chat and in session notes nobody commits or sends); never a bare handle (Rule F)
- Open questions do **not** block commit (Rule D)
- The ledger's stated purpose bears on **nothing** here — never raise a mismatch with it before a seal

## The one precondition that matters

The user must have **explicitly** asked to seal. "Accept this", "lock it in", "reject that path", "yes commit it".

These are **not** commitment:

- Agreeing to a draft, or reviewing it — that endorses accuracy, not commitment
- A Verdict you drafted that sounds decisive
- The record looking complete
- The user saying "sounds good" about your summary

If you are not certain, ask plainly: *"do you want this sealed on the ledger now, or left editable?"* Sealing is not reversible in place, so the cost of asking is far lower than the cost of guessing.

## Workflow

### 1. Read the record

```
get_MDR_details(mdlGuid, mdr)
```

The whole record, because the gates and the ceremony both need what it argued and expected, not only what it decided. Confirm it is still staged. If `mdrNumber` is already set, it was sealed previously — route to **`revise-decision`** instead.

### 2. Check the gates for the target

The gates are the method's lifecycle table. Anything missing gets patched **before** the ceremony, via `update_MDR`, reviewed as `get_guidance`'s Drafts paragraph says — see the `record-decision` skill. Do not start a ceremony you will have to interrupt.

Open questions are never a gate. If the user wants to clear one first, that is their call, but do not propose it.

### 3. Run the ceremony

A separate turn, before the transition. Brief, warm, and specific — not formalism.

State what is being committed, name what seals, and ask once:

> **Ready to seal this on the ledger.**
>
> You're committing to **a single drive plus a scheduled off-device backup** for the FLAC library, and I'll record you as the one who decided. The moment I commit, the record seals — Verdict, alternatives, expected outcomes and open questions stay on the ledger as written, the reasons behind this course. Changing it later is a new decision that amends or replaces this one.
>
> **Still open by design:** backup destination and schedule. That travels with the record and can be settled by a later decision.
>
> Shall I commit this as **Accepted**?

Then wait for an explicit yes.

Naming the open questions here is deliberate: it shows they are intended, so the user is not surprised to find them on the sealed record later.

So is naming who decided: said aloud, a wrong decider gets corrected before it is recorded. Who that is, with a user present or in an unattended run, is *Who held each role* in the method's `facilitation.md`.

**When it was decided** is stated or asked only for a record written after the fact, re-admission of an unchanged choice included: the rule is the same section of `facilitation.md`, the worked ask is in `references/ceremony.md`, and re-admission's case is `uncommit-and-readmit.md` in `revise-decision`. On a live seal, state no moment.

Ceremony variants — rejection, one-shot mint, terse mode: `references/ceremony.md`.

### 4. Transition

Unless the record already names the right decider, set it first, Rejected included:

```json
{ "mdlGuid": "<mdlGuid>", "mdr": "MDRh1", "patch": { "decidedBy": "<iri from whoami>" } }
```

Then the transition:

```json
{ "mdlGuid": "<mdlGuid>", "mdr": "MDRh1", "status": "Accepted" }
```

A moment stated for a record written after the fact goes on the transition, never in the `decidedBy` patch, as a date or a date-time with seconds and an offset:

```json
{ "mdlGuid": "<mdlGuid>", "mdr": "MDRh1", "status": "Accepted", "decidedAt": "2026-10-28" }
```

Payloads and the formal-governance `Proposed` step: `references/transition-payloads.md`.

### 5. Verify and mark it

The transition's reply carries `status`, `decidedAt`, `sealedAt`, `mdrNumber` and `retractable`: confirm them there, with no further read. A stated date comes back as sent; a date-time comes back in UTC, so compare it with what you sent, or with `sealedAt`, as instants, never as text. Then one positive beat, citing the number the record now has:

> **[MDR-7](https://app.memolok.ai/m/<mdlGuid>/MDR-7) is Accepted** — sealed just now. That's on the ledger.

Then carry on with whatever the user was doing. Do not offer to end the session.

## Rejection is a real outcome

Offer **Rejected** as readily as Accept, and in more situations than an exhausted deliberation — the `memolok-method` skill carries the full set. A Rejected record carries no `amends`, `supersedes` or `settlesOpenQuestion`: nothing it says is in force, so it changes, retires and settles nothing.

## After t₀

**The record receives a number at t₀ (in addition to its handle).** If anything outside the ledger is going to cite it — code, documentation, a commit message, a message to somebody, notes kept for later sessions — this is the moment that becomes possible, and the citation has to be anchored before it is written. Work built against the record already acts on it, so anchoring is what should follow; ask the user first only if the record might still be withdrawn as a recording mistake, since an anchored record can never be uncommitted. The **`memolok-citations`** skill carries the order and the form.

## Tips

- One-shot mint at `Accepted` or `Rejected` through `create_MDR` triggers the same seal, so it fits only a draft reviewed before the write. Reviewed after the write, the record is written at **Deliberating** for review and sealed by `transition_MDR_status` on the user's word afterwards. Run the ceremony first either way — the shortcut is in the tool call, not in the conversation.
- If the transition is refused, the message names the missing gate. Patch it and return to step 3 — unless it names your permissions, which no patch fixes, or says the change was only partly made, which only repeating the identical call completes. The repeat may also leave out `decidedAt`; the moment the first call stored stands.
- The `eo-…` ids you chose come back from `get_MDR_details` and `get_MDR_learning_delta`; a later wake needs them.

## References

| File | Load when |
| --- | --- |
| `references/ceremony.md` | Before sealing anything but a routine Accept, or a record written after the fact, whose date ask is there — a rejection ceremony reads differently, and the terse variant still has one part that must never be dropped |
| `references/transition-payloads.md` | A gate error needs decoding — the message names the missing field, and the fix is rarely the one the wording first suggests |
