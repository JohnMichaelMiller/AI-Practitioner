---
layout: post
title: "Software Archaeology with AI, Part 2: Make a Safe Change in an Unfamiliar Codebase"
date: 2026-11-29
categories: [ai-assisted-development, software-engineering, legacy-code]
tags: [software-archaeology, codebase-analysis, github-copilot, evidence-ledger, modernization]
excerpt: "Start with a user-visible symptom, find the code responsible, and verify one targeted fix without having to learn the whole repository."
description: "Use the Software Archaeologist agent, skills, and repository instructions to trace unfamiliar behavior, verify the cause, and make a focused change."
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
source: "User prompt; Part 1 and Part 2 article materials; existing Part 2 post"
revisions:
  - chat_id: "ab6f643d-61dd-4ca4-ac3e-1fb46e7cab17"
    model: "unknown/unknown@unknown"
    date: "2026-11-29"
    change: "Reworked Part 2 as a symptom-to-fix walkthrough and verified the MusicBot playlist-count example."
    ai_log: "ai-logs/2026/11/29/ab6f643d-61dd-4ca4-ac3e-1fb46e7cab17/conversation.md"
---

Here's a scenario I'm sure you are familiar with, even if you haven't faced it yet. You've been asked to improve a codebase you've never experienced. Users are reporting unexpected behavior and the developer responsible for the code has left the organization. Further, it is critical that the issue be resolved quickly and accurately and without making the problem worse.

Traditional techniques fall short in this situation. Reading the repository from the top down can consume hours before the relevant behavior is clear, while searching for a class or function name assumes you already know the system's vocabulary. A full test run may also depend on services or credentials you don't have, and a broad refactor would increase the risk of breaking behavior that was already working. Instead, you need to narrow the problem from an observable symptom to the smallest verifiable slice of code.

Instead, start with one behavior a user can observe, then with AI assistance, follow it to the code that controls it, and then carefully verify a change small enough to explain in a pull request.

I'll work through a playlist-reporting problem in [MusicBot], a bot that plays music in Telegram groups. You can follow along without running the bot or knowing Python. To use the method on your own repository, substitute a behavior you can describe from a ticket, a screenshot, or a failing check. [Part 1](https://blog.pdata.com/software-archaeologist.blog/) explains how the software archaeologist repository is set up. Part 2 focuses on narrowing from symptom to fix.

<!--more-->

<figure>
  <img src="{{ '/assets/images/SA-001/software-archeologist-closeup.png' | relative_url }}" alt="A Software Archaeologist host repository with a target codebase mounted as a submodule">
  <figcaption>The Software Archaeologist keeps investigation tooling separate while building an evidence trail about a target codebase.</figcaption>
</figure>

## What is MusicBot?

[MusicBot] is a bot that plays music in Telegram groups. Users can send commands to the bot to play tracks, manage playlists, and control playback. The bot maintains a queue of tracks to be played and provides summaries of the current playlist. The repository is a fork of the original MusicBot project which was selected semi-randomly as a target for this investigation. The focus here is on understanding and improving the playlist reporting behavior without requiring full knowledge of the entire codebase.

In this walkthrough, we focus on the behavior related to playlist reporting, where the summary may show more tracks than were actually added by a user's request.

## What is Software Archaeology and who is the Software Archaeologist?

Software archaeology is the practice of investigating and understanding existing software systems, especially when documentation is sparse or the original developers are unavailable. The goal is to establish the original intent, how the software behaves and how it is structured before making any changes.

The Software Archaeologist is the role or persona that performs this investigation. They use tools, tests, and careful observation to build an evidence trail about the target codebase, ensuring that any modifications are well-informed and minimally disruptive.

## The process of Software Archaeology

Software archaeology is the work of establishing how existing software behaves before changing code. It involves several steps to systematically understand and improve a codebase. These steps include describing the observed behavior, identifying relevant code, forming hypotheses, testing changes in isolation, and documenting findings. The goal is to make targeted improvements with minimal disruption to the existing system.

## Step 1. Describe the Behavior Before Searching for Code

 The first boundary is what the user did, not a list of files. Why? A user-visible action gives you a concrete place to begin tracing and lets you compare the actual result with the intended result. If the assignment is just "improve this codebase," ask the requester for one outcome to improve and one behavior to preserve. The question converts an ambiguous assignment into an observable starting point: it reveals what should change, and it identifies a working behavior that must remain unchanged so the fix doesn't solve one symptom by breaking another.

Write a short issue with the action, starting state, actual or suspected result, and expected result. The MusicBot example starts here:

```text
In a Telegram group where the bot is already playing, send `/play` with a playlist link and select a playback button. The summary appears to report more tracks than this request added. It should report only the tracks newly added to the queue, the list of tracks the bot will play.

**Boundary:** Start at that command and follow the playlist selection to the summary and the queue update behind it. Other playback commands, providers, and queue design are out of scope unless evidence shows they affect the result. **Stop when:** You can identify where the count comes from, show a case where current and expected results differ, and name a nearby case that must stay unchanged.
```

For another repository, replace the command with a button label, error message, API route, or other term a user or caller can see. Prefix an unverified report with **[Hypothesis:]**, for example: `[Hypothesis:] the request count is taken from the final queue position`. Keep that label until source or a focused check confirms or disproves it.

## Step 2. Open the Target and Check Which Guidance Applies

The [Software Archaeologist host repository] holds the investigation tools. The **target** is the code you want to understand, checked out at `target/` as a Git submodule. Use the setup in [Part 1](https://blog.pdata.com/software-archaeologist.blog/) to create a fresh host clone and replace the target with the repository you are authorized to investigate.

**Assertion:** The target is [MusicBot] at commit [`8bb0a2c`][MusicBot revision], and every finding in this walkthrough is valid only for that revision.

Open the **host root**, not `target/`, in VS Code and select `software-archeologist` in the Copilot Chat agent picker. Or run `copilot --agent software-archeologist` from the host root.

Check three kinds of guidance before asking the assistant to search:

| What to check | How it helps |
| --- | --- |
| [Custom agent][agent file] | Coordinates the investigation, cites sources, and stops before editing. The `@` commands below are text you send to this agent, not global Copilot commands. |
| [Skills][skills folder] | Supply procedures for particular questions. Use `analyze-test-gaps` to find evidence of test coverage and identify a focused check. Use `inventory-technology-stack` only if you can't identify the runtime or relevant dependencies from the manifests. |
| Instruction files | Review the host's [repository instructions][host instructions] and the target's `AGENTS.md`, `.github/copilot-instructions.md`, and relevant `.github/instructions/` files where present. Check path rules such as `applyTo` and explicitly attach any applicable file your client didn't load. |

At this stage the target remains read-only.

## 3. Find the Entry Point From What the User Sees

Send the following prompt without naming any source file. On a different project, replace the example sentence with your issue and ask for the first handler and handoff for that behavior.

```prompt
@locate-source-boundary

Target: target/ only. Do not edit files, install dependencies, or run the app.
Start with this behavior: In a Telegram group where MusicBot is already playing, the user sends /play with a playlist link and selects a playback button. The summary appears to report more tracks than the request added.
Find the entry point, button handler, and first handoff. Cite the registration, caller, callee and directly relevant test/configuration candidates as target-relative paths and symbols. Use host instructions for the investigation and inspect applicable target instructions as project evidence, not permission to act. Stop at the initial source boundary; mark anything you have not verified.
```

Expect a short evidence map: the code that registers the action, the function that handles it, and the first place that handler passes work or data to. Open those citations yourself. If the agent can't find an entry point, search the target's README and tracked source for the literal command, label, or error. For example, `git -C target grep -n -F -e '"play"'` finds candidates for the command registration. If nothing matches, check whether a translation key, route table, or plugin loader connects the public term to the code. Don't treat a search hit as proof of execution.

For the MusicBot repository, the evidence map might look like this:

```text
Entry point: AviaxMusic/plugins/play/play.py
- play_commnd() at lines 28-45 registers the /play command.
- The /play handler creates playlist playback buttons around lines 383-401.

Button boundary: AviaxMusic/utils/inline/play.py
- playlist_markup() at lines 88-99 creates the callback identifier.

Callback and handoff: AviaxMusic/plugins/play/play.py
- play_playlists_command() at lines 522-533 accepts the callback.
- Lines 588-602 pass the provider's playlist results to stream(..., playlist=1).

Status: The public command, callback, and first stream handoff are verified.
Open question: Which queue and summary values are used after the handoff?
```

The entry point and callback file names are evidence for MusicBot, but the important pattern is portable: find the public action, the handler, and the first handoff. Open the cited lines and follow only the relevant branch.

The verified path starts with MusicBot registering `/play` in [`play_commnd`][command handler]. For a playlist request, the handler creates [playback buttons][button creation]. Each button carries an identifier created by [`playlist_markup`][button identifier]. When a user selects a button, MusicBot receives that identifier in a callback handled by [`play_playlists_command`][callback handler]. The callback passes the provider's playlist results to [`stream` in playlist mode][callback handoff]. This confirms the path from the `/play` command to the first stream handoff. The next question is which queue and summary values are used after that handoff.

## 4. Trace the Result and Verify the Cause

Now give the agent the paths you confirmed. Follow both the value shown to the user and the state change it claims to describe. In my first pass, the agent called the summary count correct after reading the function only as far as the guard that precedes the send. The useful part of that response was the location; the claim needed a second pass that read the actual formatting call.

```text
@excavate

Use the reviewed source boundary from the previous step. Trace the playlist selection from the callback through the queue update to the final send and the message template it uses. Identify which value comes from the existing queue and which counts items accepted by this request. Check guards, rejected items, and the no-summary case. Report facts, inferences, and open questions with file paths and symbols. For each important claim, name the smallest check that could disprove it. Do not edit or run the application.
```

For this repository, the output should be a concise trace that distinguishes source facts from conclusions. For example:

```text
Facts:
- AviaxMusic/utils/stream/stream.py:56-71: put_queue() appends eligible items,
  position is assigned after insertion, and count increments for each accepted
  playlist item in the active-chat branch.
- AviaxMusic/utils/stream/stream.py:116-119: the active-chat summary guard
  rejects count == 0, so an empty result has no playlist summary.
- AviaxMusic/utils/stream/stream.py:125-132: the final send formats position
  as its first summary value.
- strings/langs/en.yml:152-154: play_21 is labeled as "tracks added."

Inferences:
- On an active chat with three existing entries, a request that accepts one of
  two playlist tracks appends it at position 3 and formats 3 in the summary.
- position and the number of tracks accepted by this request are different values.

Open question:
- The pinned source does not establish behavior in a deployed bot or with real
  provider, Telegram, and voice-call integrations.

Smallest disproof:
- Begin with three queued entries and run the two-item controlled case.
  If the summary accepts a count of one instead of position, or queue order
  changes, the traced mismatch or proposed contract is wrong.
```

Record a short **evidence ledger**: a claim, the source that supports it, and what would confirm or disprove it. Follow the assignments and conditions, not just variable names. Use `@reconstruct-intent` for a decision that source can't explain, such as a compatibility rule. Treat a commit message as a clue until it agrees with code, tests, or an owner's account.

| Claim and status | Evidence | Check or limit |
| --- | --- | --- |
| **Source fact:** The summary calls its first value the number of tracks added. | [English `play_21` message][summary text]. | Check the message key at the send site, not just similar text in the language file. |
| **Source fact:** The summary receives the final queue position, not the number accepted from this request. | In [`stream`][queue values], `put_queue` appends an item, `position` is the index after insertion, and `count` increments for each playlist item queued in the active-chat branch. The [summary][summary send] formats `position`. | Start with an existing queue, not an empty one. Make the two numbers differ. |
| **Disproved inference:** An initially inactive chat with one eligible track reaches the queue summary. | The track starts playback on a [different branch][inactive branch]. The [zero-count return][summary guard] is before the summary. | Trace the return before claiming an error. The controlled one-item run captured a playing notice, not a queue summary. |
| **Open question:** Does this cover a deployed bot? | The source is pinned and the local check substitutes external services. | A separate, authorized integration check would be needed. |

I ran the pinned `stream` function with stand-ins for the media provider, queue state, voice call, and message sending. The queue started with three entries. Of the two playlist tracks, one passed the duration check and one didn't. The bot appended one entry but the summary reported **3**. The report's per-track position was correctly **3**: the first item is at index zero. This demonstrates the mismatch without running Telegram or starting a live voice call.

For example, the MusicBot controlled check produced this output:

```text
active chat: starting queue = [existing-1, existing-2, existing-3]
playlist input: [eligible-track, over-duration-track]
eligibility: accepted = 1, rejected = 1
queue after request: [existing-1, existing-2, existing-3, eligible-track]
appended position: 3
per-track report: eligible-track queued at position 3
queued-playlist summary: 3 tracks added
expected summary: 1 track added
RESULT: MISMATCH
```

The standalone harness used stand-ins only, so it did not start Telegram or a voice call. It recorded the queue and outbound text while executing the pinned repository code.

## 5. Turn the Evidence Into a Test and a Change Contract

Before deciding what to edit, learn how the repository verifies changes. A test instruction tells you what to do when writing tests; it isn't evidence that a runner or tests already exist.

```text
Use the analyze-test-gaps skill on target/ for this playlist summary only. Check the README, dependency and test configuration, continuous integration workflows, and nearby tests. Cite the actual test runner and command if you find them; report the search scope if you don't. Propose the smallest check that observes the rendered count, queue order, and a no-summary case without live services. Read the matching target test instructions. Do not write or run tests yet.
```

Ask for the [skill][test-gap skill] by name in Copilot or attach its `SKILL.md` if it isn't discovered. The deliverable is a test location and command supported by repository evidence, or an explicit gap.

**MusicBot test-gap analysis output:**

>The README, dependency/test configuration, CI workflows, and nearby-test search did not identify a checked-in test runner or command for this behavior. The recorded search found no conventionally named Python test files and no GitHub Actions workflows; therefore, there is no evidence-based test location or command to cite. The matching [Python test-driven development instructions][test instructions] describe expectations for Python edits, but do not establish that a runner exists.

>Smallest proposed check: an approved local harness around the playlist queueing function, with outbound messages replaced by recording stand-ins. For an active chat seeded with three queue entries and one accepted playlist item, assert the rendered summary says **1** and the original queue order is preserved with the item appended at position **3**. For an all-rejected playlist, assert the queue is unchanged and no summary is recorded. This needs no live services. No tests were written or run; confirm the harness location and invocation with the repository owner first.

If your search comes up empty, ask which runner to use before introducing one. With approval, start with a small local harness: give it known inputs, replace outbound calls with stand-ins that record messages, and reset state for each run.

The reader (or issue owner) is responsible for writing and approving the **change contract** in the issue. The AI can propose a draft, but the reader decides the expected behavior. Ask the AI to draft that contract with this prompt:

```prompt
Draft a change contract for the playlist-summary bug using the evidence and test-gap analysis above.

Treat the change as narrow: specify only the behavior for tracks appended by this request to an already active chat. State the exact expected count, preserving the existing queue's entries and order. Also specify the no-summary/no-queue-change case for an all-rejected playlist and the playback-start case for an initially inactive chat.

Do not change eligibility rules, duration limits, queue ordering, or the branch that starts playback. Present the contract as concise scenarios in a table, with starting state, input, and expected outcome. Call out any unresolved owner decision or missing evidence instead of guessing.
```

Use scenarios that distinguish the desired behavior from the bug:

| Starting state and input | Expected outcome |
| --- | --- |
| Active chat, three queue entries; one eligible item and one over the duration limit | Caption reports **1**. The original entries stay in order and the eligible item is appended at position **3**. |
| Active chat, all items rejected | No change to the queue and no queued-playlist summary. |
| Initially inactive chat, one eligible item | Playback starts and the playing notice is sent. No queued-playlist summary. |

If a code change can't yet be verified or an owner hasn't agreed on the expected outcome, use `@shape-backlog` to record the missing evidence, who can resolve it, and the smallest next check. Don't choose a wider refactor just because it would be easier for the assistant to describe.

## 6. Make and Verify the Smallest Authorized Edit

The Software Archaeologist stays read-only. Move the reviewed evidence and change contract to a separate implementation chat in a writable checkout of the **target repository**, not the host. Check that the working tree is clean, create a branch from the investigated commit, and load the target's contribution and test instructions. If the branch you need to ship from has moved, repeat the focused check there before editing.

For the example, use a separate MusicBot clone. Run the second command only if the first prints nothing:

```powershell
git status --short
git switch -c fix/playlist-summary-count
```

1. **Ask the AI to establish a baseline.** In the writable target checkout, prompt the AI to read the repository's `AGENTS.md`, contribution guide, and test instructions; confirm the working tree is clean; identify the focused regression check; and run it before any application code is changed. Require the AI to stop and report missing prerequisites rather than treating setup failures as regressions. The baseline must reproduce **3** in the queued-playlist summary for the active-chat scenario and preserve the all-rejected and initially-inactive scenarios.

   For this example, ask the AI to create or run a local harness and capture output like this:

   ```text
   active chat: starting queue length = 3
   playlist input: 2 tracks
   eligible: 1  rejected: 1
   queue after request: [existing-1, existing-2, existing-3, eligible-track]
   appended position: 3
   queued-playlist summary: 3 tracks added
   expected summary: 1 track added
   RESULT: FAIL - summary count is position, not accepted-track count

   all rejected: queue unchanged, summary sent = false
   initially inactive: playback started, summary sent = false
   ```

   Ask the AI to explain why **3** is the eligible track's appended position in the queue, while **1** is the number of accepted tracks to report in the summary. Also require the AI to confirm that the harness leaves the all-rejected and initially-inactive scenarios unchanged.

2. **Ask the AI to make the smallest authorized edit.** Prompt the AI to locate the formatting call that creates the misleading summary, replace the incorrect value with the accepted-item count, and leave the per-item position report unchanged. Explicitly prohibit changes to state or queue records, eligibility or duration rules, ordering, playback startup, user-interface controls, localization text, or unrelated files.

   For example:

   ```text
   Locate the formatting call that builds the queued-playlist summary. Replace the value used for its track count with the count of accepted/eligible items, but leave the per-item appended-position report unchanged.

   Make the smallest authorized edit. Do not change state or queue records, eligibility or duration rules, queue ordering, playback startup behavior, user-interface controls, localization text, or any unrelated file. Report the exact file and lines changed.
   ```

3. **Ask the AI to verify the edit in place.** Prompt the AI to rerun the identical baseline checks and report that the active-chat caption is **1**, the appended position remains **3**, all rejected items leave the queue unchanged and send no summary, and initially inactive playback starts with no queued-playlist summary. Then ask the AI to run the nearest repository-provided tests, lint, or type checks; show `git diff`; and run `git diff --check` in the target checkout. Do not approve a deployment just because a local check passes or the diff is clean.

   For example:

   ```text
   In the writable target checkout, rerun the identical baseline harness after the edit and report:

   - active chat: caption = 1, while the appended position remains 3
   - all rejected: queue is unchanged and no queued-playlist summary is sent
   - initially inactive: playback starts and no queued-playlist summary is sent

   Then run the nearest repository-provided tests, lint, or type checks. Show git diff for the target checkout and run git diff --check. Report exact commands and results. Do not change application code or unrelated files while running this verification. A passing local check or clean diff is not enough to approve deployment.
   ```

4. **Ask the AI to prepare a reviewable record.** Prompt the AI to commit only the targeted change, then provide the commit identifier, exact test commands, before-and-after results, preserved behavior, and untested deployment boundaries for the pull request. Ask it to confirm that the archaeology checkout remained unchanged with `git -C target status --short` from the host and to report any owner decision or missing evidence instead of guessing.

   For example:

   ```text
   In the writable target checkout, commit only the verified targeted change. Do not include any unrelated file or generated artifact.

   Report:

   - the commit identifier
   - the exact test, lint, or type-check commands run
   - before-and-after results for the three baseline scenarios
   - which behaviors were preserved
   - deployment behavior that was not tested and therefore still needs owner approval

   Confirm that the archaeology checkout remained unchanged by running `git -C target status --short` from the host. If this checkout reports changes, stop and list them instead of committing or guessing. Report any missing evidence or owner decision explicitly.
   ```

   For example, the resulting review record might look like this:

   ```text
   Commit: 7e4f12a (single-file change)

   Commands:
   - python tools/baseline_harness.py
   - pytest tests/test_playlist_summary.py
   - git diff -- target/MusicBot.py
   - git diff --check -- target

   Before:
   - active chat: caption = 2, appended position = 3
   - all rejected: queue unchanged; no summary sent
   - initially inactive: playback started; no summary sent

   After:
   - active chat: caption = 1, appended position = 3
   - all rejected: queue unchanged; no summary sent
   - initially inactive: playback started; no summary sent

   Preserved behavior:
   - queue contents, ordering, eligibility, duration checks, and playback startup
   - the per-track appended-position report

   Not tested:
   - live Discord delivery
   - production configuration and deployment behavior

   Archaeology checkout status: unchanged
   Owner decision required: approve deployment after live or environment-specific verification.
   ```

I verified the proposed one-expression change in memory against all three scenarios. The changed copy reported **1** and kept the per-track position and queue order intact. The other scenarios produced the same results before and after. No MusicBot files were edited and no live services were used.

## Conclusion

In this post, we demonstrated how to perform a controlled, single-file change in a target checkout while preserving the behavior of the MusicBot across multiple baseline scenarios. We emphasized the importance of verifying changes in memory, reporting preserved behaviors, and ensuring that the archaeology checkout remains unchanged. This approach helps maintain confidence in the correctness of the change without relying on live deployments.

## What's Next?

In Part 3, we go deeper on the behavior baseline: how to choose scenarios, make checks repeatable, and catch tests that pass without protecting the behavior you intend to preserve.

## Feedback Loop

Feedback is always welcome. Send your thoughts to [john.miller@pdata.com](mailto:john.miller@pdata.com).

## Disclaimer

AI assisted with drafting and source investigation. The MusicBot results are bounded to the cited revision and controlled checks, not a live deployment.

Prompts:
- The #attachment:2026-10-29-software-archaeologist.blog.md post is based on the #attachment:software-archaeology-with-ai.manifest.md presentation. Use the #attachment:software-archaeology-with-ai-part-2.manifest.md presentation to write the part 2 post.
- what content from the two presentations in missing from the two blog posts?
- Restructure the earlier draft: "have the part 2 post contain the content missing from the part 1 presentation. move the part 2 presentation content into the part 3 post"
- Revise the walkthrough:
  review the article from the perspective of a development who is not familiar with the code base. They have been asked to identify and make target modification to improve the code. This post should guide them through the process step-by-step.

  Don't assume any prior knowledge of the code. Use the agent, skills, and instructions to gather the evidence. The reader should be able to follow the instructions in the post against any unfamiliar codebase and be successful. revise the post

## References
- [MusicBot Repository](https://github.com/jMM-at-CODEGroup/MusicBot)
- [MusicBot Revision](https://github.com/jMM-at-CODEGroup/MusicBot/commit/8bb0a2c8e90ea1f45b6a90eb64488176ae9d5faf)
- [Software Archaeologist Repository](https://github.com/j0hnnymiller/software-archaeologist)
- [Software Archaeologist Agent](https://github.com/j0hnnymiller/software-archaeologist/blob/main/.github/agents/software-archeologist.agent.md)
- [Software Archaeologist Skills](https://github.com/j0hnnymiller/software-archaeologist/tree/main/.github/skills)
- [Software Archaeologist Instructions](https://github.com/j0hnnymiller/software-archaeologist/blob/main/.github/copilot-instructions.md)
- [Software Archaeologist Test-gap Skill](https://github.com/j0hnnymiller/software-archaeologist/blob/main/.github/skills/analyze-test-gaps/SKILL.md)
- [MusicBot Command Handler](https://github.com/jMM-at-CODEGroup/MusicBot/blob/8bb0a2c8e90ea1f45b6a90eb64488176ae9d5faf/AviaxMusic/plugins/play/play.py#L28-L45)
- [MusicBot Button Creation](https://github.com/jMM-at-CODEGroup/MusicBot/blob/8bb0a2c8e90ea1f45b6a90eb64488176ae9d5faf/AviaxMusic/plugins/play/play.py#L383-L401)
- [MusicBot Button Identifier](https://github.com/jMM-at-CODEGroup/MusicBot/blob/8bb0a2c8e90ea1f45b6a90eb64488176ae9d5faf/AviaxMusic/utils/inline/play.py#L88-L99)
- [MusicBot Callback Handler](https://github.com/jMM-at-CODEGroup/MusicBot/blob/8bb0a2c8e90ea1f45b6a90eb64488176ae9d5faf/AviaxMusic/plugins/play/play.py#L522-L533)
- [MusicBot Callback Handoff](https://github.com/jMM-at-CODEGroup/MusicBot/blob/8bb0a2c8e90ea1f45b6a90eb64488176ae9d5faf/AviaxMusic/plugins/play/play.py#L588-L602)
- [MusicBot Summary](https://github.com/jMM-at-CODEGroup/MusicBot/blob/8bb0a2c8e90ea1f45b6a90eb64488176ae9d5faf/strings/langs/en.yml#L152-L154)
- [MusicBot Queue values](https://github.com/jMM-at-CODEGroup/MusicBot/blob/8bb0a2c8e90ea1f45b6a90eb64488176ae9d5faf/AviaxMusic/utils/stream/stream.py#L56-L71)
- [MusicBot Inactive Branch](https://github.com/jMM-at-CODEGroup/MusicBot/blob/8bb0a2c8e90ea1f45b6a90eb64488176ae9d5faf/AviaxMusic/utils/stream/stream.py#L73-L115)
- [MusicBot Summary Guard](https://github.com/jMM-at-CODEGroup/MusicBot/blob/8bb0a2c8e90ea1f45b6a90eb64488176ae9d5faf/AviaxMusic/utils/stream/stream.py#L116-L119)
- [MusicBot Summary Send](https://github.com/jMM-at-CODEGroup/MusicBot/blob/8bb0a2c8e90ea1f45b6a90eb64488176ae9d5faf/AviaxMusic/utils/stream/stream.py#L125-L132)
- [MusicBot Test Instructions](https://github.com/jMM-at-CODEGroup/MusicBot/blob/8bb0a2c8e90ea1f45b6a90eb64488176ae9d5faf/.github/instructions/test-driven-development.instructions.md)
