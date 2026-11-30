# Kiroween 2026 Submission Review: Gatekeeper's Ward

Review date: 2026-11-30 (UTC)
Days until deadline (Dec 4, 2026 2:00 PM PT): about 4

Scope: `main` at `5143450` (working tree clean, in sync with `origin/main`). Verified in this run: `swift build` completes, `swift test` passes (169 tests in 23 suites), `gh repo view` reports PUBLIC with `apache-2.0` detected, `git ls-files .kiro` lists the committed tree, the YouTube link returns HTTP 200 with `isUnlisted: false` and `lengthSeconds: 179`. Not verified: that the hooks fire inside Kiro IDE (the spec-first nudge did fire in this session), behavior on any macOS other than 27.x, the Devpost form itself, and whether the YouTube audio is free of Content ID claims.

## Overall Score: 39/50

| Criterion | Score |
|---|---|
| Potential Impact | 8 |
| Technological Implementation | 8.5 |
| Design | 8 |
| Innovation / Idea | 8 |
| Presentation | 6.5 |
| **Total** | **39 / 50** |

The previous review (2026-11-23) scored 37. The gain comes from the public YouTube video, the Kiro write-up, and the "Why now" impact evidence. Presentation is still the weakest criterion. The remaining gaps are the bonus posts, a few README inconsistencies, a branch mismatch, and a video that runs 1 second under the limit.

## Stage One: Category and Kiro Fit

**Pass.** Chosen category: **Frankenstein**. `sysctl(KERN_PROCARGS2)` and `proc_pidinfo` (old Darwin APIs), Unified Log NDJSON streaming, SwiftUI/AppKit, and current agentic-IDE workflows are combined in one tool. The README and `docs/pitch.md` make that argument. Costume Contest would also fit the Castle Keep UI, but Frankenstein is the better story. Kiro use is broad and visible in git: 7 specs, 9 steering files, 6 hooks, a custom MCP server, a power, and a review prompt. The risk of an "insufficient use of Kiro" disqualification is low, and `docs/KIRO_USAGE.md` states plainly what was not used (custom agents, Kiro Web).

## Hard Requirements

| Requirement | Status | Evidence |
|---|---|---|
| Public GitHub repo | Pass | `gh repo view`: `visibility: PUBLIC`, `github.com/iolaire/TheGatekeepersWard` |
| License at root, detected by GitHub | Pass | `licenseInfo.key: apache-2.0`; stock `LICENSE` (11,358 bytes), copyright in `NOTICE` |
| `/.kiro` committed, not ignored | Pass | `git ls-files .kiro`: 6 hooks, `prompts/`, `settings/mcp.json`, 7 spec folders, 9 steering files, MCP server source and tests. `.gitignore` excludes only `.kiro/sessions/` and `.kiro/tools/.venv/` |
| Source, assets, build and run instructions | Pass, with gaps | README Quick Start: `swift build`, `swift test`, `scripts/run_ward.sh`. Build and 169 tests pass here. Repo has 349 tracked files, none under `node_modules`, largest file 4.3 MB. No clean-Mac first-run section. The Quick Start clones `-b Kiroween2026`, but that branch is one commit behind `main` (see Critical Issues) |
| Built in Submission Period | Pass | First commit 2026-11-05, 61 commits (50 iolaire, 11 Dharshaneshwaran), none before Oct 30. No pre-existing code to disclose |
| Runs as depicted | Partly verified | Tests pass. Real captures in `docs/demo/assets/deepseek-harness/` and `qoder/`. Only macOS 27.0.1 and 27.2.1 are evidenced; the README says macOS 13+ and admits older releases are not run live |
| Demo video: under 3 min, public YouTube, on a Mac, no copyrighted music or third-party trademarks | Pass, thin margin | `https://youtu.be/1EMG6NQ29YA` is public (`isUnlisted: false`), `lengthSeconds: 179`. Local render is 178.88 s. That is 1 second under the limit. The video uses a human voiceover and no music. It shows "DeepSeek Harness" and "Qoder" windows as nominative samples, covered by the README disclaimer, `NOTICE` and `docs/ai-asset-licensing.md` |
| Text description of features | Partly | README covers features well. No Devpost text is drafted in the repo |
| Write-up on how Kiro was used | Pass | `docs/KIRO_USAGE.md` (111 lines) answers each rules question and says where the record is thin. It must be pasted into or linked from the Devpost form |
| Category selected | Pass | Frankenstein, argued in README, `docs/pitch.md`, devlog 2026-11-09 |
| Team of 3 or fewer, one Representative | Pass | 2 members; Representative Iolaire McFadden (README). Must match the Devpost form |
| English | Pass | All materials in English |
| Third-party IP, dependencies licensed | Pass, with items to confirm | No external Swift dependencies. Python dependencies (`mcp`, `pycparser`, `hypothesis`, `pytest`) are permissive. AI art provenance in `docs/ai-asset-licensing.md`. Mood-board JPGs in `docs/Planning/Styles/` (about 13 MB) are not needed to build; confirm their provenance is covered by the licensing doc |

## Stage Two Scoring

### Potential Impact (8/10)

**Justification.** The problem is specific and real: a TCC prompt names the app, not the command. The pipeline is complete: `TCCWatcher` streams `log stream`, `TCCEventParser` and the correlator attribute the prompt to a PID, `ProcessInspector` reads argv, cwd and lineage, a risk tagger flags risky arguments, and the HUD shows the result. README "Why Gatekeeper's Ward Matters" has same-machine before/after captures with real values. The "Why now" section ties the tool to Apple's macOS 27.3 beta 2 permission changes and to public concern about agents reading `.env` files. The devlog says the Apple-beta claim is based on published descriptions, not a test. The limit ("we inform, we don't intercept") is clear, and the comparison with Little Snitch, Santa and Objective-See is fair. Reduce Motion and VoiceOver labels are present (`GateBanner.swift`, `MenuBarController.swift`, `HUDSectionTests`). Recent work widened TCC coverage to more services (`f813bd2`), but the devlog says none of the new services has been seen as a real prompt.

**Strengths**
- Real third-party agent captures (DeepSeek Harness, Qoder), not only the WardTrigger harness.
- Honest limits: only `tccd` prompts, the Chrome local-network prompt is not covered, multi-display placement is approximate.
- Accessibility is built in and tested.

**Areas for improvement** (ranked by points per hour)
1. Add a short "first run on a clean Mac" section: toolchain, `scripts/run_ward.sh`, what the menu bar shows, how to trigger a prompt. About 45 minutes, +0.5.
2. Footnote the personal paths in the README before/after tables (`/Users/iolaire/Desktop`, `/Volumes/Gold/Vegrún`, lines 79 to 88) as captured values. 10 minutes.
3. Say why the Qoder capture shows `swift-frontend -interpret` and not a readable command. A technical note exists in `docs/pitch.md`; surface one line in the README. 10 minutes.

### Technological Implementation (8.5/10)

| Kiro feature | Present? | Evidence | Gap |
|---|---|---|---|
| Specs | Yes, 7 | `.kiro/specs/{ward-trigger,ward-app,castle-keep-visual-theme,hud-placement-and-menubar-theme,hud-plain-language-copy,permission-capture-framework,darwin-tcc-mcp-server}`, each with requirements, design, tasks. Specs map to commits (`d46f055` ward-app spec; `a63efa2` plain-language spec, then `e17fdc1` and `2c548c5` implementation) | `ward-app/tasks.md` has 5 unticked lines (deferred follow-up, reasons recorded). The `f813bd2` TCC-service expansion has no spec and no new tests |
| Steering | Yes, 9 | `.kiro/steering/`: Darwin interop, memory safety, log parsing, security boundaries, HUD design, testing, coding standards, MCP usage, project. Visible effect: no force-unwraps found in `GatekeepersWard/`, largest source file 301 lines, `///` docs, non-activating `NSPanel` test passes | The write-up does not explain the inclusion mode chosen per file |
| Hooks | Yes, 6 | `.kiro/hooks/*.json`: build-test gate (PostTaskExec), palette check and standards lint (command), raw-pointer review, security guard, spec-first nudge (agent). Scripts in `scripts/hooks/` | `KIRO_USAGE.md` says no hook catch is worth claiming. A single logged catch would strengthen it |
| MCP | Yes, 1 custom | `.kiro/tools/mcp_darwin_server.py` with header search, struct parser, TCC registry; 6 Python test files (55 pass, 1 skipped per the write-up, not re-run here); `darwin-tcc-docs` in `.kiro/settings/mcp.json`. README has venv setup | No logged bug the server prevented. The config points at a gitignored venv, so a judge must follow the README to start it |
| Property-based testing | Yes, partly | Seeded random-input tests on the `KERN_PROCARGS2` parser (`ParseProcArgsBufferTests`) and the NDJSON parser (`TCCEventParserTests`), plus placement and alert-matching properties. Hypothesis on the Python side | Swift tests use a hand-rolled seeded RNG, with no shrinking. `ParseProcArgsBufferTests.swift:46` still calls `UInt8.random` without the seeded generator, so that test is not reproducible. The write-up admits no Swift parser bug was found by PBT |
| Powers | Yes, 1 | `swift-expert` used for the Swift 6 migration (devlog 2026-11-12) | No quoted output |
| Custom agents | No | None in `.kiro/`; the write-up says so | Not needed. Three agent-type hooks fill a similar role |
| Kiro IDE vs CLI vs Web vs Crew | Yes | `KIRO_USAGE.md` section "Kiro IDE, CLI, Web, Crew": IDE for structured features, CLI for real-prompt runs, Crew for the demo video; no Web use | Claims rest on devlog bylines |
| Experimentation | Yes | Devlog covers the macOS 27 log format fix, "First live test, four fixes", art licensing checks, capture-framework measurements, deferred multi-display placement | Covered in the write-up |
| Prompts | Yes | `.kiro/prompts/code-review-hackathon.md` drives this review; scores recorded in git (30 to 37) | None |

**Strengths**
- Specs, steering, hooks, MCP, a power and a reusable review prompt all appear and tie to code or commits.
- Steering is enforced by scripts (lint, palette check, security guard), not only written down.
- 169 Swift tests pass, and the write-up avoids overclaiming.

**Areas for improvement**
1. Seed `ParseProcArgsBufferTests.swift:46` with the existing `rng`. 5 minutes, removes a reproducibility flaw a judge could find.
2. Add one sentence to the write-up on the `f813bd2` work: it was done without a spec, which is an honest data point for the spec-vs-vibe comparison. 10 minutes.
3. Either add SwiftCheck (shrinking) or keep the current plain statement that the generators are hand-written. About 1 hour for the library, +0.25.
4. Log one hook catch in the devlog next time one fires. No cost.

### Design (8/10)

**Justification.** The experience is coherent: a menu bar ghost with idle and alert states, a "not watching" badge when the watcher cannot run (devlog 2026-11-10), a floating HUD placed beside Apple's alert with a fallback, plain-language banner copy and risk reasons. `FortressHUDWindowTests` checks the panel is non-activating, floating, and never key or main, so Apple's dialog keeps focus. The palette is enforced by a hook. The theme explains function (lineage tree, spirits per process) instead of hiding it. Art is a vector set in `HUD/Art/`, disclosed as AI-assisted.

**Strengths**
- Focus safety is tested, not just claimed.
- Graceful states: watcher off, process exited, alert not found.
- The `hud-plain-language-copy` spec came from a usability finding.

**Areas for improvement**
1. `docs/screenshots/` holds one image. Add idle ghost, risk-tagged HUD and not-watching badge to the README. 30 minutes, +0.25.
2. Placement depends on macOS 27.x window owner and layer names and uses the main display (README known limits say so). Multi-display placement is deferred, which is a visible gap on a two-monitor Mac. Keep it documented.

### Innovation / Idea (8/10)

**Justification.** The combination is unusual: read `KERN_PROCARGS2` and the process tree while `tccd` holds the requesting thread, triggered by the TCC subsystem's own log lines, with no Endpoint Security client, no system extension, no SIP change and no restricted entitlement. The tools the README names are firewall-focused (Little Snitch), binary-authorization-focused (Santa) or manual (`log stream`). None of them is described as showing the command behind a TCC prompt. The idea targets a new problem (agent-driven prompts) when Apple is itself changing the controls. "Inform, don't intercept" is a deliberate choice.

**Strengths**
- The pause-at-the-prompt insight removes the race that normally defeats inspection of short-lived commands.
- Zero-entitlement architecture is easy to explain and to verify in code.

**Areas for improvement**
1. Lead the Devpost text with the pause insight. 15 minutes.
2. State what the tool cannot see: a process that exits before the log line arrives, and prompts outside `tccd`. README "Known limits" covers most of this; repeat it in the Devpost text. 10 minutes.

### Presentation (6.5/10)

**Justification.** The video is public on YouTube at 179 seconds, uses human narration, and is built from real captures with the Remotion source in the repo. The README has an elevator pitch, a problem statement, before/after tables, a comparison table, team bios and a link to the video. Gaps: no Devpost text exists in the repo; the video is a composition of captured clips, so end-to-end operation is shown through recordings and not one continuous screen take (I did not watch the video frame by frame); 179 s leaves almost no margin if a platform measures the length differently; and the README does not state the video's length.

**Strengths**
- Copy is plain and specific; the README opens with the problem and the audience.
- Real captures instead of mock-ups, and a human voice.
- The team section and "How we built this together" give the story a face.

**Areas for improvement**
1. Confirm on the YouTube page that the video plays to the end, that there is no Content ID notice, and that the end card carries the third-party-names line. 15 minutes, protects a hard requirement.
2. Draft the Devpost text now (problem, audience, features, how Kiro was used, link to `docs/KIRO_USAGE.md`), reusing README text. 1 hour, +0.5.
3. If a re-cut is possible, trim 5 to 10 seconds for safety and make sure a `.kiro` walkthrough (specs, steering, hooks, MCP) appears. 1 to 2 hours, +0.5 to +1.
4. Add 2 or 3 README screenshots (see Design). 30 minutes.

## Bonus Prize Eligibility

| Prize | Eligible? | Missing items |
|---|---|---|
| Best Demo | Possible | Needs a top-10% overall score; the public video now exists. Presentation is the lever |
| Bonus Blog Prize | Not yet | No post found in the repo. `docs/pitch.md` plans a Dev.to post. Needs a public third-party post, stated as written for Kiroween 2026, published in the Submission Period, URL in the submission |
| Social Blitz Prize | Not yet | No post found. Must start with `#KiroweenHackathon26`, share a favorite thing about Kiro and how it changed development, URL in the submission |
| Best Ghost of Kiroween Past | Unknown | Only if a team member registered for Kiroween 2025 (Devpost verifies). Nothing in the repo says either way |
| Best Student Project | Unknown | Only if every member is a student; README bios do not say. Needs LinkedIn, student emails, year, degree, school |
| Best Startup Project | No evidence | Only if a founder; needs LinkedIn and a startup website |
| Best Kiro Crew App | No | Needs a separate public repo for a Kiro Crew app created in the Submission Period; none exists |

A project wins one Overall or one Category prize, not both, but any number of bonus prizes.

## Summary

**Top Strengths:**
- A working, tested product: 169 passing tests, a Swift 6 strict-concurrency build, no force-unwraps in `GatekeepersWard/`, and a non-activating panel verified by a test.
- Broad Kiro use that ties to commits (7 specs, 9 steering files, 6 hooks, custom MCP server, a power, a review prompt), with a write-up that states its own limits.
- A clear problem, current "why now" evidence, honest limits, and real before/after captures from third-party agents.
- Zero-entitlement architecture that is novel and easy to explain.

**Critical Issues (disqualification or major score risk):**
- The `origin/Kiroween2026` branch is one commit behind `main` (`f8cb5b7` vs `5143450`), and the missing commit adds the YouTube link. The README Quick Start clones `-b Kiroween2026`, so a judge following it gets a README without the video link. Push the same commit to both branches, or point everything at `main`. GitHub reads the license from the default branch (`main`), which is correct today.
- The video is 179 s against a 180 s limit. Any platform rounding or a differing measure could make it ineligible. Check the final upload and consider a trim.
- No Devpost text in the repo. Without it the "text description" requirement rests on the form alone.

**Prioritized Recommendations (highest score gain per effort first):**
1. Reconcile the `Kiroween2026` and `main` branches and the README clone command. 10 minutes.
2. Check the YouTube page for full playback, no Content ID claim, and the third-party-names line on the end card. 15 minutes.
3. Draft and submit the Devpost text, linking `docs/KIRO_USAGE.md`. 1 hour, +0.5.
4. Publish the blog post (Dev.to) and the `#KiroweenHackathon26` post, then add both URLs to the submission. 1 to 2 hours, bonus prizes.
5. Seed `ParseProcArgsBufferTests.swift:46`. 5 minutes.
6. Add 2 or 3 README screenshots and a clean-Mac first-run section. 1 hour, +0.5 to +0.75.
7. Footnote the personal paths in the README tables, and put "verified on macOS 27.0.1 and 27.2.1" beside the "macOS 13+" claim in Tech Stack. 15 minutes.
8. If time allows, re-cut the video 5 to 10 seconds shorter with a `.kiro` walkthrough. 1 to 2 hours, +0.5 to +1.

**Hackathon Readiness:** Needs Work, close to Ready. The product and the repo are ready. The remaining work is submission paperwork (Devpost text, bonus posts), one branch mismatch, and a safety margin on the video length.
