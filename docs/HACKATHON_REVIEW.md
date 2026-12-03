# Kiroween 2026 Submission Review: Gatekeeper's Ward

Review date: 2026-11-30 (UTC)
Days until deadline (Dec 4, 2026 2:00 PM PT): about 4

Scope: `main` at `5ae7488`, which equals `origin/main` and `origin/Kiroween2026` (`git diff --stat` between them is empty). Verified in this run: `swift build` completes, `swift test` passes (169 tests in 23 suites), `gh repo view` reports PUBLIC with `apache-2.0` detected, `git ls-files .kiro` lists the committed tree, and the YouTube page reports `lengthSeconds: 179` and `isUnlisted: false`. Not verified: that the hooks fire in Kiro IDE on a fresh install, behavior on any macOS other than 27.x, the Devpost form itself, and the video frame by frame. The team reports (not independently verified by this review) that the YouTube page was checked for full playback, no Content ID notice, and the third-party-names line on the end card.

## Overall Score: 39/50

| Criterion | Score |
|---|---|
| Potential Impact | 8 |
| Technological Implementation | 8.5 |
| Design | 8 |
| Innovation / Idea | 8 |
| Presentation | 6.5 |
| **Total** | **39 / 50** |

This review replaces the earlier 2026-11-30 run, and the score is unchanged. Since that run, commit `5ae7488` closed three of its findings: `Kiroween2026` and `main` now match, `ParseProcArgsBufferTests` uses the seeded RNG at line 46, and the README has a "First run on a clean Mac" section. Presentation is still the weakest criterion. The remaining risk is submission paperwork and a video that is 1 second under the limit.

## Stage One: Category and Kiro Fit

**Pass.** Chosen category: **Frankenstein**. The project stitches together `sysctl(KERN_PROCARGS2)` and `proc_pidinfo` (old Darwin APIs), Unified Log NDJSON streaming, SwiftUI and AppKit, and current agentic-IDE workflows. The README, `docs/pitch.md` and `docs/devpost.md` make that argument. Costume Contest would also fit the Castle Keep UI, but Frankenstein is the stronger story. Kiro use is broad and visible in git: 7 specs, 9 steering files, 6 hooks, a custom MCP server, a power and a review prompt. `docs/KIRO_USAGE.md` says plainly what was not used (custom agents, Kiro Web). Risk of an "insufficient use of Kiro" disqualification is low.

## Hard Requirements

| Requirement | Status | Evidence |
|---|---|---|
| Public GitHub repo | Pass | `gh repo view`: `visibility: PUBLIC`, `github.com/iolaire/TheGatekeepersWard` |
| License at root, detected by GitHub | Pass | `licenseInfo.key: apache-2.0`; stock `LICENSE` (11,358 bytes), copyright in `NOTICE` |
| `/.kiro` committed, not ignored | Pass | `git ls-files .kiro`: 6 hooks, `prompts/`, `settings/mcp.json`, 7 spec folders, 9 steering files, MCP server source and tests. `.gitignore` excludes only `.kiro/sessions/` and `.kiro/tools/.venv/` |
| Source, assets, build and run instructions | Pass | README Quick Start and "First run on a clean Mac" (toolchain, `scripts/run_ward.sh`, ghost states, trigger a prompt, reset). Build and 169 tests pass here. 350 tracked files, none under `node_modules`, largest 3.2 MB. The Quick Start clones `-b Kiroween2026`, which now matches `main` |
| Built in Submission Period | Pass | First commit 2026-11-05, 62 commits (51 iolaire, 11 Dharshaneshwaran), none before Oct 30. No pre-existing code to disclose |
| Runs as depicted | Partly verified | Tests pass. Real captures in `docs/demo/assets/deepseek-harness/` and `qoder/`. Only macOS 27.0.1 and 27.2.1 are evidenced; the README says macOS 13+ and admits older releases are not run live |
| Demo video: under 3 min, public YouTube, on a Mac, no copyrighted music or third-party trademarks | Pass, thin margin | `https://youtu.be/1EMG6NQ29YA` is public, 179 s. That is 1 second under the limit. Human voiceover, no music. It shows "DeepSeek Harness" and "Qoder" windows as nominative samples, covered by the README disclaimer, `NOTICE` and `docs/ai-asset-licensing.md` |
| Text description of features | Pass | `docs/devpost.md` (211 lines) has pitch, inspiration, features and links. It must be pasted into the Devpost form |
| Write-up on how Kiro was used | Pass | `docs/KIRO_USAGE.md` (111 lines) answers each rules question and says where the record is thin. Link or paste it into the form |
| Category selected | Pass | Frankenstein, argued in README, `docs/pitch.md`, `docs/devpost.md` |
| Team of 3 or fewer, one Representative | Pass | 2 members; Representative Iolaire McFadden (`docs/devpost.md`, README). Must match the Devpost form |
| English | Pass | All materials in English |
| Third-party IP, dependencies licensed | Pass, with an item to confirm | No external Swift dependencies. Python dependencies (`mcp`, `pycparser`, `hypothesis`, `pytest`) are permissive. AI art provenance is in `docs/ai-asset-licensing.md`. Mood-board JPGs in `docs/Planning/Styles/` (about 8 MB) are not needed to build; confirm their provenance is covered by that doc |

## Stage Two Scoring

### Potential Impact (8/10)

**Justification.** The problem is specific and real: a TCC prompt names the app, not the command. The pipeline is complete: `TCCWatcher` streams `log stream`, `TCCEventParser` attributes the prompt to a PID, `ProcessInspector` reads argv, cwd and lineage, a risk tagger flags risky arguments, and the HUD shows the result. README "Why Gatekeeper's Ward Matters" has same-machine before/after captures with real values from third-party agents. The "Why now" section ties the tool to Apple's macOS 27.3 beta 2 permission changes and public concern about agents reading `.env` files, and the devlog says the Apple claim rests on published descriptions, not a test. The limit ("we inform, we don't intercept") is clear. Reduce Motion and VoiceOver labels exist (`GateBanner.swift`, `MenuBarController.swift`, `HUDSectionTests`). The new TCC services in `f813bd2` have not been seen as real prompts.

**Strengths**
- Real captures from DeepSeek Harness and Qoder, not only the WardTrigger harness.
- Honest limits: only `tccd` prompts, no Chrome local-network prompt, approximate multi-display placement.
- Accessibility is built in and tested.
- The clean-Mac first-run section now exists.

**Areas for improvement** (ranked by points per hour)
1. Footnote the personal paths in the README before/after tables as captured values. 10 minutes.
2. Say in one README line why the Qoder capture shows `swift-frontend -interpret` and not a readable command. 10 minutes.
3. Put "verified on macOS 27.0.1 and 27.2.1" next to the "macOS 13+" claim in the Tech Stack line and the Devpost table. 5 minutes.

### Technological Implementation (8.5/10)

| Kiro feature | Present? | Evidence | Gap |
|---|---|---|---|
| Specs | Yes, 7 | `.kiro/specs/{ward-trigger,ward-app,castle-keep-visual-theme,hud-placement-and-menubar-theme,hud-plain-language-copy,permission-capture-framework,darwin-tcc-mcp-server}`. Specs map to commits (`d46f055` ward-app spec; `a63efa2` plain-language spec, then `e17fdc1` and `2c548c5`) | `ward-app/` has no `.config.kiro`. 5 task lines are unticked (deferred, reasons recorded). The `f813bd2` TCC-service expansion has no spec |
| Steering | Yes, 9 | `.kiro/steering/`: Darwin interop, memory safety, log parsing, security boundaries, HUD design, testing, coding standards, MCP usage, project. Effect is visible: no force-unwraps found in `GatekeepersWard/`, largest source file 301 lines, `///` docs, a non-activating `NSPanel` test | The write-up does not explain the inclusion mode chosen per file |
| Hooks | Yes, 6 | `.kiro/hooks/*.json`: build-test gate (PostTaskExec), palette check, standards lint, raw-pointer review, security guard, spec-first nudge. Scripts in `scripts/hooks/`. The spec-first nudge and the security guard both fired during this review | No logged hook catch that changed code |
| MCP | Yes, 1 custom | `.kiro/tools/mcp_darwin_server.py` (header search, struct parser, TCC registry), 6 Python test files, `darwin-tcc-docs` in `.kiro/settings/mcp.json`, built spec-first | No logged bug the server prevented. Config points at a gitignored venv, so a judge must follow the README to start it |
| Property-based testing | Yes, partly | Seeded random-input tests on the `KERN_PROCARGS2` parser (`ParseProcArgsBufferTests`) and the NDJSON parser (`TCCEventParserTests`), plus placement and alert-matching properties. Hypothesis on the Python side. `ParseProcArgsBufferTests` line 46 now uses `SeededRNG` | Hand-rolled generators, no shrinking. The write-up admits PBT found no Swift parser bug |
| Powers | Yes, 1 | `swift-expert` for the Swift 6 migration (devlog 2026-11-12) | No quoted output |
| Custom agents | No | None in `.kiro/`; the write-up says so | Three agent-type hooks fill a similar role |
| IDE vs CLI vs Web vs Crew | Yes | `KIRO_USAGE.md`: IDE for specs and hooks, CLI for real-prompt runs, Crew for the demo video, no Web | Claims rest on devlog bylines |
| Experimentation | Yes | Devlog: macOS 27 log format fix, "First live test, four fixes", art licensing checks, capture-framework measurements, deferred multi-display placement | None |
| Prompts | Yes | `.kiro/prompts/code-review-hackathon.md` drives this review; scores recorded in git (30 to 37, now 39) | None |

**Strengths**
- Specs, steering, hooks, MCP, a power and a reusable review prompt all tie to code or commits.
- Steering is enforced by scripts (lint, palette check, security guard), not only written down.
- 169 Swift tests pass, and the write-up does not overclaim.

**Areas for improvement**
1. Add one sentence to the write-up on `f813bd2` (done without a spec). It is an honest data point for the spec-vs-vibe comparison. 10 minutes.
2. State the steering inclusion mode per file in `KIRO_USAGE.md`. 15 minutes.
3. Log one hook catch in the devlog when one fires. No cost.
4. Optional: SwiftCheck for shrinking, about 1 hour, +0.25. Otherwise keep the plain statement that generators are hand-written.

### Design (8/10)

**Justification.** The experience is coherent: a menu bar ghost with idle and alert states, a "not watching" badge when the watcher cannot read the log, a floating HUD placed beside Apple's alert with a fallback, plain-language banner copy and risk reasons. `FortressHUDWindowTests` checks the panel is non-activating, floating, and never key or main, so Apple's dialog keeps focus. A hook enforces the palette. The theme explains function (lineage tree, a spirit per process) instead of hiding it. Art is a vector set in `HUD/Art/`, disclosed as AI-assisted.

**Strengths**
- Focus safety is tested, not just claimed.
- Handled states: watcher off, process exited, alert not found.
- The `hud-plain-language-copy` spec came from a usability finding.

**Areas for improvement**
1. `docs/screenshots/` holds one image. The README does embed several captures from `docs/demo/assets/`, but add idle ghost and not-watching badge shots. 30 minutes, +0.25.
2. Multi-display placement is deferred and uses the main display. Keep it documented.

### Innovation / Idea (8/10)

**Justification.** The combination is unusual: read `KERN_PROCARGS2` and the process tree while `tccd` holds the requesting thread, triggered by the TCC subsystem's own log lines, with no Endpoint Security client, no system extension, no SIP change and no restricted entitlement. The tools the README compares against are firewall-focused (Little Snitch), binary-authorization-focused (Santa) or manual (`log stream`). None is described as showing the command behind a TCC prompt. The target problem, agent-driven prompts, is new. "Inform, don't intercept" is a deliberate choice.

**Strengths**
- The pause-at-the-prompt insight removes the race that normally defeats inspection of short-lived commands.
- The zero-entitlement architecture is easy to explain and to verify in code.

**Areas for improvement**
1. Lead the Devpost text with the pause insight. 15 minutes.
2. Repeat the "cannot see" limits (a process that exits before the log line, prompts outside `tccd`) in the Devpost text. 10 minutes.

### Presentation (6.5/10)

**Justification.** The video is public on YouTube at 179 s, has human narration, and is built from real captures with the Remotion source in the repo. The README has an elevator pitch, problem statement, before/after tables, a comparison table, team bios, the video link and its length (2:59). `docs/devpost.md` holds a full draft. Gaps: the video is a composition of captured clips, so end-to-end operation is shown through recordings and not one continuous screen take; 179 s leaves almost no margin; I could not confirm a `.kiro` walkthrough in the video; and no blog or social post exists.

**Strengths**
- Copy is plain and specific; the README opens with the problem and audience.
- Real captures instead of mock-ups, and a human voice.
- The team section gives the story a face.

**Areas for improvement**
1. Done by the team (reported, not independently verified here): playback to the end, no Content ID notice, third-party-names line on the end card.
2. Paste `docs/devpost.md` into the form and link `docs/KIRO_USAGE.md`. 30 minutes.
3. If a re-cut is possible, trim 5 to 10 seconds and include a `.kiro` walkthrough (specs, steering, hooks, MCP). 1 to 2 hours, +0.5 to +1.
4. Add idle ghost and not-watching screenshots to the README. 30 minutes.

## Bonus Prize Eligibility

| Prize | Eligible? | Missing items |
|---|---|---|
| Best Demo | Possible | Needs a top-10% overall score. The public video exists; Presentation is the lever |
| Bonus Blog Prize | Not yet | No post found. `docs/pitch.md` plans a Dev.to post. Needs a public third-party post, stated as written for Kiroween 2026, published in the Submission Period, URL in the submission |
| Social Blitz Prize | Not yet | No post found. Must start with `#KiroweenHackathon26`, share a favorite thing about Kiro and how it changed development, URL in the submission |
| Best Ghost of Kiroween Past | Unknown | Only if a member registered for Kiroween 2025 (Devpost verifies). Nothing in the repo says either way |
| Best Student Project | Unknown | Only if every member is a student; bios do not say. Needs LinkedIn, student emails, year, degree, school |
| Best Startup Project | No evidence | Only if a founder; needs LinkedIn and a startup website |
| Best Kiro Crew App | No | Needs a separate public repo for a Kiro Crew app created in the Submission Period; none exists |

A project wins one Overall or one Category prize, not both, but any number of bonus prizes.

## Summary

**Top Strengths:**
- A working, tested product: 169 passing tests, a Swift 6 strict-concurrency build, no force-unwraps in `GatekeepersWard/`, and a non-activating panel verified by a test.
- Broad Kiro use that ties to commits (7 specs, 9 steering files, 6 hooks, custom MCP server, a power, a review prompt), with a write-up that states its own limits.
- A clear problem, current "why now" evidence, honest limits, and real before/after captures from third-party agents.
- A zero-entitlement architecture that is novel and easy to explain.

**Critical Issues (disqualification or major score risk):**
- The video is 179 s against a 180 s limit. A platform that rounds or measures differently could make it ineligible. Check the final upload and consider a trim.
- The Devpost form is not yet filled in from `docs/devpost.md` and `docs/KIRO_USAGE.md`. The form is what judges read first.
- No blog or social post exists, so the Blog and Social Blitz prizes are currently out of reach.

**Prioritized Recommendations (highest score gain per effort first):**
1. Done by the team: YouTube page checked for full playback, no Content ID claim, and the third-party-names line on the end card.
2. Fill in the Devpost form from `docs/devpost.md`, link `docs/KIRO_USAGE.md`, and confirm the Representative name matches. 30 minutes.
3. Publish the Dev.to blog post and the `#KiroweenHackathon26` post, then add both URLs to the submission. 1 to 2 hours, bonus prizes.
4. Footnote the personal paths in the README tables, and put the verified-on macOS versions beside "macOS 13+". 15 minutes.
5. Add one sentence on `f813bd2` (no spec) and the steering inclusion modes to `KIRO_USAGE.md`. 25 minutes.
6. Add idle ghost and not-watching screenshots to the README. 30 minutes.
7. If time allows, re-cut the video 5 to 10 seconds shorter with a `.kiro` walkthrough. 1 to 2 hours, +0.5 to +1.

**Hackathon Readiness:** Needs Work, close to Ready. The product and the repo are ready. What remains is the Devpost form, the bonus posts, and a safety margin on the video length.
