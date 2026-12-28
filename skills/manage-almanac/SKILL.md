---
name: manage-almanac
description: >-
  Admit, look up, correct or update the world facts a Memolok ledger reasons from: things that are true independently of this ledger's decisions. In a project that keeps a Memolok ledger, load before you research or measure something, yourself or through a subagent: the almanac may already hold the answer. If not, what you learn that holds independently of this ledger's decisions and that a choice could be reasoned from, negative findings expressly included, belongs there once you learn it, whatever you learned it for: a finding left in a chat reply or a record's prose is found by no later session. Also use this skill when the user states an independent premise rather than a choice ("legal requires seven-year retention" in a ledger that didn't decide the retention policy), says that a previously admitted fact was wrong or has changed since, or wants to cite a fact, in a decision or elsewhere; in any text beyond a decision's own links, also see `memolok-citations`. A fact already admitted that calls for a decision → `record-decision`.
argument-hint: "<the fact>"
---

# /memolok:manage-almanac — The world almanac

Admits premises to the ledger's almanac, where any decision, analysis or text can cite them. World facts are minted independently of any decision, so correcting or updating one never means editing a sealed record.

## Usage

```
/memolok:manage-almanac <the fact>
```

Examples:

- `/memolok:manage-almanac legal requires seven-year retention on customer records`
- `/memolok:manage-almanac the hardware budget for this project is $10k`
- `/memolok:manage-almanac nobody on the team writes Rust`
- `/memolok:manage-almanac what facts is this ledger working from?`

## Step 0 — Load the method

Load the **`memolok-method`** skill for the almanac's role and the prose format.

## Non-negotiables

- Never invent `mdlGuid` or `worldFactId` — the server mints them
- All prose is `{ "markdown": "...", "lang": "en" }`
- `hasContext` can only be patched while a record is **staged** — it freezes at t₀
- A record may never cite **its own** observed outcome as context
- `correctsFact` is for facts that were **wrong when admitted**, `updatesFact` for facts that were **right, and the world has changed since**; never one for the other
- Say "captured" only after the write succeeded

## What belongs here

A world fact is a claim about the world that is true whether or not anyone decides anything about it.

| It is a world fact | It is not |
| --- | --- |
| *"The hardware budget is $10k"* | *"We'll spend $8k on drives"* — a decision |
| *"Legal requires seven-year retention"* | *"We should add archival storage"* — a Verdict with no Need |
| *"Nobody on the team writes Rust"* | *"Rust is too risky for us"* — a deliberation fact |
| *"The vendor's SLA is 99.5%"* | *"The vendor is unreliable"* — a judgement, unless someone observed it |
| *"The vendor publishes its version at `/openapi.json`"* | *"Our service publishes its version at `/openapi.json`"* — a consequence of our own decision |
| *"The vendor's API reference, read 2026-11-01, documents no bulk export"* | *"Bulk export can't be done"* — a judgement that outruns the search |

| | *"Here's their whole pricing page"* — source material: a **scratchpad**, via `manage-notes` |

Four tests:
1. Could anyone reason a choice from it, now or later?
2. Would this still be true if the decision it relates to had never come up?
3. Would it stop if this ledger decided to stop doing it?
4. Is the user asserting it, or just keeping it?

What fails the first, however true and well checked, is detail: a fact that only explains why one piece of code is written as it is goes in that code's comment or its commit message, beside what it explains. *Could* is the test, not *does*: a premise no decision has used yet still passes, and so does a negative a choice would turn on. A symptom is bait — **`save-matter`** or **`record-decision`**. Material nobody is asserting is a note; if it later turns out to matter, admit it *then*, freshly worded. What fails the third is a consequence of this ledger's own decisions, however well verified: name the admitted record in the prose, put the observation in the reasoning, or record it as an outcome if it is one. Another team's decision passes.

## Workflow

### 1. Establish the ledger

The `mdlGuid` in play, else `.memolok/mdl.yml`, else `get_MDLs`. Facts are ledger-scoped, so a fact admitted in one ledger is invisible in another.

### 2. Check what is already there

```
discover_world_facts(mdlGuid, query: "<the terms your fact would name>")
```

**This step is a judgement, and the read is built for it.** `discover_world_facts` answers as prose carrying each fact's summary and the terms it names, so you can tell a near-duplicate from a neighbour without opening every candidate. Search reaches the derived summary and subjects as well as the admitted claim, so a fact can match a term nobody typed into it — which is exactly what finds the duplicate you were about to create.

Avoid admitting a near-duplicate. **Look also for an earlier state of the same thing**, among the observed outcomes too (`discover_observed_outcomes`): an entry that says something else about it may be one yours corrects or updates, and step 4 says which.

### 3. Admit the fact

```json
{
  "mdlGuid": "<mdlGuid>",
  "claimDescription": {
    "markdown": "Customer records must be retained for seven years under the retention policy legal issued in 2026-03.",
    "lang": "en"
  }
}
```

Write it so it is checkable later. *"The budget is tight"* is not a premise anything can be reasoned from; *"the hardware budget is $10k"* is. A finding of your own: show the user its words before admitting it; facts are immutable.

**Offer a finding that passes the tests in *What belongs here* when you learn it**, in a review of its own: admission waits on the user's yes to its words, never on the question it answered or a decision it argues for, which can be put off or dropped. A finding that something does not exist is a fact too, and the likeliest to be searched for again: say what was searched. A subagent's finding is yours to offer; when you send one to research, ask it to report what it established apart from what it recommends, each with its source, marking what it did not check. Admit only what was checked.

**Say who wrote it and who observed it.** `authoredBy` is whoever wrote the claim's words, you when you drafted them; `observedBy` is whoever observed what it states. *"Mary told me the budget went up to $50k"* is your words, Mary's observation and the user's admission. Name Mary as the tool catalogue's `admit_world_fact` says, and leave a role out rather than guess.

For a fact that rests on a public page, state the durable property, link the page, give the date you read it, and say the contents are deliberately not restated: *"account-free contact routes are published at `<url>`, read 2026-11-01; the routes themselves are deliberately not restated"*. A copy of the page needs a successor fact every time the page changes, because a fact has no edit path. Exception: a fact whose subject is a measurement, or a quote from something impermanent.

### 4. Correct, update, or simply admit

This distinction is the one that matters here. Ask what the earlier entry was **when it was admitted**:

| The earlier entry | What to do |
| --- | --- |
| Was **wrong** — misread the policy, bad figure | New fact with `correctsFact: "<id>"` |
| Was **right, and the world has changed since** — budget cut, policy rewritten | New fact with `updatesFact: ["<id>"]` |
| Still holds, or is about something else — another team's budget | New fact with neither |

```json
{
  "mdlGuid": "<mdlGuid>",
  "claimDescription": {
    "markdown": "The retention requirement is seven years, not five; the earlier fact misread the policy's transitional clause.",
    "lang": "en"
  },
  "correctsFact": "<priorWorldFactId>"
}
```

A correction says *we were wrong*. An update says *we were right, and it changed*. Conflating them makes the ledger unable to distinguish "we reasoned from bad information" from "we reasoned correctly and the world moved" — and those call for very different responses.

Each prior admission accepts at most one direct corrector. Several entries may update one, as when a rule is split by region, and one may update several, world facts and observed outcomes in any mix.

**`updatesFact` runs from the later state of the world to the earlier, whichever was admitted first.** Which came later is the user's judgement, never inferred from dates: say which link you mean to make when you show the fact's words, and ask where it is not plain.

- **The fact you are admitting tells the earlier state** → admit it without the link, then `assert_fact_update(mdlGuid, factId: "<later>", updatesFact: "<earlier>")`.
- **Two entries already admitted, never linked** → the same call, once the user agrees.
- **The world changed again**, even back to what it was → a new fact that updates the last one, never a retraction.
- **The link itself was a mistake** → `retract_fact_update`, with the same two ids.
- **Refused `update-loop`** → the direction is usually wrong: check which state came later.

Decisions citing the earlier fact are not changed by an update: offer **`review-almanac`** to find which of them it affects.

### 5. Cite it from a decision

A fact reaches reasoning two ways, and they answer different questions. **`hasContext`** says the record reasoned *from* this premise. **`motivatedBy`** on an analysis says this entry is what the reasoning took up — the thing that prompted the work. A fact can be both, and a fact that starts new work is often only the second.

To make a fact the input to fresh reasoning, hand the `worldFactId` to `record-decision` and pass it in `motivatedBy` — as itself, never as a Matter restating it.

To cite it as context, while the record is still **staged**:

```json
{
  "mdlGuid": "<mdlGuid>",
  "mdr": "MDRh1",
  "patch": {
    "hasContext": ["<worldFactId>", "<priorObservedOutcomeId>"]
  }
}
```

An ordered list of world fact and prior observed outcome ids from the same ledger. It **freezes at t₀** — this is the record's epistemic snapshot, the premises it actually reasoned from.

Do this **before** committing. There is no way to add context afterwards, and a record whose premises were never cited cannot later be found when one of those premises turns out to be wrong or out of date.

For one fact, `discover_MDRs(hasContext: "<id>")` lists the sealed records citing it, and `discover_world_facts(correctsFact: "<id>")` what corrected it; if that is empty, ask `discover_observed_outcomes` the same. `updatesFact: "<id>"` lists its later states: always ask both tools, since several entries of either kind may update it. **Finding none never proves that a fact still holds**: the world may have changed with nothing linked, or nothing admitted.

> **Not built yet.** Nothing reports *polluted premises* or decision decay by itself, and no read returns only facts still current. The **`review-almanac`** skill finds the decisions a failed premise left behind; which ones are affected is its reading, never something the ledger computed.

## Tips

- `get_world_fact(mdlGuid, worldFactId)` fetches one, and is the only source for the words somebody actually wrote. **Corrected and updated facts stay in the read** beside their successors, so finding a premise there is not evidence that it is still current.
- Observed outcomes are a **kind** of world fact — a record's `hasContext` can cite a prior wake, just never its own, and an analysis can take either up as an input by id.
- Cross-team handoff works through this skill: admit another team's decision as a world fact in your ledger. A reference, not a merge. See `scopes-and-bridging.md` in **`memolok-method`**.
- There is no way to delete or edit a fact. Facts are immutable in substance once admitted; the only move is a successor that corrects or updates it.
- If a premise surfaces while working through a decision, stated by the user or measured by you, admit it and cite it rather than folding it into the record's prose: a fact is its own entry so that later decisions can find it, and prose inside one record is found by none.

## References

The wake side of the almanac — observed outcomes and the learning delta — lives in the **`record-outcome`** skill.
