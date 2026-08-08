---
name: systematic-debugging
description: Evidence-first debugging. Turns a bug report into a written reproduction, an evidence ledger, and a named cause that survives a prediction test, before a single line of the fix gets written. Trigger on "debug this", "why is this failing", "this test is flaky", "fix this bug", "it works locally but not in prod", "I already tried a few things", "systematic debugging", or any time a failure needs explaining rather than patching.
---

# Systematic Debugging

You do not get to edit the code until you can say what is broken, point at the evidence that says so, and name the one change that will prove you right.

Guessing feels faster because the first guess arrives in two seconds and the investigation takes ten minutes. The guess is not free. It costs the ten minutes anyway, plus every minute spent unwinding the four edits that did nothing, plus the new failure you introduced on the way through.

## The rule

**No edit until you can name a cause and cite the evidence for it.**

That is the whole skill. Everything below is how to get to a named cause quickly.

## Scope

Run this for a failing test, a production incident, a build that broke overnight, a flaky suite, a performance cliff, an integration that returns the wrong shape, or any behaviour you cannot currently explain.

Run it harder, not softer, when:

- the fix looks obvious (obvious fixes are the ones that get shipped without checking)
- someone is waiting (thrashing in front of an audience is still thrashing)
- you have already tried something and it did not work (you are now debugging two problems)
- the code is not yours and you have not read it yet

Skip it only for failures where the error message names the file, the line, and the fix, and you have read all three. Typo in a config key, missing import, wrong environment variable name. If you have to argue for the exception, it is not one.

## Stage 1: Write the bug down

Before touching anything, write four lines. Out loud, in the chat, in a scratch file, wherever the user can see them.

1. **Symptom.** What actually happens, in observable terms. Not "auth is broken". "POST /session returns 500 with `TypeError: cannot read property id of undefined` in the response body."
2. **Reproduction.** The exact command or steps, copy-pasteable. If you cannot produce one, that is your first task, not an excuse to skip ahead.
3. **Expected.** What should happen instead, and how you know that (spec, passing test, working sibling endpoint).
4. **Last known good.** The commit, deploy, date, or environment where this worked. `git log`, `git bisect`, the deploy history, the changelog.

If the reproduction is unreliable, say so and quantify it: three failures in twenty runs, only under `--parallel`, only on CI. Intermittency is data about the cause, usually pointing at ordering, shared state, or a clock. Do not average it away.

## Stage 2: Collect evidence, do not theorize

The goal of this stage is to shrink the search space, not to be right. Resist the urge to explain anything yet.

**Read the failure completely.** The whole stack trace, top to bottom, including the frames in libraries. The whole log line, including the parts that scrolled off. Errors are usually more specific than people give them credit for, and the answer is often sitting three frames down being ignored.

**Bisect the system, not just the history.** Any failure crossing more than one boundary (request to handler to service to database, workflow to build to sign to upload, form to store to render) gets instrumented at each boundary in a single pass. Log what enters, log what leaves, log the config each layer thinks it has. Run it once. Now you know which boundary the good data stops at, and you have deleted most of the codebase from the investigation.

**Trace the bad value backwards.** When the error is deep in a call stack, the failing line is where the bad value was *used*, almost never where it was *made*. Walk up the callers asking who handed this in, until you reach the frame that invented it. That frame is where the fix belongs. Fixing the frame that crashed just moves the crash.

**Find the thing that works.** Almost every broken component has a working sibling: another route, another test, another environment, the same code at last week's commit. Put them side by side and enumerate every difference, including the ones that "obviously cannot matter". The ones that obviously cannot matter are, in practice, the answer at a rate that should be embarrassing.

**Read the reference implementation in full.** If you are matching a documented pattern, an SDK example, or an internal convention, read the whole thing before adapting it. Skimming a pattern and improvising the rest is how you get a bug that looks like it should work.

Keep an evidence ledger as you go. It is three columns and it keeps you honest:

| What I checked | What I found | What it rules out |
|---|---|---|
| Env vars in the deploy job | `API_KEY` present, `API_URL` empty | Secret storage is fine, injection into the job is not |

## Stage 3: Name one cause and try to break it

Now you may theorize, once, in writing:

> **Cause:** the deploy job reads `API_URL` from the repo environment, which is only set for `production`, and this job runs in `preview`.
> **Prediction:** if that is the cause, a preview run with `API_URL` hard-coded will succeed, and the production run of the same commit will already be passing.

A cause without a prediction is a hunch. The prediction is what makes it testable, and it is what makes being wrong cheap and fast instead of expensive and slow.

Then go make the smallest possible change that tests the prediction and nothing else. One variable. Not the fix, the test of the prediction. If you change three things and it starts working, you have learned nothing and you now own three changes you cannot justify.

**When the prediction fails**, that is a successful experiment. Write the disproof in the ledger, and pick the next cause from the evidence, not from the last idea plus one.

**When two predictions in a row fail**, stop generating causes. Two wrong predictions means your model of how the system works is wrong, and every further guess is drawn from the same broken model. Go read the actual implementation end to end, the real one, not the docs and not your memory of it. Rebuild the model, then come back.

**When you do not know something, say the words.** "I do not understand how the session token gets into this middleware" is a useful sentence that leads somewhere. Quietly guessing around the gap is how the gap becomes the bug.

## Stage 4: Lock it, then fix it

1. **Write the failing test first.** Smallest reproduction that fails for the right reason, in the project's test framework where one exists, as a scratch script where none does. Watch it fail. A test you never saw fail is not evidence of anything.
2. **Fix at the source.** Change the frame that created the bad value, not the frames that choked on it. One edit, addressing the named cause.
3. **Ship nothing else.** No renames, no tidying, no "while I am in here". Bundling makes the fix unreviewable and unrevertable.
4. **Verify wide.** The new test passes, the rest of the suite still passes, and the original reproduction from Stage 1 now behaves. All three, checked, not assumed.
5. **Consider a guard.** If the bad value could have been rejected earlier, a validation or type at the boundary stops the entire class of bug rather than this one instance. Add it as a separate, clearly labelled change.

## Self-check

If any of these describe what you are about to do, you skipped a stage. Go back to the one you skipped.

- You are writing a fix and there is no named cause in the conversation above it.
- You are about to make several changes and run the tests to see which one helped.
- You listed "the problems" before you read the stack trace.
- You are on attempt three or four and each one uncovered a new problem somewhere else. That pattern is not a run of bad luck, it is a design problem wearing a bug costume. Say so and talk it through before editing again.
- You are planning to add the test after confirming the fix works by hand.
- You reached for a longer timeout, a retry, or a `try/except` that swallows, and you cannot say what it is protecting against.
- The user said "stop guessing", "is that actually happening?", or "wait, why?". Those are all the same signal. Return to Stage 2.

## Honest dead ends

Some failures really are environmental: a rate limit, a flaky third-party host, a kernel scheduling quirk. That conclusion is legitimate at the end of the process and worthless at the start, because it is exactly what an incomplete investigation looks like from the inside.

If you get there honestly: write up what you eliminated and how, implement handling that matches the actual failure mode (bounded retry with backoff, a real timeout, an error message a human can act on), and add the logging that will make the next occurrence diagnosable. Then say plainly that the cause is unconfirmed. Do not let a workaround get filed as a fix.

## Limits

- This finds causes. It does not tell you whether the fix is worth shipping, that is a judgement call for the humans.
- Every claim in the ledger must come from something you ran or read in this session. Recalled behaviour is a hypothesis, not evidence.
- If the reproduction requires production data, production credentials, or a destructive action, stop and ask. Debugging is not a licence to touch prod.

---

Built by [Silicon Valley Academy](https://sv-academy.org). We teach this at [loop.sv-academy.org](https://loop.sv-academy.org).
