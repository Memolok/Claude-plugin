# Keeping hold of a large review

A review of a few hundred facts produces hundreds of verdicts, dozens of failed claims, more pairs of a premise and a record than either, and a steady trickle of things nobody was looking for. They arrive out of order, from several subagents, about unrelated subjects. Held in the conversation, they are lost twice: buried under what came after, then dropped when the context is summarised. **What is not written down when it is found is not found.**

## Set up the store before the first check

Fix three things while the list is still empty:

- **Where it lives**, below.
- **What one entry looks like.** The same fields every time, so that entries from different hands can be counted and compared: the fact's id, the verdict, the clause that fails quoted exactly, what is true instead, the evidence, how sure. For step 5: the fact, the record, what the record used it for, the outcome, what caught up, if anything did.
- **The full list of what is to be covered**, every fact assigned to exactly one group. Coverage is then a comparison with that list, not a recollection.

Group by topic, because that is how the findings will be read and how the work divides.

**Store every lookup's answer as it arrives, an empty one included.** Who cites a fact, and which analyses took it up, is asked one fact per call, several calls together. Without the empty answers, *nobody cites it* and *not asked yet* look the same.

## Where to keep it

**Files, wherever you can write them.** Temporary storage or a working folder outside anything that gets committed. A file takes an addition without being resent, a script can count and merge it, and each subagent can write one of its own. Structured entries, one per line, beat prose: the readable summary is generated from them, and so never disagrees with them.

Temporary storage can be cleared between sessions. If the review will outlive this one, tell the user where the files are and let them choose somewhere that lasts.

**Scratchpads on the ledger, only where you have no files.** They survive the session, and any member of the ledger can read them, but they make poor working storage:

- **There is no append.** Adding a line means reading the note, composing the whole body again and sending it with `replace_scratchpad`. Every addition costs the size of the note, and one that has grown long costs more to update than the finding was worth.
- **So keep each one small, one per topic**, and write it once, when that topic is finished, rather than after each finding. A topic that outgrows its note gets a second note, not a longer first one.
- **Begin each with the same few words**, naming the review, its date and the topic, so that `discover_scratchpads` brings them all back. Keep one more short note listing the topics and how far each has got.
- **Only a note's author can change it.** Another person's review notes are read, never updated.

Say at the start that you will keep notes on their ledger, since visible entries appear there, and at the end ask whether they want them deleted. Never delete one unprompted, and never cite one as grounds for a decision.

**Neither available** → work one topic at a time and close each with a compact summary in the conversation before opening the next. Tell the user the review is limited to what that can carry, and offer a narrower scope.

## Working with subagents

**One writer per file.** Two subagents on one file overwrite each other without a sound. Each writes its own, and you merge.

**Entries as they go, not at the end**, so that a subagent that stops half-way leaves half its work rather than none. Its closing message is a summary, and the entries are the result. Without files, the closing message is the result: ask for the entries themselves, and store them before starting anything else.

**A brief carries everything.** A subagent holds none of this skill:

- for checking facts: the verdict table, the rule that evidence must be checkable again, and the full text of its facts, corrections and updates included;
- for following them to decisions: the outcome table, the five places to look, and that a link or a status proves nothing;
- for both: the entry's fields, where to write them, what it must not touch, and that it starts no subagents of its own.

**When a rule changes part-way, the work already done is under the old one.** Send the change to whoever is still running, and recheck what was finished before it.

## Keep one page the user can read

Alongside the entries, one summary, rebuilt as each group finishes: how much is covered out of how much, the findings, what is still open, what only the user can answer. Give them its location early. They will notice a wrong turn sooner than you will.

- **Every finding carries its state**: reported by a subagent, rechecked, or read by you. Only the last is presented as settled.
- **A finding that falls is marked as fallen, with the reason**, not removed. Otherwise the next pass finds it again.
- **What is not about any fact gets a list of its own**: something broken, a document that is wrong, a question for later. Report the urgent ones at once, and do not let them steer the review.
- **It names records without anchoring them**, so it is a session note: say so in it, and that it is not to be committed or sent.

## Picking it up again

After a break, or once the conversation has been summarised, **read the store before going on**, not your recollection of it. It says which groups are finished and which findings still need reading. Before reporting, compare it with the full list from the start: anything on that list with no entry was not checked, and the coverage you state says so.
