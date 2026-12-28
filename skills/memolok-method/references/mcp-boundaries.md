# MCP boundaries

**Rule:** if no tool exists for something below, do not simulate it with local files, prose-only records, or invented calls. Tell the user it is not available yet.

## Available

| Capability | Tools |
| --- | --- |
| Auth and health | `ping`, `get_guidance`, `whoami` |
| Names and provenance | `resolve_names` (the names an IRI may be shown by, or none, never saying why), `get_provenance` (who created an entry and every later write) |
| Ledger discovery and creation | `get_MDLs`, `get_MDL`, `create_MDL` |
| Ledger intent | `set_ledger_intent` (read it back with `get_MDL`) |
| Rename a ledger | `set_MDL_title` (admin/owner; its identifier does not change) |
| Invite someone to read a ledger | `share_MDL` (admin/owner; prepares an invitation to an existing account, named by its IRI, which grants nothing until the inviter confirms and the invitee accepts on the portal) |
| Leave a ledger | `leave_MDL` (your own role, at once) |
| Vanish from a ledger | `request_MDL_vanish` (yourself only; prepares, and you confirm from the mail, for good; started on the portal instead, it takes effect there at once) |
| Matter intake | `register_matter`, `replace_matter` (whole, while nothing has taken it up; its creator, or an admin/owner) |
| Matter reads | `get_matter` (one, whole), `discover_matters` (the ledger's matters as prose, each with its summary, subjects and who took it up) |
| Analysis, Path A and B | `create_analysis` |
| Analysis reads | `get_analysis` (point read), `get_taken_up_by` (the analyses that took up one matter, world fact or observed outcome) |
| Analysis inputs (matter, world fact or observed outcome), after conclusion | `attach_analysis_reference`, `retract_analysis_reference` (admin/owner) |
| Reopen a concluded analysis | `reopen_analysis` (admin/owner; refused once a produced record is committed) |
| Expert mint | `create_MDR` |
| Record reads | `get_MDR` (one, what it decided), `get_MDR_details` (one, whole: why and how), `discover_MDRs` (the ledger's records as prose, each with its summary, status, handle and decision date; or the sealed ones citing one fact or outcome, or depending on one record) |
| Staged patch, including `hasContext` | `update_MDR` |
| Lifecycle transition | `transition_MDR_status` |
| Uncommit a retractable record | `uncommit_MDR` (admin/owner) |
| Declare an external citation | `anchor_MDR` (member; permanent, and it makes an Uncommit impossible) |
| World almanac | `admit_world_fact`, `get_world_fact` (one, whole), `discover_world_facts` (the almanac as prose, each fact with its summary and what it corrects or updates; or what corrected or updated one entry) |
| Wake | `record_observed_outcome`, `get_observed_outcome` (one, whole), `discover_observed_outcomes` (a ledger's wake as prose, each with its summary and recorded result; or what corrected or updated one entry) |
| One admitted fact or outcome updating another, linked afterwards | `assert_fact_update`, `retract_fact_update` (member; anybody's link) |
| Learning delta, one record | `get_MDR_learning_delta` |
| Working notes | `create_scratchpad`, `get_scratchpad` (one, whole), `replace_scratchpad`, `delete_scratchpad`, `discover_scratchpads` (a ledger's notes as prose, each with the title and summary Memolok derived for it) |
| Feedback to Memonos, the team behind Memolok | `submit_feedback`, `get_feedback`, `list_feedback` (the user's own reports, newest first), `update_feedback` — see the `send-feedback` skill |

### Graph edges, almanac context, `retractable`

The boundaries: the five graph keys and `hasContext` are patchable while a record is staged and refused on a resident, `[]` included; `amends` and `supersedes` need an **Accepted** record at each end; a record cannot cite its own wake; a resident's tier-1 fields are never patchable, whatever `retractable` says — `true` means only that an uncommit is available. What each edge does to its target, and what anchors: `lifecycle-and-gates.md`.

## Not available — do not invent

### Closing a matter as refused, blocked, or overtaken

Analysis reaches two endings: it produces records, or it produces none. Recording that a matter was **refused** (valid, and we commit to not acting), **externally blocked**, or **overtaken by events** has no tool. **Do not invent fields for any of these.**

Record refusal or blockage rationale in the Verdict prose at t₀ instead, and do not substitute a Path B dismissal — "no decision warranted" says the investigation found nothing to decide, which is weaker and different from refusing a problem you agree is real.

Re-analysis, by contrast, **is** available: open a second analysis over the same input, or attach it to an existing one. Nothing limits an input to one analysis.

### Feedback reports are not ledger entities

`submit_feedback` sends the feedback to Memonos, not to the user's own ledger. A report has no `mdlGuid` tenancy, carries no Claim, cannot be cited, and never becomes a Matter. `list_feedback` lists the user's own reports, but **nothing lists or searches anyone else's**, and triage by Memonos is not exposed as a tool. `get_feedback` returns not-found for a report that is not the user's, or an id that is wrong.

### Portfolio intelligence

| Capability |
| --- |
| Outcome-evaluation reminders |
| Polluted-premise and decision-decay queries |
| Stale-constraint review |
| Impact analysis |
| Conflict and dependency surfacing during deliberation |
| Open-question settlement registry queries |
| Automatic supersession on a `Violated` result |

**One entry at a time has lookups**: what cites it, depends on it, corrected it, updated it or took it up (`tools-catalog.md`). They say which entries name it, never which are affected. `get_MDR_learning_delta` covers one record at a time. For anything portfolio-wide, read with `discover_MDRs` and reason in conversation — do not claim the ledger surfaced it.

### Confirming a consent

**No tool confirms or accepts a consent, and an agent never can**: confirming an invitation, which is the inviter's consent to what it shows of them, accepting one, and confirming or starting a vanish are the person's own act in the portal, and Memolok accepts them from the portal alone. Confirming and accepting happen on their [Memolok consent page](https://app.memolok.ai/settings/consent), linked from the mail Memolok sends them; a vanish they start themself happens in their Memolok settings. Withdrawing an invitation has no tool either; the inviter does it in their Memolok settings. The tools that prepare these say so; tell the person what is left for them to do, and never present a prepared request as done. Nobody can leave or vanish on someone else's behalf.

### Profiles

No tool reads or changes a profile, or which ledgers' members see a person's contact details. The person sets both in their Memolok settings, [Profile](https://app.memolok.ai/settings/profile) and [Sharing](https://app.memolok.ai/settings/sharing); widening who sees something is a consent there, like the others above. `whoami`, `get_MDL`'s `members` and `resolve_names` carry no profile field: no position, no bio, nothing about who sees what.

### Ledger administration

| Capability |
| --- |
| Removing someone else, changing a member's role, or giving any role but `visitor` |
| Inviting someone who has no Memolok account |
| Decision-record-type taxonomy |
| Concern hierarchy |

`create_MDL` is open to any user whose account allows it, which every account does from the day it is created, and the creator becomes owner. An owner or admin invites someone to read it with `share_MDL`, and anyone may leave it with `leave_MDL`; every other change to membership is made by a Memolok administrator.

### Project bridges

Linking records to repository files, and freezing cited artifacts at t₀, are not on the tool surface. `anchor_MDR` is not that link: it records that an external citation exists and what kind of place it lives in, never where, so nothing resolves from a record back to a file.

### Deletion

**`delete_scratchpad` is the only delete tool, for the only deletable entity.** Everything else is frozen once taken up (`Matter`), immutable on admission (`WorldFact` substance) or sealed at t₀ (`DecisionRecord`), and there is no delete for any of them — a matter registered by mistake is corrected with `replace_matter` while nothing has taken it up, otherwise left unreferenced or closed through Path B, a wrong fact gets a correcting successor and an outdated one an updating successor, a regretted record is uncommitted or superseded.

Do not generalise from the scratchpad tool. It exists only because a note is the one thing nothing else can depend on.

### Scratchpad references

Nothing may reference a scratchpad, permanently and by design. Passing a `msp_…` id to `hasContext`, `correctsFact`, `updatesFact`, `motivatedBy`, `tests.outcomeId` or `evidence` is refused by name — as is an `mfb_…` feedback report id, which is not a ledger entity at all.

There is also no link the other way — no "promoted from", no edge from a note to what was made of it; `get_provenance` says who wrote an entry, never what material it came from. Content mined out of a note is authored fresh with no trail back, and the user should be told that once.

## Naming

| Use | Not |
| --- | --- |
| `mdr: "MDRh7"`, `mdr: "MDR-7"` | a bare integer as a record argument |
| `mdrHandle` | a database id as an address |
| `mdrNumber` (`null` while staged) | `adrNumber` |
| `matterId` | matter "number" |
| `worldFactId`, `observedOutcomeId` | invented ledger numbers |
| `scratchpadId` (`msp_` + 26) | a bare id, or any other entity's prefix — every kind carries its own, so a category error is refused by name |
| `mdlGuid` | `adlGuid` |

Every record tool takes one `mdr`, the record's citation: `MDRh7` by its handle or `MDR-7` by its number. A read takes either, so a record someone cites by number is read directly. A tool that changes a record takes `MDRh7` alone, because an uncommit can release a number for another record to take. Use the handle whenever you hold one. What only a sealed record has, its learning delta and its wake, finds no staged record whichever way it is cited. Answers carry both keys as integers, `mdrHandle` and `mdrNumber`, and links name records by number.
