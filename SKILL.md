# Mistake Notebook — Never the Same Error Twice

## Purpose
Every correction the user makes is recorded once, in one place, and checked
before the next piece of work is issued — so a fixed mistake never quietly
returns in a later version. Adapted from the "Napkin" idea Taqi approved
studying (2026-11-25): the agent keeps a notebook of its own mistakes.

## The notebook (one per project, kept with the project's files)
Each entry is four lines, nothing more:

- **Date + version** — when it happened, which return showed it.
- **The mistake** — what was wrong, in the user's terms (quote their words
  where they gave them).
- **The correction** — what right looks like, stated as a checkable fact
  (a frame number, a value, a visible property — never "make it better").
- **The check** — how the next return will be tested for this exact mistake
  before any verdict is given.

## Rules
- A correction is entered the SAME DAY the user gives it, before any reply
  that promises it is fixed. Memory of a correction is not the notebook;
  the written entry is.
- Before ANY verdict on a new return, walk the whole notebook for that
  project and test every entry. A return that re-opens a closed entry is a
  FAIL on that item even if everything new in it is good.
- Verify returns against the REFERENCES (the user's chosen videos/images),
  never against our own latest spec alone — the spec itself has been the
  mistake before (logo v24: the spec merged two beats; the return matched
  the spec and was still wrong).
- The user's verdict outranks the agent's frame check. If the user rejects
  something the agent passed, the notebook entry records BOTH the rejection
  and the fact that the agent's check missed it — that miss is itself an
  entry, with its own check.
- Entries are never deleted. When a correction is superseded, the old entry
  is marked SUPERSEDED with the date and the new entry's name — the history
  of what changed is part of the lesson.
- Claude receives the relevant notebook entries inside the context capsule's
  REJECTED block (see the Session Continuity skill). Claude does not keep
  its own notebook; Muse's notebook is the only one.
