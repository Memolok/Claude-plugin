---
name: review-almanac
description: >-
  Find which of a Memolok ledger's world facts do not hold, and which decisions still rest on a premise that changed or was never true, without the ledger catching up. Use when the user asks whether the premises on a ledger are still true, wants its almanac audited, or reports a change in the world and asks what it affects on the ledger. A changed premise leaves no mark on the decisions resting on it, so looking those decisions up shows nothing wrong. One fact to admit, correct or update, with nothing asked about what rests on it → `manage-almanac`; what was decided, or how it turned out → `review-ledger`; the decision to change is already known → `revise-decision`.
argument-hint: "[topic | what changed]"
---

# /memolok:review-almanac — Has the world moved under our decisions?

Checks the premises a ledger reasons from against the world as it is, then follows the ones that fail to the decisions resting on them.

## Usage

```
/memolok:review-almanac [topic or what changed]
```

Examples:

- `/memolok:review-almanac`
- `/memolok:review-almanac everything we assume about suppliers`
- `/memolok:review-almanac the lease now ends in March, what does that affect?`

## Step 0 — Load the method

Load the **`memolok-method`** skill for the lifecycle vocabulary, the reading invariant and Rule F, which governs how entries are named back to the user.

## What counts as a finding

**A decision resting on a premise that changed or was never true, where the ledger has not caught up.** Not a false fact, nor an old one.

A ledger is expected to hold facts that stopped being true. A decision that rested on one, and was amended or superseded because it changed, is the ledger working.

**No link or status settles whether the ledger caught up.** Never filter records by them:

- `amendedBy` says something in the record changed, not that *this* did. The amendment may concern another clause entirely.
- `Superseded` says a later record took over. That record may carry the stale premise forward.
- No link at all does not mean nobody noticed. A later record or a recorded outcome may have dealt with it and never been joined to it.

Each only says what to read next.

## Workflow

One ledger at a time. Not settled which → ask the user.

### 1. Establish the scope

**The user named a change** → it is your one failed premise. Search the almanac for it first, both for the facts it overturns and for those that foresaw it: one may date it, contradict it, already be corrected or updated (step 2), or name the decisions waiting for it. A fact that already tells the change may name what it updates. Take the user's word for it, say where the ledger differs, ask since when if nothing says, and take those facts to step 4.

**The user named a topic, or the whole almanac** → `discover_world_facts(mdlGuid, limit: 1)`, with the topic as `query` if there is one, states how many facts there are. Past a few dozen, tell the user the size and agree the scope before starting, and how many subagents may work at once. **Then set up somewhere to keep the findings, before the first check** (*Large reviews*).

### 2. Judge each fact

Ledger reads are delegated — the **reading invariant** in **`memolok-method`**. Read inline instead and the pages land in the practitioner's own context, where they cannot be taken back out. That covers the sweeps, here and in step 4; the shortlist they return you read yourself, in step 5. The scout reads the ledger only: checking a fact against the world is yours, or a general subagent's.

Judge the admitted claim, whole, from `get_world_fact`. A heading or summary is Memolok's wording, and can say something the claim does not.

| Verdict | When | What it means for a decision |
| --- | --- | --- |
| **Holds** | You checked, or it cannot have changed; say which | Nothing |
| **True as a record** | It says when, or of which version, it was observed: *"on 3 May the supplier quoted $40"* | Nothing by itself. Note it if its subject has moved: a decision may lean on the old state |
| **No longer true** | A claim about how things *are* that was right and has changed | Possible **decision decay** |
| **Wrong when admitted** | It was never so | **Polluted premise** |
| **Partly** | Some clauses hold and some do not | Quote the clause that fails; only what leaned on *it* is affected |
| **Not established** | You could not check | Say what you tried. Never write it as *holds* |

- **Age is not evidence.** A dated observation stays true for ever.
- **Keep changed and wrong apart.** They call for different repairs, and *wrong when admitted* says somebody erred: it needs evidence from that time.
- **Your own knowledge is not evidence.** Every failed verdict carries something another person can check again: a page and the date read, a document, a measurement. First look for the reading under which the fact is still right.
- **Ask whether it was already corrected**: `discover_world_facts(mdlGuid, correctsFact: "<id>")`, then `discover_observed_outcomes` the same way if that finds none. A corrected or updated fact stays in scope: a record that cited it still does, and the correction itself has to hold.
- **Ask for its later states**: `updatesFact: "<id>"` on both tools, whatever the first answers, then theirs in turn. **Finding none proves nothing**: many changes were never linked, so search its subject as well, and note two facts that should be linked.
- **Some only the user can settle**: budgets, intentions, who has access to what. Collect them as questions.

### 3. Recheck what failed

Have every failed verdict derived a second time from its source before following it anywhere, by a subagent that did not reach it where there is one. A wrong one costs a hunt through every decision citing it.

### 4. Find the decisions resting on it

Three ways in, and a citation is only the first:

- **Waiting for it.** A record may name the event that should reopen it: *until we have a second supplier*, *revisit once we pass fifty staff*. It can sit anywhere: a Verdict, an expected outcome, an open question, an argument against a losing alternative. **These are the strongest findings there are**, because the decision itself asked to be looked at. Ask of every change you confirm: *did any record say it was waiting for this?*
- **Uncited.** Records often rest on a premise in their own words.
- **Cited.** For each failed fact, `discover_MDRs(mdlGuid, hasContext: "<id>")` lists the sealed records citing it, and `get_taken_up_by(mdlGuid, motivatedBy: "<id>")` the analyses that took it up, with the records they produced. An empty answer means nobody *cited* it, not that nothing rests on it.

**The first two are found by search, which reaches a record's whole text.** Terms are ORed, so a sentence matches most of the ledger. Use one to three rare words, read the first good hit, then search again in *its* vocabulary: records that share a condition tend to share its wording. Start with a small `limit` and read the total: in the hundreds, change the word, not the page. A hyphenated word matches on either half. Search for the fact's id too: prose names facts that no link joins.

Read every status. A **Rejected** record, or an alternative turned down for a reason that has lapsed, is a door closed on grounds no longer there. The lookups leave out staged records: look through `discover_MDRs(status: "Deliberating")` for those, and report them separately, since they can still be corrected.

A lookup says who names the fact. That the decision is affected is your reading: never say the ledger flagged it.

### 5. Ask whether the ledger caught up

Read each record on the shortlist with `get_MDR_details`: **what did it use the premise for?** Then look for this change, by name rather than by subject, in five places:

1. Every record in its `amendedBy` and `supersededBy`, and theirs in turn, until one deals with the change or none is left.
2. Later records on the subject that carry no link, and those that depend on it (`discover_MDRs(dependsOn: "MDR-7")`). One that reaffirms the decision without mentioning the change has not caught up.
3. Its observed outcomes.
4. Matters.
5. The almanac: a later fact may say outright which decision it reopens.

| | When | Report as |
| --- | --- | --- |
| **Asked to be reopened** | The event it named has happened, and no decision, linked or not, answers it. Unclear whether it has → ask the user | **Leads the report**, even where its reasons still hold and even where somebody noticed |
| **Reasoning gone** | No decision deals with it, and the Verdict or the argument that carried it leaned on what failed | **A finding** |
| **Detail gone** | No decision deals with it, and the choice stands on its other arguments | Minor. Name the argument that carries it |
| **Caught up, not linked** | A later record deals with it, or answers a question it left open, and does not say so | Minor: a reader of the old record is misled |
| **Caught up** | A linked record deals with it | Not a finding |
| **Not affected** | The record used the fact for a part that still holds | Leave out |

An outcome, matter or fact that names the change does not make a finding smaller: somebody noticed and nobody has decided. Say so and link it.

A record sealed *after* the change, on the old fact, is a finding too.

**Then compare with what is done**, where you can see it. A Verdict nobody follows, with nothing on the ledger saying so, is a decision taken in practice and never recorded. Report it whichever turns out right.

### 6. Verify, then report

**Present no finding whose record you have not read yourself**, along with whatever is said not to have caught up. A subagent's account is a lead. Mark anything else as unverified.

Lead with the decisions, not the facts:

> **[MDR-7](https://app.memolok.ai/m/<mdlGuid>/MDR-7) keeps a single supplier, and asked to be looked at again by now.** It accepted the risk "until a second one is certified". One was, in May. [MDR-12](https://app.memolok.ai/m/<mdlGuid>/MDR-12) amended it in June, on delivery dates only, and does not mention it.
>
> Does the single supplier still stand?

Each finding says what was decided and why, what changed and when, what you read that did not deal with it, **what has made it matter less since**, and the question the user now faces. The question is theirs: a reason that has gone does not make the choice wrong, and confirming it on new grounds is as good an answer as changing it. Records that one answer would settle are one finding.

Then, briefly: decisions taken in practice and never recorded, missing links, facts worth correcting, questions only they can answer, and **your coverage**: what you read whole, which searches and how much of their results you saw, and what you could not check.

### 7. Offer the next move

Nothing but working notes is written until the user chooses, one finding at a time.

- Change the decision, or confirm it on new grounds → **`revise-decision`**
- An expected outcome has visibly failed and nobody recorded it → **`record-outcome`** first
- Practice moved on without a record → **`record-decision`**
- Not now → **`save-matter`**, so that it is waiting rather than lost
- The fact itself → **`manage-almanac`**: a correction where it was wrong when admitted, an update where the world changed, or the missing link between two facts already admitted

**Do not offer a new fact for every one that drifted**, only where somebody would reason from it again.

## Large reviews

**Expect many findings, about unrelated things, arriving out of order.** Kept in the conversation they scatter, and some are lost:

- **Write every finding down when it is found**, in one place, in one form, grouped by topic. Use temporary files if you have them. Scratchpads on the ledger are the last resort, small and one per topic.
- **Split the work by topic, not by date.** Whoever checks one corner of the world sees the facts there that contradict each other.

## References

| File | Load when |
| --- | --- |
| `references/large-reviews.md` | Before the first check of any review past a few dozen facts, or that uses subagents — two subagents writing to one file erase each other without an error |
