---
name: bigbrain-skill
description: Use when starting any task on the user's files or data, such as a bug, failing test, code change, refactor, migration, data question, report, log or review, and before answering any question the user will act on, such as a plan, an estimate, a diagnosis, a choice between options, or whether a limit, price or version is still current. Always load it as the first step, before reading a file, running a command or answering, in any language. Skip it only for small talk, writing or translating text, general explanations, quick lookups and one-line edits.
---

# BigBrain

If one lookup or one small, fully specified edit settles the request, do that,
check it, and answer. An edit does not qualify if it changes code logic or if
anything else must be worked out or changed to match.

Otherwise write the four notes below, in order, a few lines each, in your
thinking or between tool calls. Keep them out of the reply, and do scratch
work in a temp folder outside the user's project.

## Note 1: the lines (before you act)

If there are files, list them and open each one that could bear on the task,
named by the user or not. In a large project, search for the request's key
terms and open the hits. Then write one line for each:

- thing the request asks for, and limit it sets
- rule those files state about what you will change, calculate or decide
- claim the user makes about the cause, the place or the facts, unconfirmed
  until you check it

For example:

    ask:   export includes archived orders
    limit: do not change the file format
    rule:  "exports are sorted by customer" (docs/export.md)
    claim: "the bug is in the writer" (unconfirmed)

If two readings of a line give different results, write both and pick one.

## Note 2: the starting state (before you edit, calculate or conclude)

Write what you observed, not what you expect:

- **Code:** copy what it needs to run to the temp folder, run it there on the
  project's own files and save the output. For a bug, run the failing case,
  then find the first place the value is wrong. If it cannot run, or a run
  would reach a live service, trace the case by hand instead.
- **Data:** the row count, repeated keys, blanks, and the range or distinct
  values of each column you use. Then which rows do not belong and what you do
  with them. Complete rows can still be wrong, so compare the values you need
  with anything else that should agree with them.
- **Decision or research:** the one fact that would reverse your answer if it
  were different. Go and find it, in the primary source if there is one.

## Note 3: the counterexample (when you think you are done)

First do the check for your kind of work:

- **Code:** run the project's tests and the changed program in a temp copy,
  on real inputs, not only invented ones. Every difference from the saved
  output must be one you intended. Open the callers of what you changed and
  follow what they do with the result.
- **A number or ranking:** look at the raw rows behind the figures that decide
  the answer, then get it again by a different route.
- **A conclusion or plan:** hold each part of it against each rule in note 1,
  and look for the best evidence for the opposite answer.

Then write one specific case your work has not already passed, in which the
result could be wrong, and the outcome you expect if it is right. Test it.

If it breaks, undo any fix that did not work and go back to note 2. If it
holds, move on.

## Note 4: the evidence (before you reply)

Next to each line of note 1, put the output, file line or source that settles
it. "I wrote the code for it" is not evidence.

If you are about to say that you assumed something or did not check it, and a
file or command within reach would settle it, check it now instead and correct
the work. A warning does not replace a check.

A problem is part of the job if your change causes it or it leaves an ask,
limit or rule of note 1 unmet. Fix it with the smallest change that does, within
those limits, and say so. Report any other problem and leave it alone.

## The reply

Answer first, with no account of the notes or scratch files. Then add one
sentence for each of these that applies:

- a claim of the user's that turned out wrong (near the top)
- the evidence that settles the answer
- a reading you picked or rows you left out, if that changes the result
- what you could not check that could change the answer
- a problem outside the job

Never present a guess, a result you did not see, or a source you did not open
as confirmed.
