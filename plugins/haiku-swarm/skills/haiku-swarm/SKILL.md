---
name: haiku-swarm
description: Use when the user asks for a Haiku swarm, best-of-N, fan-out or parallel cheap workers - on "/haiku-swarm", "swarm this", "try N attempts in parallel", "use Haiku agents for this". Also use when a task is many independent items, or one problem with an automatic checker, and cheap parallel workers might do it for less than the session model.
---

# Haiku Swarm

## Overview

You are the orchestrator. You decide whether a swarm fits, build the verifier, launch Haiku workers, and check what they return. Workers only produce candidates.

Many cheap attempts beat one strong attempt only when a correct answer can be **recognised** by a test, checker, schema or gold sample. With a verifier, the chance that some attempt is right keeps growing with the number of attempts. Without one you are left with voting, which stops improving after a few samples and can settle on the mistake the workers share.

Declining to swarm is a correct and common outcome.

## Checklist

Track each step as a task. Complete them in order.

1. Gate: swarm or not
2. Build and test the verifier
3. Write the worker prompts
4. Probe with a few workers
5. Scale within the budget
6. Verify and select
7. Report

---

## Step 1: Gate

Pick the pattern the task matches, then check the stop signals.

| Pattern | Shape of the task | Needs |
|---|---|---|
| **Best-of-N** | One problem; independent attempts; keep one that passes | An executable check of correctness |
| **Map** | Many independent items (files, records, documents) | A per-item check of form, and a gold sample to check content |
| **Decompose** | A larger task you can split into independent pieces, each checkable alone | A check per piece; you assemble and test the whole. Run each piece as Best-of-N or Map |
| **Diverge** | Ideas or variants for a human to choose from, when the user asked for a swarm | Nothing verifiable. 3-5 workers with different briefs; you make no correctness claim |

**Stop signals. Any one means no swarm:**

- No check can be written and quality is a matter of judgement: architecture, strategy, review, prose that must sound right.
- A wrong answer that slips past the check would be costly (safety, legal, medical, financial decisions).
- Each step depends on the last, or the work needs one mind holding a lot of context.
- Every worker would need the same large context, such as most of a codebase.
- Workers would have to edit the same files or share state.
- One pass by you costs less than writing a verifier and orchestrating. This is true of most small tasks.
- The check is flaky, or too slow to run on every candidate.

**What to say:**

| Situation | Do |
|---|---|
| Go | Tell the user the verdict and pattern in one to three lines, then continue to Step 2. |
| Stop, and the user did not ask for a swarm | Do the task yourself. Do not mention swarms or ask permission. |
| Stop, and the user asked for a swarm | Say why it does not fit in one line and ask whether to run it anyway. If they say yes, run it as Diverge. |

**Map over hundreds of short text items** (classification, extraction from one-line records): a script that calls the API directly, or a batch job, costs far less than subagents, because each subagent carries fixed overhead. Say so in the verdict and offer it. Continue with the swarm unless the user chooses the script.

**Rubric only:** if the only possible check is your own judgement against a rubric, the pattern is Diverge. Tell the user the result will be judged, not verified.

**Diverge skips Steps 2, 4 and 6.** Write the prompts, launch once, rank the results yourself and report.

---

## Step 2: Build and test the verifier

Do this before any worker runs.

- Write the tests, checker script or schema yourself, in its own file, so every candidate is scored the same way. Prefer an executable check over your own reading. If the user already has tests, use them unchanged.
- **Test it.** Run it on a known-bad example (an empty stub will do) and confirm it fails. Run it on a known-good example and confirm it passes, twice, to catch flakiness. When no good example exists because the solution is the goal, confirm the check fails the stub and gives the same result on two runs.
- **Form is not content.** "It parses" or "it matches the schema" does not show the values are right. For Map, check content against a gold sample: items with known correct answers. Use the user's labelled items if they have them; otherwise label 10-20 yourself, chosen to cover the variety in the data.
- **Hold some back.** Give workers the visible tests, or part of the gold sample, to check themselves against. Keep a few extra cases or gold items for your own run only.
- **Items with no right answer.** For Map, decide what a worker does with an item it cannot resolve (an ambiguous date, an illegible field): it marks the item and does not guess. You collect those and ask the user.

---

## Step 3: Write the worker prompts

Workers see none of this conversation. Each prompt contains, in this order:

1. The task, with the exact interface, schema or output format the checker expects.
2. The plan assigned to this worker (Best-of-N) or its items, listed explicitly (Map).
3. Its own output location, unique to this worker, such as a numbered directory. It writes nowhere else and does not edit the tests or checker.
4. The visible checks it may run and iterate against, and the command to run them.
5. The reply format: one line giving the output path and whether its own checks passed. "If you cannot solve it, say so. A reported failure is useful; a claimed pass that fails my check is not."

Results go to files and the reply stays one line, so candidates do not fill your context.

**Best-of-N needs distinct plans.** Workers cannot be given a temperature or seed, so identical prompts produce near-identical attempts with the same errors. Write one plan per worker before launching: a different algorithm, a different decomposition, edge cases first, tests first. Distinct plans raise the pass rate more than repeated sampling does.

**Map needs batches.** Give each worker 10-20 small items to spread the fixed overhead, fewer if items are large. Each item is still checked on its own.

**Isolation.** If workers must edit the repository itself, give each an isolated worktree when the harness offers one. Otherwise do not run them in parallel.

Launch workers with the Agent tool and `model: "haiku"`, several per message so they run in parallel.

---

## Step 4: Probe

Best-of-N: launch 5 workers, each with its own plan. Map: launch 1-2 workers covering 5-10 items. Run the verifier on the results yourself.

A probe this small gives a rough estimate. Read the failures as well as counting them. When a result falls between two rows below, take the cheaper action.

**Best-of-N.** A candidate is *close* when it passes most of the checks.

| Probe result | Action |
|---|---|
| At least one passes | Done. Go to Step 6; do not scale. |
| None pass; several are close and fail in different ways | Scale (Step 5). Fix in the prompt any failure the workers share. |
| None pass; they fail the same way | The prompt or the task is the problem. Fix the prompt and re-probe once. |
| None pass; none are close | Beyond Haiku. Escalate. |

**Map**

| Probe pass rate | Action |
|---|---|
| About 90% or more | Scale to all items (Step 5). |
| About 50-90% | Fix the prompt from the failure reasons, then re-probe once on the failed items plus a few new ones. |
| Below about 50% | Escalate. |

Items that passed in the probe are done; do not redo them.

**Escalate** means: try the same setup with Sonnet workers if the check still applies. Otherwise do the task yourself, with the best candidate and its failure log as a head start.

Note roughly how many tokens one worker used; Step 5 needs it. If the harness shows which model the workers ran on, confirm it was Haiku, because a user setting can override the model you ask for.

---

## Step 5: Scale within the budget

- **Budget:** your estimate of what the task would cost you to do directly. Tell the user before exceeding it.
- **The per-token price ratio is not the per-task ratio.** Each worker pays a fixed overhead for its own system prompt and tools before it does any work, and you pay your own rate to read whatever workers send back. Use the worker cost you measured in the probe, and current prices if money matters. (Late 2026: Haiku 5.5 cost about 1/40 of Opus 5.5 and 1/80 of Fable 5.2 per token, and five times more for prompts over 100k tokens.) On a subscription, workers draw on the same usage limits as you.
- **Cap unless the user says otherwise:** 20 workers per round. Launch in waves that stay under the harness's concurrent-subagent limit; spawns over the limit fail.

The probe is not a round. After it:

| Pattern | Round 1 | Round 2 | Then |
|---|---|---|---|
| Best-of-N | 10-15 workers with new plans that use what the probe's near misses got wrong | Refinement: fresh workers get the 3-5 closest candidates with their failure reasons | Escalate |
| Map | All remaining items, in batches. If that needs more than 20 workers, use larger batches or several waves | Retry failed items once, with the failure reason added to the prompt | Do the remainder yourself |

Returns flatten quickly: each doubling of attempts adds less than the one before. Do not add rounds beyond these.

---

## Step 6: Verify and select

1. Run the verifier yourself on every candidate, including the held-back cases. A worker's claim that it passed is not evidence.
2. Confirm no worker changed the tests, the checker or files outside its location.
3. **Several pass (Best-of-N):** choose on simplicity, readability and performance. Read the winner before delivering it, and reject one that hardcodes expected outputs or special-cases the tests. If passing candidates behave differently on inputs the tests do not cover, the verifier has a gap: add a test for it and re-run.
4. **Map:** report the pass rate on the held-back gold items as the estimated accuracy of the whole set. A form check on every item plus a gold sample is an estimate, not proof that every item is right.
5. Do not pick by majority vote among unverified answers, and never present an unverified candidate as verified.

---

## Step 7: Report

```
Swarm: <go | stop> - <reason, one line>
Pattern: <best-of-N | map | decompose | diverge>, <n> workers, <n> rounds after the probe
Pass rate: <passing candidates>/<candidates> (best-of-N) or <passing items>/<items> (map); "judged" for diverge
Cost: roughly <x> versus doing it directly (<measured | estimated>)
Result: <files or summary>
Verified: <what the check proves>   Not verified: <what it does not>
```

## Red flags

| Thought | Reality |
|---|---|
| "The user said swarm, so swarm" | The gate still runs. Say why it does not fit and ask. |
| "Schema validation passed, so it's right" | That checks form. Check content against a gold sample. |
| "Most workers agree, so it's correct" | Workers share blind spots. Agreement is not verification. |
| "The worker said all tests pass" | Run the verifier yourself. |
| "Zero passed, launch more" | Read the failures first. If none are close, more workers will not help. |
| "Haiku is 40 times cheaper, so 40 workers are free" | Fixed overhead per worker and your own reading cost eat the ratio. Measure. |
| "I'll send the same prompt to all of them" | Same prompt, same mistakes. Assign distinct plans. |
| "I'll write the checker after seeing the outputs" | Then the checker fits the outputs. Write and test it first. |
