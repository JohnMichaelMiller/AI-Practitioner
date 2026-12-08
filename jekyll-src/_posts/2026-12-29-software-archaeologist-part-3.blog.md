---
layout: post
title: "Software Archaeology with AI, Part 3: Capture the Behavior Before You Change It"
date: 2026-12-29
categories: [ai-assisted-development, software-engineering, legacy-code]
tags: [software-archaeology, characterization-testing, pytest, regression-testing, github-copilot, musicbot]
excerpt: "Turn an evidence ledger into a repeatable behavior baseline before changing unfamiliar code."
description: "Part 3 of Software Archaeology with AI uses a pinned MusicBot revision to build and challenge a deterministic pytest harness, separate observed behavior from desired behavior, and document what local tests cannot prove."
image: https://raw.githubusercontent.com/JohnMichaelMiller/AI-Practitioner/main/jekyll-src/assets/images/2026-12-29/software-archaeologist-part-3-test-baseline.svg
ai_generated: true
model: "unknown/unknown@unknown"
operator: "johnmillerATcodemag-com"
chat_id: "6dc0d189-269c-4ec9-b0a2-ef3d71382034"
prompt: |
  draft the 2026-12-29-software-archaeologist-part-3.blog.md using Post 2's conventions and turn the spike into a pytest file
started: "2026-12-07T08:14:00-08:00"
ended: "2026-12-07T09:01:31-08:00"
task_durations:
  - task: "Drafting and validating the article and pytest harness"
    duration: "00:12:05"
  - task: "Revising for blog writing guidance and validating"
    duration: "00:18:19"
total_duration: "00:30:24"
ai_log: "ai-logs/2026/12/07/6dc0d189-269c-4ec9-b0a2-ef3d71382034/conversation.md"
source: "User request; Part 2 post; pinned MusicBot-SA revision 96ce1613a269f69f0fbe7d0508c4368978047c5f"
revisions:
  - chat_id: "f8dbffa7-8cb8-4b60-82bf-d750b1d07989"
    model: "unknown/unknown@unknown"
    date: "2026-12-07"
    change: "Added a labeled reconstruction of the S1 playlist-summary defect."
    ai_log: "ai-logs/2026/12/07/f8dbffa7-8cb8-4b60-82bf-d750b1d07989/conversation.md"
  - chat_id: "6ac374a6-abac-4ca0-b1c4-99fe624d3045"
    model: "unknown/unknown@unknown"
    date: "2026-12-07"
    change: "Created a Part 3 characterization-testing illustration and linked it as the post image."
    ai_log: "ai-logs/2026/12/07/6ac374a6-abac-4ca0-b1c4-99fe624d3045/conversation.md"
  - chat_id: "6dc0d189-269c-4ec9-b0a2-ef3d71382034"
    model: "unknown/unknown@unknown"
    date: "2026-12-07"
    change: "Aligned the draft with blog-post writing guidance: dated image path, defined technical terms, clearer sentences, prompt-output summary, and public references."
    ai_log: "ai-logs/2026/12/07/6dc0d189-269c-4ec9-b0a2-ef3d71382034/conversation.md"
  - chat_id: "eaa9f94d-52c6-4ba6-8347-976c1a447b8e"
    model: "unknown/unknown@unknown"
    date: "2026-12-07"
    change: "Replaced HTML PROMPT and RESPONSE div blocks with labeled Markdown blockquotes."
    ai_log: "ai-logs/2026/12/07/eaa9f94d-52c6-4ba6-8347-976c1a447b8e/conversation.md"
---

In [Part 2](https://blog.pdata.com/software-archaeologist-part-2.blog/), I traced a playlist-summary bug to a mismatch between a queue position and a track count. I ended with a proposed baseline, but clearly marked it as not run. In this part, I run an isolated pytest harness against the same pinned MusicBot-SA revision. I check whether each scenario distinguishes the original code from a candidate fix.

<!--more-->

<figure>
  <img src="https://raw.githubusercontent.com/JohnMichaelMiller/AI-Practitioner/main/jekyll-src/assets/images/2026-12-29/software-archaeologist-part-3-test-baseline.svg" alt="An isolated test harness compares observed and desired behavior before changing a legacy codebase">
  <figcaption>A repeatable baseline records what the pinned code does before a change is approved.</figcaption>
</figure>

## Why Capture Behavior Before Changing Legacy Code?

Source code can explain what a branch appears to do. A repeatable check shows what the selected code actually does for known inputs and state. That difference matters when an artificial intelligence (AI) assistant can produce a plausible test that passes without protecting the behavior the team cares about.

A characterization test records current behavior. It does not declare that behavior correct. Keep the observed outcome beside the desired outcome, and ask the domain owner to decide when they differ. This prevents a test from turning an accidental defect into an undocumented product requirement.

The Software Archaeology approach asks us to choose an observation boundary, rank scenarios, observe before drafting assertions, inspect failure paths, and challenge the generated test. In this post, I use the playlist-summary example from Part 2 to work through those steps at revision [`96ce161`](https://github.com/j0hnnymiller/MusicBot-SA/commit/96ce1613a269f69f0fbe7d0508c4368978047c5f).

## Choose an Observation Boundary

The reported defect is visible in the playlist summary sent to the user. The smallest useful local boundary is the playlist branch of [`stream()`](https://github.com/j0hnnymiller/MusicBot-SA/blob/96ce1613a269f69f0fbe7d0508c4368978047c5f/AviaxMusic/utils/stream/stream.py#L36-L132). I record the summary count, each accepted item's reported queue position, the resulting queue, voice-call joins, playing notices, and surfaced errors.

<figure>
  <img src="https://raw.githubusercontent.com/JohnMichaelMiller/AI-Practitioner/main/jekyll-src/_posts/assets/images/2026-12-29/playlist-summary-defect-reconstruction.png" alt="Reconstruction of the S1 harness result: one eligible item is accepted, but the original playlist summary reports three tracks because its queue position is three">
  <figcaption>Reconstruction from the recorded test results, not a live bot screenshot: S1 accepts one item, but the original summary reports 3 because the item's zero-based queue position is 3.</figcaption>
</figure>

The boundary includes queue state because a correct count alone does not prove that the existing entries stayed in order. It includes the join and playing notice because an initially inactive chat follows a different branch. It does not attempt to validate Telegram, YouTube, or a live voice call; those are service boundaries that a local fake cannot establish.

The target repository had no checked-in tests or test runner for this behavior. I built a standalone harness outside that repository using pytest, a Python test framework. It reads `stream.py`, `queue.py`, and the English strings from the pinned commit using `git show`. Then it executes the two source modules with imported dependencies replaced by safe stubs. It never imports `AviaxMusic` or adds the target repository to Python's import path (`sys.path`).

That safety boundary matters because importing `AviaxMusic` runs setup functions from its package initializer. [`dirr()`](https://github.com/j0hnnymiller/MusicBot-SA/blob/96ce1613a269f69f0fbe7d0508c4368978047c5f/AviaxMusic/core/dir.py#L6-L18) deletes image files in the current directory. [`git()`](https://github.com/j0hnnymiller/MusicBot-SA/blob/96ce1613a269f69f0fbe7d0508c4368978047c5f/AviaxMusic/core/git.py#L32-L71) can initialize a repository, force-check out a branch, reset it, and install packages. A direct import of `config.py` also fails when required environment variables are absent. These effects make a normal package import unsafe for this isolated test.

The harness registers stub modules — small replacements for imported dependencies — before executing the source. Its fakes — test objects that record or simulate effects — capture messages, queue changes, and joins. The join fake also marks the chat active, matching [`join_call()`](https://github.com/j0hnnymiller/MusicBot-SA/blob/96ce1613a269f69f0fbe7d0508c4368978047c5f/AviaxMusic/core/call.py#L283-L322). To reset a case, the harness calls `db.clear()` to empty the shared dictionary. It does not reassign `misc.db`. Both source modules imported the same dictionary object, so reassigning the module attribute would leave them holding the old object.

## Turn the Evidence Into Candidate Scenarios

The scenario table describes what to observe, not what the product ought to do. The first three cases follow the change contract from Part 2; the other cases probe whether the baseline and its fakes are trustworthy.

| Scenario | Initial state and input | Observation |
| -------- | ----------------------- | ----------- |
| S1 | Active chat, three existing entries, one eligible item and one over the duration limit | Summary count, appended position, and queue order |
| S2 | Active chat, three entries, all items rejected | Whether the queue changes or a summary is sent |
| S3 | Inactive chat, one eligible item | Join, playing notice, queue, and summary |
| S4 | Inactive chat, three eligible items | Whether the summary represents items queued or the implementation's counter |
| S5 | Active chat, three entries, six eligible items | Summary count and the text passed to the image generator |
| S6 | Active chat, an item whose details lookup fails between eligible items | Whether the failed item is skipped and later items proceed |
| S7 | Inactive chat with two seeded entries and a download failure | Error and queue state after the failure |

S1 is the highest-priority case for the count fix: the initial queue makes a position different from the number of items added. S2 and S3 protect nearby behavior but do not reach the summary-formatting line. S4 is important because it tests an ambiguity in the contract. S5 and S6 challenge limits and partial processing, while S7 checks a failure after the inactive branch has reset the queue.

## Build and Run the Deterministic Pytest Harness

The Part 2 course session's observe-draft-verify activity asks the assistant to derive assertions from pinned evidence and recorded behavior. The request below is the exercise prompt. I use it to frame the test shown next; the results are from the isolated harness, not from a live bot or a test suite in MusicBot-SA.

<!-- PROMPT block -->
> **Prompt from the Part 2 exercise**
>
> ```text
> Use the pinned /play evidence and existing test framework.
> Observe one stream-handoff scenario without production effects.
> Draft a characterization test for the recorded outcome.
> Cite the evidence for every assertion; label unresolved assumptions.
> Do not change application behavior or invent expected results.
> ```

This prompt is intended to produce:

- A focused characterization-test draft for one scenario
- Assertions tied to observed behavior
- Clearly marked unresolved assumptions

That keeps the AI-generated test inside the evidence boundary instead of treating generated expectations as an independent source of truth.

There was no existing framework in the target checkout, so I used pytest only in the separate harness. The harness loads the original source at the pinned revision and builds a candidate module in memory by changing only the summary-format argument from `position` to `count`. The candidate is a comparison probe, not an edit to MusicBot-SA — it exists only in memory during the test run.

The key test keeps both outcomes visible:

```python
@pytest.mark.parametrize(
    ("stream_mod", "expected_summary"),
    [(original, 3), (candidate, 1)],
    ids=["original", "candidate"],
)
def test_active_chat_summary_count_differs_between_original_and_candidate(
    stream_mod, expected_summary
):
    result = asyncio.run(run(
        stream_mod,
        ["eligible-a", "too-long"],
        chat_active=True,
        queued=3,
    ))

    assert result["reported"] == expected_summary
    assert result["accepted_lines"] == 1
    assert result["positions"] == [3]
    assert result["queue"] == ["Existing 1", "Existing 2", "Existing 3", "Eligible A"]
```

I ran the focused file twice with Python 3.12.6 on Windows, pytest 8.4.2, and PyYAML 6.0.2:

```powershell
python -m pytest -q .\test_characterize_playlist_summary.py
```

<!-- RESPONSE block -->
> **Pytest result - first run**
>
> ```text
> ............                                                             [100%]
> 12 passed in 0.41s
> ```

The candidate probe changes S1 from a summary of 3 to 1 while leaving the appended position at 3 and preserving the queue. The repeated run also passed all 12 tests. This is evidence about the pinned source under the harness; it is not evidence that the bot works with real Telegram, YouTube, or voice-call services.

## Compare What the Source Does With What We Want

In the active-chat branch, [`stream.py`](https://github.com/j0hnnymiller/MusicBot-SA/blob/96ce1613a269f69f0fbe7d0508c4368978047c5f/AviaxMusic/utils/stream/stream.py#L56-L71) appends an item, calculates its zero-based queue position (the first item is position 0), and increments `count`. With three existing items, the newly appended item is fourth in the queue, at position 3; this request accepted only one item. Later, the summary formatting call passes `position` to the string whose placeholder expects the count.

| Observation | Original source | In-memory candidate | Desired for S1 |
| ----------- | --------------- | ------------------- | --------------- |
| Accepted items | 1 | 1 | 1 |
| Appended position | 3 | 3 | 3 |
| Summary count | 3 | 1 | 1 |
| Existing queue order | Preserved | Preserved | Preserved |

S2 confirms that an all-rejected playlist leaves the active queue unchanged and sends no summary. S3 confirms that a single eligible item in an inactive chat starts playback, sends one playing notice, and does not send the queued-playlist summary.

S4 surfaced an unresolved product question. The first eligible item starts playback in the inactive branch, which does not increment `count`. The faithful join fake then marks the chat active, so the next two items enter the active branch and increment the counter. The observed summary is 2. Should "tracks added to queue" include the item that started playback? The current change contract does not answer that. I would take this result to the repository owner before extending the fix or asserting a different count.

The candidate's message also reads "Added 1 Tracks." The current task was limited to the count value, so the test leaves localization unchanged. Grammar is a separate change that needs owner approval.

## Challenge the Fake and the Assertion

The test suite includes an intentionally static join fake. It records calls but never marks the chat active. That fake makes the inactive branch repeat for all three items: the run records three joins and notices, and the queue ends with only the final item. This is not a prediction about the real voice-call integration. The real [`join_call()`](https://github.com/j0hnnymiller/MusicBot-SA/blob/96ce1613a269f69f0fbe7d0508c4368978047c5f/AviaxMusic/core/call.py#L283-L322) adds the chat to active state; the fake must model that state transition for later iterations to enter the active branch.

Now consider the assertion "a summary photo was sent." It passes for both the original and the candidate in S1. It does not distinguish the bug from the proposed correction. A useful test asks what wrong change it would catch. Here, comparing the original and candidate outputs shows that the summary count changes while the queue and per-item position stay the same.

The detail-lookup failure in S6 is caught and skipped by the source, so the following eligible item still reaches the queue. S7 reveals a different effect: for an inactive chat, the source resets the queue before attempting the download. When download fails, the harness sees an `AssistantErr` and an empty queue. I seeded two stale entries to make that partial effect observable; the harness does not establish whether that initial state occurs during normal production use.

## Separate Characterization, Contract, and Integration Checks

The test suite answers several different questions. Keeping them separate prevents the confidence from a local fake from spreading beyond the evidence it provides.

| Check | What this run establishes | What it does not establish |
| ----- | ------------------------- | -------------------------- |
| Characterization | The selected source's reported count, queue, notices, and error outcomes for these fixtures | That every observed outcome is desired |
| Contract | The agreed S1 count should be 1 while the item remains at position 3 | That the owner has resolved the inactive-playlist count question |
| Integration | Nothing; external dependencies are stubbed | Compatibility with Telegram, YouTube, or voice calls |
| End-to-end | Nothing; no live bot journey ran | Production behavior or deployment safety |

An AI-generated test is a draft. Review each assertion against the source and recorded run, reset state between cases, and make sure each fake preserves relevant state transitions. The standalone harness remains outside MusicBot-SA because the package import has risky side effects and the repository has no established test framework. Ask the owner before adding a persistent test suite.

There is also a portability limit in this run. The harness ran on Windows with Python 3.12.6. The pinned checkout's Dockerfile uses Python 3.10, while `runtime.txt` names Python 3.11.4. The source splits generated text using `os.linesep`, Python's platform-specific newline string. The harness observed 21 lines with the Windows newline and 17 with a simulated Unix newline. These results do not confirm behavior on Linux or in a deployment.

## Make the Baseline Reproducible

The standalone pytest file reads only the pinned source files through Git and stubs imports before execution. It accepts a different checkout path through `MUSICBOT_SA_REPO`. From the harness directory, run:

```powershell
$env:MUSICBOT_SA_REPO = 'path\to\MusicBot-SA'
python -m pytest -q .\test_characterize_playlist_summary.py
```

The baseline record for this article is:

- **Revision:** `96ce1613a269f69f0fbe7d0508c4368978047c5f`
- **Command:** `python -m pytest -q .\test_characterize_playlist_summary.py`
- **Runtime:** Python 3.12.6, Windows; pytest 8.4.2; PyYAML 6.0.2
- **Result:** 12 passed on each of two runs
- **Not tested:** live services, Linux, the declared Docker/runtime Python versions, retries, or `/playforce`

The harness did not change the MusicBot-SA checkout. A passing local baseline supports a bounded change review; it does not authorize deployment.

## Hand Off a Bounded Change Contract

The baseline supports the narrow active-chat correction: use the count of eligible items from this request for the playlist summary, and keep each item's queue position unchanged. It also confirms the all-rejected and single-item inactive cases from Part 2. It does not settle how the summary should count an item that starts playback, prove live service compatibility, or define retry behavior.

Before putting this harness in the target repository, ask its owner to approve the test location, framework, and desired behavior for the inactive multi-item case. Then run the focused baseline before and after the authorized edit in the target's supported environment. Keep the original result, candidate result, queue state, command, revision, and remaining unknowns in the review record.

## Questions to Take Back to Your Team

- Which current behavior would you record but not approve?
- Does your fake model the state changes that matter to the next iteration?
- What deliberate change would make your test fail?
- Which service boundary remains untested after a local run?

## What's Next?

Part 4 will use the reviewed baseline to make and verify one bounded change. The scenario matrix and unresolved questions will define what the change may do, what it must preserve, and where implementation should stop.

## Feedback Loop

Feedback is always welcome. Send your thoughts to [john.miller@pdata.com](mailto:john.miller@pdata.com).

## Disclaimer

AI contributed to the writing of this post, but humans reviewed it, refined it, enhanced it, and gave it soul.

## Prompts:

- "draft the 2026-12-29-software-archaeologist-part-3.blog.md using Post 2's conventions and turn the spike into a pytest file"
- "Add a screenshot of the defect to the post"

## References

- [Software Archaeology with AI, Part 2](https://blog.pdata.com/software-archaeologist-part-2.blog/)
- [MusicBot-SA repository](https://github.com/j0hnnymiller/MusicBot-SA)
- [MusicBot-SA revision `96ce161`](https://github.com/j0hnnymiller/MusicBot-SA/commit/96ce1613a269f69f0fbe7d0508c4368978047c5f)
- [Playlist stream source](https://github.com/j0hnnymiller/MusicBot-SA/blob/96ce1613a269f69f0fbe7d0508c4368978047c5f/AviaxMusic/utils/stream/stream.py)
- [Queue source](https://github.com/j0hnnymiller/MusicBot-SA/blob/96ce1613a269f69f0fbe7d0508c4368978047c5f/AviaxMusic/utils/stream/queue.py)
- [Call state source](https://github.com/j0hnnymiller/MusicBot-SA/blob/96ce1613a269f69f0fbe7d0508c4368978047c5f/AviaxMusic/core/call.py)
