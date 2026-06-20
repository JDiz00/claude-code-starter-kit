---
name: verify-before-done
description: Use before claiming any work is complete, fixed, or passing — and before committing or opening a PR. Requires running a real verification (test, run, or drive the feature) and quoting the actual output before asserting success. Evidence before claims, always.
---

# Verify Before Done

A guardrail habit: **never assert success you haven't observed.**

## When this applies
Any time you're about to say "done", "fixed", "working", "passing", or open a PR.

## What to do
1. **Pick a real check** for what you changed:
   - Code/logic → run the test or the function and read the output.
   - A script/CLI → execute it and read stdout/stderr.
   - A web UI → load it, confirm the console is clean and the element renders & fires (not just "the file exists").
   - A doc/config → re-read the actual file and confirm the change is present and correct.
2. **Run it.** Capture the real output.
3. **Judge honestly.** Did it actually do what it's supposed to?
   - Pass → state it plainly, with the evidence.
   - Fail → say so, show the output, fix, re-verify.
   - Can't verify → say *exactly* what you couldn't verify and why. Never imply success.

## What does NOT count as verification
- "It should work." / "The code looks right."
- A file or DOM element merely existing (existence ≠ function).
- `git status` / `ls` (those confirm nothing about behavior).

## The rule
Evidence before assertions. If you didn't see it work, you don't say it works.
