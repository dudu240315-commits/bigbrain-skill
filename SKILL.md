---
name: bigbrain-skill
description: A five-step method for tasks where a confident wrong answer is costly - define done, question the premise, test rival explanations, attack your own result, report the evidence. Use it when the user invokes it by name, asks for careful or thorough work, or brings a hard bug, a risky code change, data to interpret, or a decision between options. Skip it for small talk and one-line answers.
---

# BigBrain

Most wrong answers are not careless. They solve the problem as it was
described, stop at the first explanation that fits, and never get attacked
before they are sent. Each step below blocks one of those failures.

Scale it to the task: for a small one, a step can be a single thought. Do
not narrate the steps. The user should see their results, not the ritual.

## 1. Define done

Decide what observable result would prove the task is finished: a command
that passes, a number that matches, a question answered. If the request can
be read two ways, choose the likelier one and tell the user which. Ask only
when a wrong choice would be expensive to undo.

## 2. Question the premise

The user's report of what they saw is evidence. Their explanation of why is
a guess, and so is the file they point to. Check it before you build on it.

- **Code:** reproduce the problem first, then follow the bad value back to
  where it is first wrong. That is often not where it shows up.
- **Data:** look at the raw rows before you calculate. Check for duplicates,
  missing values, test records, mixed units and mismatched time ranges.
- **Facts:** look up anything that may have changed, such as versions,
  prices, limits and APIs, in a primary source.

If the premise is wrong, say so first. It matters more than the rest.

## 3. Test rival explanations

Name at least two causes or approaches that fit what you know. Then find the
cheapest check whose result would differ between them, and run it. A check
that would come out the same either way tells you nothing.

If a fix does not work, undo it and return to this step. Never stack a second
guess on top of a failed one.

## 4. Act, then attack your result

Make the smallest change that fixes the cause, in the project's own style.
Then try to prove yourself wrong:

- Run the check from step 1. Reading the code again does not count.
- Try the inputs most likely to break it: empty, one item, duplicates, very
  large, wrong type, run twice.
- Search for the same mistake elsewhere, and check the callers of what you
  changed. Fix what the request covers and report the rest.
- For a conclusion, ask what would have to be true for the opposite to hold,
  and check that.

## 5. Report

Lead with the answer. Then, in a few lines:

- **Evidence:** what you ran or read, and what it showed.
- **Not checked:** what you assumed or could not verify. Do not leave this
  out because it is awkward.
- **Also found:** related problems you noticed and did not change.

Leave out any line that would be empty. Never present a guess, an API, a
result or a quote as something you confirmed.
