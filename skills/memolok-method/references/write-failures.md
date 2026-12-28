# When a write fails

A failed write reaches you in one of a few shapes, and they call for opposite responses. A trailing `Reference: mrq_…` does not tell you which: it is there so an administrator can find the call, and it rides on replies you must repeat as well as on the one you must not. A refusal passed on from Memolok carries `Code: <code>.` before the reference, and the code is what to decide on; the MCP server's own messages, the unconfirmed change, the internal error and the outage below among them, carry none.

## A change that was not confirmed

```
Memolok did not confirm this change, and it may have been made. Check whether it was before repeating it. Reference: mrq_…
Memolok's data service is temporarily unavailable, and this change may have been made all the same. Check whether it was before repeating it. Reference: mrq_…
```

The request was sent, and nothing says what became of it: no answer that could be read, or an outage that may have come just after the change. The change may be there, or not. **Neither report it as done nor as failed, and do not repeat the call before you have looked**: a second one can record the same thing twice.

| You were | Look with |
| --- | --- |
| Creating a record, a matter, a world fact or an outcome | The **last** page of its kind: these lists run oldest first, so ask once for the total, then with an `offset` near it |
| Creating a note, or submitting feedback | The first page of `discover_scratchpads` or `list_feedback`, newest first |
| Performing an analysis | `get_taken_up_by` on one of its `motivatedBy` ids. A repeat always makes a second analysis |
| Changing a record, its status or its ledger's title or purpose | That record or ledger |
| Attaching or retracting an analysis's reference, or reopening it | `get_analysis` |
| Replacing a matter or a note, or correcting a report | `get_matter`, `get_scratchpad`, `get_feedback` |
| Deleting a note | `get_scratchpad`: not found means that it is done |
| Creating or leaving a ledger | `get_MDLs`: one you have left is gone from it |

If the change is there, carry on from it. If it is not, repeat the call once: after an outage, wait a little first. Where you cannot tell, say so, and give the user the reference.

**Five need no looking: repeat the call once.** `share_MDL` and `request_MDL_vanish` never ask twice for the same thing, `assert_fact_update` changes nothing for a pair already linked, `retract_fact_update` answers `Fact update not found.` once the link is gone, and `anchor_MDR` at worst counts the citation twice.

## Internal error with a reference

```
Memolok hit an internal error and could not complete this request. Reference: mrq_…
```

The write did **not** happen. Nothing was captured, and the record you were shaping does not exist on the ledger. Say so plainly rather than describing what you were about to do as though it landed.

The message carries no detail on purpose — the cause is in the server's logs and the reference is the only handle on it. So there is nothing to reason from, and **any explanation you offer for why it failed is invented.** Give the user the reference verbatim and let them decide what to do next; an administrator can resolve it to the exact failure.

**Do not retry the identical call.** These faults are overwhelmingly deterministic, so a second attempt fails the same way and a third looks like flailing.

**Do not write the content to a local file.** That is not the ledger, and a decision written there is a decision that was not recorded. Holding it in the conversation and offering to retry once the user has an answer is the honest fallback.

## A change only partly made

```
This change to the Memolok Decision Record was only partly made: this API lost its store part-way through. This is a fault here. Repeat the same call to complete it. Code: incomplete. Reference: mrq_…
```

Of the record tools, only `transition_MDR_status` and `uncommit_MDR` answer this, with code `incomplete`, whatever the sentence says in the middle. `create_analysis` and `submit_feedback` answer the same code with the opposite rule, never repeated on your own: the catalog's *Common errors* has both. Part of the change landed, and the record stays marked until the rest does. **Repeat the identical call** — same record, same status or reason. It completes exactly what was begun; it is not a second change. The seal or the uncommit has not happened until the repeat succeeds, so do not report it as done before then.

Rarely, the first call did finish and only its answer was lost. The repeat is then refused as a fresh call would be — `Cannot transition a Memolok Decision Record from Accepted to Accepted.`, or an uncommit refused because the record is already staged. That refusal means the change landed: read the record to confirm, and report it done.

Until it is repeated, any other change to that record is refused with code `change-pending` and a sentence naming the call:

```
An earlier transition of this Memolok Decision Record to Accepted was only partly made. Repeat that transition to complete it before changing the record in any other way. Code: change-pending.
```

The same holds for an earlier uncommit, and for sealing a record whose links name one left unfinished. Repeat the named call first, then the one you were making.

**On `assert_fact_update` the same code means something else**: another link is being made on this ledger, and nothing was written. Repeat your own call in a moment; if it keeps being refused, wait two minutes.

## Data service unavailable

```
Memolok's data service is temporarily unavailable. Try again shortly. Reference: mrq_…
```

An outage, not a fault in your call, met by a call that only reads. Repeat the same call after a short pause. If it keeps failing, tell the user, give them the reference, and hold the work in the conversation.

## Invalid arguments

```
Invalid arguments for this tool: …
```

The opposite case, and **retryable**. It names the fields that were wrong — correct them and call again. Values are deliberately omitted from the message; only field names and types come back, so do not expect the payload echoed for comparison.

## Corrective validation errors

Domain messages pass through verbatim and are the ones you can act on directly — they name the field and what it needed:

```
alternatives[0].satisfies must be a non-empty string.
openQuestions[].settledIn cannot be set via MCP; use settlesOpenQuestion on a closing staged record at admission.
```

Treat these as instructions rather than obstacles. The message is the fix.

## Telling the user

The distinction that matters to them is whether their work is safe. A validation error means the request was understood and refused; an internal error means the request was lost; an unconfirmed change is there or not, and you look before telling them which; a change only partly made is finished by repeating it, which you do before telling them anything. None loses the conversation, and in both cases the shaping you did together is still in front of you — say that, because the failure otherwise reads as though the work is gone.
