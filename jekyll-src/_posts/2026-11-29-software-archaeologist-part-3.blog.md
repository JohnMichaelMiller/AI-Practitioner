---
layout: post
title: "Software Archaeology with AI, Part 3: Capture the Behavior Before You Change It"
date: 2026-11-29
categories: [ai-assisted-development, software-engineering, legacy-code]
tags: [characterization-testing, regression-testing, test-design, github-copilot, musicbot]
excerpt: "Turn the Part 2 evidence ledger into a reviewed, reproducible behavior baseline before making the first change."
description: "Part 3 of Software Archaeology with AI shows how to turn a cited evidence ledger into an observable scenario matrix, deterministic characterization tests, and a bounded change contract."
image: /assets/images/SA-001/software-archeologist-closeup.png
ai_generated: true
model: "unknown/unknown@unknown"
operator: "johnmillerATcodemag-com"
chat_id: "96827afd-37d7-407c-90a3-bc8992b8f0e7"
prompt: |
  have the part 2 post contain the content missing from the part 1 presentation. move the part 2 presentation content into the part 3 post
started: "2026-11-29T12:03:37-08:00"
ended: "2026-11-29T12:08:09-08:00"
task_durations:
  - task: "Restructuring the Software Archaeology article series"
    duration: "00:04:32"
total_duration: "00:04:32"
ai_log: "ai-logs/2026/11/29/96827afd-37d7-407c-90a3-bc8992b8f0e7/conversation.md"
source: "User prompt; Part 2 presentation deck; previous Part 2 article draft"
---

In [Part 2](https://blog.pdata.com/software-archaeologist-part-2.blog/), I used an evidence-driven investigation of the MusicBot `/play` path to identify risks, verify claims, and choose a first learning step. Part 3 starts where that work should stop: with candidate behaviors and open questions, not a production change. Now we turn the investigation into a reviewed, reproducible baseline before changing application behavior.

<!--more-->

<figure>
  <img src="{{ '/assets/images/SA-001/software-archeologist-closeup.png' | relative_url }}" alt="A Software Archaeologist host repository with a target codebase mounted as a submodule">
  <figcaption>Part 3 moves from the investigation&#39;s evidence ledger to an executable behavior baseline.</figcaption>
</figure>

## Why Capture Behavior Before Changing Legacy Code?

An explanation of unfamiliar code is useful, but it does not prove what the running system does. A behavior baseline makes a few important outcomes observable and repeatable, giving a later change something more reliable to compare against than a plausible AI-generated summary.

That baseline is not an approval of everything the code currently does. If an observation exposes a defect or a security concern, record it as a finding and get the appropriate decision before treating it as a requirement. Characterization tests preserve demonstrated behavior for comparison; they should not quietly turn accidental behavior into product policy.

The [Part 2 presentation manifest](https://github.com/j0hnnymiller/AI-Assisted-Software-Development-Course/blob/main/slides/manifests/software-archaeology-with-ai/software-archaeology-with-ai-part-2.manifest.md) describes a no-break, 90-minute session that carries forward the `/play` evidence ledger from Part 2. Its three guided activities ask participants to rank scenarios, observe and verify one characterization test, and challenge a weak AI-generated test; the session also reserves time for Q&A. This article follows that sequence: choose an observation boundary, build a scenario matrix, capture behavior, challenge the resulting tests, and hand off a bounded change contract. The MusicBot examples are investigation candidates, not claims that a particular checkout has already been tested.

The presenter should pin and rehearse a MusicBot revision, prepare sanitized source excerpts and fixtures, and keep recorded output ready if the live environment fails. Attendees need no SDK installation. Keep production credentials, live chats, and real user media out of the exercise.

The deck allocates about 7 minutes to scenario ranking, 12 minutes to the observe-draft-verify walkthrough, and 10 minutes to reviewing a weak test. These are guided exercises inside the larger session, not a requirement to install MusicBot on each attendee machine.

## Turn the Evidence Ledger Into Scenarios

The evidence ledger from the previous post identifies paths, risks, and unanswered questions. A scenario matrix makes the next investigation concrete by connecting an input and initial state to an observation we need to establish. It does not fill in expected results before we have evidence.

| Candidate input | Initial state | Observation to establish |
| --------------- | ------------- | ------------------------ |
| YouTube URL | Empty queue | Stream handoff and first-call effects |
| Replied Telegram audio | Playback already active | Queue entry and ordering |
| `/playforce` request | Existing queue | Prepend and skip behavior |
| Resolution failure | Known initial state | Error and residual state |

These are candidates from the presentation, not verified contracts. For example, the `/playforce` row says what to investigate; it does not assert how the pinned MusicBot checkout handles the existing queue. First verify the relevant source path and observe the outcome. Then rank the scenarios by change impact and uncertainty, choose a small first group, and preserve unresolved questions explicitly.

The first activity gives pairs one minute of framing, four minutes to rank scenarios, and two minutes to report out. The output is three ranked scenarios, evidence needed for each, and one unknown that a local fake cannot resolve. Ranking is more useful than generating an exhaustive list because it ties test effort to the change risk.

### Choose the smallest useful observation boundary

A test should protect an outcome that matters outside the implementation detail it happens to exercise. For the `/play` investigation, that can mean observing queue entries, call arguments, errors, and user-visible outcomes at the stream handoff. Separate provider resolution from voice-call effects so a local test can inspect one boundary without depending on every external service.

Prefer a focused path with meaningful risk over speculative coverage of every provider. Internal helper calls may be useful evidence while tracing code, but they are often brittle test contracts: a harmless refactor can change the helpers without changing what users observe.

## Build a Deterministic Characterization Harness

A test result is useful only when another engineer can reproduce it. Pin the code revision, test command, fixture version, and relevant configuration. Replace network, media, and voice-call effects at explicit boundaries; control time where it affects behavior; and reset queue state between cases.

Fakes make local behavior easier to observe without contacting real services. They do not prove that the real provider or voice integration remains compatible, so keep that question in a separately authorized integration check. Do not use production credentials, live chats, or real user media for the workshop exercise.

The walkthrough in the [Part 2 deck](https://github.com/j0hnnymiller/AI-Assisted-Software-Development-Course/blob/main/slides/marp/software-archaeology-with-ai/software-archaeology-with-ai-part-2.deck.md) asks an AI assistant to draft one test from pinned evidence:

```text
Use the pinned /play evidence and existing test framework.
Observe one stream-handoff scenario without production effects.
Draft a characterization test for the recorded outcome.
Cite the evidence for every assertion; label unresolved assumptions.
Do not change application behavior or invent expected results.
```

The prompt narrows the task, but it does not make the output authoritative. Review every assertion against the source and recorded observation, run the focused test in a clean state, and check what the test actually detects. An AI-generated test is a proposal derived from evidence, not an independent oracle.

In the 12-minute guided walkthrough, attendees predict useful assertions and challenge the draft before the presenter runs it in the prepared harness. The outline includes five minutes of prediction and assertion review within the observation and review time. If setup fails, a recorded run keeps the learning objective intact without implying that a live provider was tested.

## Use Different Checks for Different Questions

One test style cannot prove every part of a behavior contract. The baseline should identify what each check establishes and what remains outside its reach.

| Check type | What it establishes | What it does not establish by itself |
| ---------- | ------------------- | ---------------------------------- |
| Characterization test | A recorded outcome of the current implementation | That the outcome is desired |
| Contract check | An agreed input or output shape | Compatibility with a live dependency |
| Integration check | Behavior across an actual service boundary | Every end-to-end user journey |
| End-to-end check | A small number of critical user journeys | Every branch or failure mode |

Failure paths deserve their own observations. Inject a failure at a known point and inspect effects before and after it: queue state, partial completion, error visibility, cancellation, and duplicate requests may tell different stories. Do not infer retry semantics from a successful path or assume that two failures leave the same residual state.

If a local fake cannot answer a question about real provider behavior, keep that question open. A clear unknown is more useful than an unsupported assertion hidden in a passing test.

## Challenge the Test Before Trusting It

A test can pass while providing little protection. The review exercise in the presentation asks participants to examine a specimen where the provider fake always succeeds, the assertion only checks that a stream call happened, queue state is shared between cases, and neither failure nor `/playforce` behavior is covered.

Ask what change would make the test fail. Would reversing queue order be detected? Would a resolution failure leave the expected state? Does the assertion cover an observable outcome, or merely confirm that a mock was called? A deliberate test-only perturbation can answer those questions: make a relevant behavior wrong in a demo branch, confirm the check catches it, and restore the probe. Do not alter production behavior for this exercise.

The 10-minute activity gives groups one minute to frame the problem, eight minutes to review, and one minute to share. Its output is two false-confidence risks, corrected observations, and one deliberate test-breaking probe. The point is not to maximize the number of generated tests. It is to find false confidence in the smallest useful set of checks and to correct the observations or assertions that caused it.

## Make the Baseline Reproducible

Record enough context for a teammate to repeat the focused check and distinguish code behavior from environmental noise.

- **Revision:** the exact commit under investigation
- **Command:** the test command and any relevant options
- **Fixtures and configuration:** their versions and the assumptions they encode
- **Observed results:** actual outcomes, including failures
- **State management:** how the harness starts clean between cases
- **Unresolved questions:** behaviors the local checks cannot establish

Run focused checks repeatedly with clean state. Keep failures visible; assign flaky checks an owner and review date instead of treating a rerun as proof that the flake is gone. Separate local baseline evidence from claims about production behavior that have not been independently observed.

## Hand Off a Bounded Change Contract

This part ends with a reviewable package for the next decision: a ranked scenario matrix, characterization checks tied to cited evidence, known contract boundaries, unresolved runtime questions, and a named verification command. That package does not authorize an arbitrary refactor. It defines one bounded change, the behavior it must preserve or intentionally change, its non-goals, and the conditions that stop implementation.

Part 4 can then evaluate the smallest change against the baseline rather than repeating repository discovery or asking an AI assistant to reconstruct the contract from scratch. The boundary matters: confidence in a few checks applies only to the behavior those checks can actually observe.

## Questions to Take Back to Your Team

The presentation closes by asking teams to apply the baseline idea to their own work. Use these questions to test whether a passing AI-generated check has earned trust:

- Which current behavior would your team hesitate to record?
- Which dependency makes your tests least trustworthy?
- What would disprove your confidence in a passing AI-generated test?

## What&#39;s Next?

Part 4 will use the reviewed behavior baseline to make and verify a first bounded change. The scenario matrix and unresolved questions will define its scope, while the named checks provide evidence for deciding whether the change preserved the behavior we agreed to protect.

## Feedback Loop

Feedback is always welcome. Send your thoughts to [john.miller@codemag.com](mailto:john.miller@codemag.com).

## Disclaimer

AI contributed to the writing of this post, but humans reviewed it, refined it, enhanced it, and gave it soul.

Prompts:

- "have the part 2 post contain the content missing from the part 1 presentation. move the part 2 presentation content into the part 3 post"
