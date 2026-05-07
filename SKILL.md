---
name: bounded-iteration-loop
description: Run a bounded autonomous modify-and-test loop with an explicit round limit. Use when the user wants Codex to self-drive iterative debugging, prompt tuning, feature refinement, or output-quality optimization across multiple rounds, where each round includes a real change plus a real test/verification pass, and the loop stops when the result converges or the round budget is exhausted. Trigger on requests like: "给你5轮自己调试和测试", "最多10轮你自己跑", "iterate and test until it looks right", "bounded fix-and-test loop", or any request that gives Codex a trial budget and asks it to keep improving without waiting for approval every round.
---

# Bounded Iteration Loop

## Overview

Use this skill when the user wants a controlled autonomous iteration mode: Codex makes a change, runs a real verification step, inspects the result, decides the next change, and repeats within a fixed round budget.

The goal is not to maximize rounds. The goal is to converge quickly, stop when the result is good enough, and leave a clear audit trail of what each round changed and what the test showed.

## Workflow

Follow this sequence.

1. Restate the loop contract.
Confirm the optimization target, the round cap, and what counts as one round.
Default definition: one round = one implementation/prompt/config change plus one real verification run against the same target.

2. Lock the evaluation surface before editing.
Pick the concrete artifact, dataset, test case, prompt set, page, or command that will be used to compare rounds.
Keep that evaluation surface stable for early rounds. Do not change the benchmark every round unless the user asks for it or the current benchmark is invalid.

3. Establish a baseline.
Run the current workflow once or inspect the latest trustworthy output.
Record the current failure mode in concrete terms.
Prefer measurable signals: pass/fail, count of bad cases, outline rate, fallback count, visual mismatch count, etc.

4. Change one coherent thing per round.
Keep each round attributable.
Prefer one of these per round:
- prompt adjustment
- validator/rule adjustment
- fallback/repair path adjustment
- config change
- implementation bug fix

5. Run a real verification step every round.
Do not mark a round complete based only on reasoning.
Use the same benchmark surface unless there is a documented reason to expand it.

6. Compare against the previous round.
State what improved, what regressed, and what stayed ambiguous.
If the result is clearly worse, revert direction in the next round instead of compounding changes blindly.

7. Escalate breadth only after local success.
Typical pattern:
- first rounds: small fixed subset or targeted reproducer
- later rounds: broader sample or full run
Do not jump to expensive full runs before the core fix is credible.

8. Stop early when the loop has converged.
Stop if one of these is true:
- target issue is resolved on the agreed benchmark
- remaining problems are clearly outside current scope
- additional rounds would mostly chase randomness
- a required user decision is now blocking

9. End with a compact round summary.
Include:
- rounds used / round budget
- key changes
- final verification result
- residual risks or known exceptions

## Round Design Rules

- Keep the write scope as small as possible per round.
- Prefer evidence over intuition. If a result surprises you, inspect the artifact before changing more code.
- Do not silently redefine success halfway through the loop.
- If a configuration change is only used for experiment, say so and avoid leaving accidental drift.
- If a test run produces artifacts, save or summarize only what is needed for comparison.
- If the user gives a hard cap like 5 or 10 rounds, respect it strictly.

## Verification Strategy

Choose the cheapest reliable verification that can falsify the round.

Preferred order:

1. Deterministic local test or validator
2. Targeted real sample run
3. Small fixed benchmark set
4. Broader benchmark set
5. Full production-like run

When optimizing output quality, use both:
- a narrow benchmark for fast iteration
- a broader follow-up pass before declaring victory

## What to Track Per Round

Keep a lightweight per-round record in your reasoning and user updates:

- round number
- hypothesis
- exact change made
- verification command or method
- outcome
- next decision

Do not dump raw logs unless they are necessary. Summarize the signal.

## When to Pause and Ask the User

Pause the loop only when one of these happens:

- the next useful move requires changing protected settings the user wants confirmed first
- the benchmark itself is unclear or contradictory
- unexpected unrelated workspace changes create a conflict
- the remaining issue is a product decision, not an engineering one

Otherwise keep iterating autonomously.

## Good Invocation Patterns

Use these as the mental model for how users will call this skill:

- "Use $bounded-iteration-loop. 给你 5 轮， 每轮=改一次+测一次，你自己收敛。"
- "Use $bounded-iteration-loop to tune this prompt for at most 8 rounds against the same sample set."
- "Use $bounded-iteration-loop. 目标是把这个回归问题修好，最多 10 轮，不要每轮都来问我。"

## Output Style While Using This Skill

- Start by stating the target, round cap, and first benchmark.
- Give short progress updates after meaningful rounds.
- Do not spam every micro-observation.
- At the end, report the best round and final state, not a raw changelog of every token tweak.
