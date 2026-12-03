# Gatekeeper's Ward

**Kiroween Hackathon 2026 · Frankenstein category**

*Know who knocks before you drop the gates.*

Iolaire McFadden (Team Representative) · Dharshaneshwaran D

| | |
|---|---|
| Repository | https://github.com/iolaire/TheGatekeepersWard/tree/Kiroween2026 (branch `Kiroween2026`, public, Apache 2.0) |
| Demo video | https://youtu.be/1EMG6NQ29YA (2:59) |
| Platform | macOS 13+ target; verified on macOS 27.0.1 and 27.2.1 ("Golden Gate") |

## Elevator pitch

Gatekeeper's Ward is a macOS menu bar app that explains Apple's privacy prompts. When a tool, often one started by an AI coding agent, asks for your Documents folder, Contacts or microphone, a panel appears next to Apple's dialog. It shows which process is asking, the command it ran, its parent processes, and which of its arguments look like secrets or exfiltration tools. You still answer Apple's dialog. You just answer it knowing what is behind it.

## Inspiration

While brainstorming our project for the Kiroween Hackathon 2026, we looked for the scariest thing on a Mac today. We settled on a privacy prompt we had both seen too often: an AI coding agent asking for access far beyond its project folder. Why does my editor need my Contacts? Why does an agent harness want my Desktop? The dialog names the app but not the command behind it, so you click Allow in the dark. That felt like the right monster for Kiroween.

AI coding agents such as Cursor, Claude Code and Kiro run shell commands on our machines all day. Sometimes one of those commands touches a folder that macOS protects, and the system stops everything with a dialog like this:

> "Cursor" would like to access files in your Documents folder.

The dialog cannot tell you whether the request came from a harmless `grep` over a README or from `rg "AWS_SECRET" ~/Documents/prod.env`. Most people click Allow because they want the agent to keep working. We wanted that click to be an informed one.

The timing matters. On November 16, 2026, Apple previewed tighter controls in macOS 27.3 beta 2, including folder-limited Full Disk Access and "ask every time". Those controls decide how much access an app can hold. Based on the published descriptions, the prompts still name the app and not the command. "Ask every time" will put more prompts in front of users, and without the command behind each one, more prompts mean more blind clicks.

## What it does

Gatekeeper's Ward watches the macOS privacy subsystem (TCC, short for Transparency, Consent and Control). When a prompt fires, it inspects the process that triggered it and shows a panel, the Fortress HUD, beside Apple's dialog.

The HUD shows:

- **A plain-language title.** "A spirit is knocking at your Documents Vault", followed by the same sentence Apple's dialog shows and the app's own stated reason, read from its `Info.plist`.
- **The lineage.** The chain from the app you launched down to the process that is asking, for example `DeepSeek Harness → bash → ls`.
- **The executed command.** The full argument list and the working directory.
- **Risk tags.** Arguments that point at credential files (`.pem`, `.env`, `id_rsa`), secret paths (`.aws`, `.ssh`), network tools (`curl`, `nc`) or encoding tools (`base64`, `xxd`) are flagged in red, with one line explaining why each category matters.
- **Which button is which.** The HUD has no buttons of its own. It repeats Apple's choices as labels ("Lower Portcullis" for Don't Allow, "Let Spirit Pass" for Allow). The decision stays with Apple's dialog.

A ghost in the menu bar wakes up and raises a lantern while a prompt is open, and its menu lists the last ten requests. If the log stream cannot be read, the icon shows a red badge, so the user is never told they are protected when they are not.

### Tested with real AI tools

The repository contains before and after captures from real AI tools on a real Mac:

- **DeepSeek Harness asks for the Desktop folder.** Apple shows only `"DeepSeek Harness" would like to access files in your Desktop folder.` The HUD shows the lineage `DeepSeek Harness → DeepSeek Harness → bash → ls` and the command `ls -1 ~/Desktop`.
- **The same prompt with a risky command.** The agent ran `wc -c` on a `.env.prod.example` file in Documents. Apple's dialog reads the same as for a harmless command. The HUD tags the path as a CREDENTIAL FILE and marks the spirit "Suspicious Spirit at the Gate".
- **Qoder asks for the Microphone.** The agent ran a `swift -e` one-liner, so the command shown is the compiler (`swift-frontend`), which is harder to read. The lineage `Qoder → zsh → swift-frontend` still shows where it came from.

## How we built it

### Pipeline

`log stream` (NDJSON) → event parser and correlator → process inspector → risk tagger → Fortress HUD and menu bar

1. **Watch.** A `TCCWatcher` actor runs `/usr/bin/log stream` filtered to `com.apple.TCC` in NDJSON form. It rebuilds whole lines from arbitrary chunks and restarts the subprocess with backoff (2 s doubling to 60 s) if it dies.
2. **Parse.** `TCCEventParser` reads each JSON line and matches `eventMessage` against the Ventura, Sonoma and macOS 27 wordings. Unknown services are kept as `.unknown(key)`, never dropped.
3. **Inspect.** `ProcessInspector` reads the arguments with `sysctl(KERN_PROCARGS2)`, the binary with `proc_pidpath`, the working directory with `proc_pidinfo`, and walks parent PIDs to build the lineage. If the process has exited or belongs to another user, it returns a partial snapshot instead of failing.
4. **Show.** A non-activating floating `NSPanel` hosts the SwiftUI card. It never becomes key or main, so focus stays on Apple's dialog.

The timing works because `tccd` holds the requesting thread while its dialog is open. The process stays in the process table, so an ordinary app can read it for as long as the user is looking at the prompt. Tools that want to see short-lived commands usually need Apple's Endpoint Security framework, which requires a restricted entitlement and a system extension. The prompt itself gives us the window instead.

### What we deliberately did not do

| Constraint | Why |
|---|---|
| No kernel extension or SIP bypass | A security tool that weakens the system it protects is not trustworthy. |
| No restricted entitlements | Anyone can build it from source with a standard toolchain. |
| No reading or writing the app's TCC database | The log stream carries what we need; the database is SIP-protected. |
| No clicking Apple's dialog | The dialog runs in a secure session, and the choice belongs to the user. |
| No Screen Recording or Accessibility permission | The HUD finds Apple's dialog from the window list by owner and layer, never by window title. |
| No arguments written to disk | History is in memory only, capped and clearable. |

### Stack

Swift 6 in strict-concurrency mode, SwiftUI and AppKit, Darwin system calls, the macOS Unified Log, and Swift Testing. A small Python MCP server supports development (see below). The Swift package has no third-party dependencies. The demo video was assembled with Remotion from real screen captures, with human narration.

## How we used Kiro

The full write-up, with a file or commit behind each claim, is at https://github.com/iolaire/TheGatekeepersWard/blob/main/docs/KIRO_USAGE.md. The day-by-day record, including failures, is at https://github.com/iolaire/TheGatekeepersWard/blob/main/docs/devlog.md.

### Kiro IDE, CLI and Crew

- **Kiro IDE** is where specs, steering and hooks live and run.
- **Kiro CLI** was a second host and a test subject. We verified the Ward live from a Kiro CLI session in Zed, which mattered because the app has to attribute a prompt to a child process started by an agent.
- **Kiro Crew** was used for the demo video work: the Remotion draft, voice-over timing and narrative rewrite.

### Specs

We wrote seven specs in `.kiro/specs/`, each with requirements, a design and a task list. 296 of 301 task lines are ticked; the other 5 are one group of deferred follow-ups.

| Spec | Scope |
|---|---|
| `ward-trigger` | Test harness that fires real TCC prompts for 11 services. |
| `ward-app` | Watcher, inspector, HUD and menu bar. |
| `hud-placement-and-menubar-theme` | Placing the HUD beside Apple's dialog; color menu bar ghost. |
| `castle-keep-visual-theme` | Illustrated HUD and vector characters. |
| `hud-plain-language-copy` | Plain-language title and risk reasons. |
| `permission-capture-framework` | Scripted before and after captures of real apps, with TCC state snapshot and restore. |
| `darwin-tcc-mcp-server` | MCP server for Darwin headers and TCC service keys. |

Most specs were written before their code. `ward-app` was the exception: the runtime pipeline was first built on a branch, and the spec was written during review before merging. Reviewing that code against its own spec produced 11 follow-ups (concurrent prompts replacing each other, a ghost stuck in its alert pose, a restart loop with no backoff, and others). 7 are done and 4 are deferred with reasons. Work that started from a spec arrived with its acceptance criteria and tests already written; unspecced work needed a review pass to find what was missing.

### Steering

Nine steering files encode the rules we did not want to repeat in every prompt: Darwin C interop, raw-pointer safety, log-stream parsing across macOS versions, security boundaries, Swift standards (no force unwraps, files under about 300 lines), HUD design and testing strategy. Our main strategy was to pair every rule a machine can check with a hook or a test, so steering tells Kiro the rule and the check tells both of us when it is broken. The security steering also encodes the product's central decision, "we inform, we don't intercept".

### Hooks

Six hooks in `.kiro/hooks/`: a build-and-test gate after each spec task, a Swift standards lint, a palette check that flags colors outside the approved set, a security-boundary guard that runs before each write, a raw-pointer review on saves under `Core/`, and a nudge to check the spec before building. A git pre-commit hook runs `swift build` and `swift test`. The final tree has no force unwraps in the app sources.

### MCP server

We wrote `darwin-tcc-docs`, a Python MCP server in `.kiro/tools/`, from its own spec. It exposes `get_darwin_struct`, `search_darwin_headers` and `lookup_tcc_service`, reading the real macOS SDK headers and a TCC service registry. Kiro used it to check struct layouts, constants and `kTCCService*` keys instead of recalling them from memory, which matters in C-level interop where a wrong offset fails silently. It has 55 passing tests.

### Powers

We used the `swift-expert` power to move the package to Swift 6 language mode with complete concurrency checking. It read the build settings first, then took us through three passes (targeted, complete, Swift 6), building and testing after each. It found three real issues: a SIGTERM handler calling main-actor code from a nonisolated block, non-`Sendable` global values in WardTrigger, and a test helper mutating a captured array across threads.

### Property-based testing

The Swift suite has 169 tests in 23 suites, all passing on our development Mac. Property tests cover the `KERN_PROCARGS2` parser with arbitrary byte buffers, the NDJSON parser with random JSON and non-JSON input, line rebuilding under random chunking, HUD placement geometry, and alert-window matching. Seeded generators keep failures reproducible.

In Python, Hypothesis tests on the capture framework found real bugs: `INSERT OR REPLACE` silently replacing stored NULLs with column defaults, mishandled empty blobs and int64 limits, and a doubled `kTCCService` prefix. For the two Swift parsers, property tests did not find a crash; they confirm that arbitrary bytes and strings cannot crash the inspector or the log pipeline.

Ordinary tests caught design problems too. Pixel tests found that the first "not watching" badge ran past the icon's edge and covered one of the ghost's eyes. A height test showed the worst-case HUD at 704 pt, over its budget, which led us to move the master app beside the lineage heading.

### Custom agents

We did not create custom agents. Three of our hooks run an agent prompt on an event, which works like a small single-purpose reviewer, and `.kiro/prompts/code-review-hackathon.md` is a reusable prompt that scores the repository against the hackathon rules. We re-ran it after each milestone (scores 30 to 37 out of 50 are in git history), and each run drove follow-up work.

## Who built what

Two builders in two time zones, Arlington, Virginia and Bengaluru, India, working with Kiro. The git history on the `Kiroween2026` branch has 49 commits from Iolaire and 11 from Dharshaneshwaran.

**Iolaire McFadden** (Team Representative):
- Set up the project, the planning docs, the Apache 2.0 license, and the steering files.
- Wrote the `darwin-tcc-docs` MCP server and its spec.
- Built WardTrigger, the harness that fires real prompts for 11 TCC services.
- Added the Kiro hooks and security guardrails, and the hackathon review prompt.
- Wrote the `ward-app` spec and closed its review findings: prompt tracking, restart backoff, and the "not watching" badge.
- Built smart HUD placement, the color menu bar ghost and the Castle Keep visual theme.
- Led the Swift 6 migration with the `swift-expert` power.
- Built the permission capture framework and the real before and after captures with DeepSeek Harness and Qoder.
- Added seven more TCC services and tested on macOS 27.2.1.
- Produced the demo video.

**Dharshaneshwaran D:**
- Built the first working app: the menu bar app, the TCC watcher, the process inspector and the Fortress HUD.
- Found and fixed the macOS 27 log change, matching the child process to the prompt by `msgID` and falling back to the requesting PID.
- Wrote the `hud-plain-language-copy` spec, then built the plain-language banner title and the one-line reason for each risk category.
- Re-ran the hackathon review and brought the README in line with Swift 6 and the test count.
- Wrote the Devpost write-up.

We review each other's branches and merge them with `--no-ff`, so each person's commits stay in the history.

## Challenges

- **Getting macOS to prompt at all.** A binary run from a terminal inherits the terminal's permissions, so it never prompts. A prompt needed five things: launching through LaunchServices as its own app, usage-description keys in `Info.plist`, an ad hoc code signature, a foreground app, and the right operation (folder access is gated on listing a directory, not on `stat`). Each missing piece failed silently.
- **macOS 27 changed the log format.** The prompt line names only the responsible app, such as Cursor, not the child process that asked. The child's PID appears in an earlier attribution line with the same message ID. `TCCRequestCorrelator` joins the two; without it the HUD would show the parent and miss the command.
- **Placing the HUD without extra permissions.** Reading window titles would require Screen Recording permission. We recorded the dialog's window-server owner and layer on a live prompt and match on those instead, falling back to the top-right corner if no match is found.
- **Several prompts at once.** A `PromptTracker` keeps every open prompt by message ID, so answering the newest one brings back the previous one instead of hiding the HUD.
- **A design assumption that was wrong.** The capture framework assumed a per-user TCC database. On macOS 27.2.1 it does not exist, so we changed the design and recorded the finding.

## Accomplishments we're proud of

- The full path from log event to process forensics to on-screen panel works on a real Mac with zero special entitlements, tested on macOS 27.0.1 and 27.2.1.
- It works with real AI tools we did not write (DeepSeek Harness and Qoder), not only with our own test harness.
- The HUD tells the truth about its limits: it says when a process exited before inspection, when its origins are hidden, and when the watcher is down.
- WardTrigger fires real prompts for 11 TCC services on demand, which made the whole project testable and repeatable.

## What we learned

- TCC is easier to observe than its documentation suggests, but the log wording is not a stable interface. Parsers for it need fallbacks and recorded fixtures from real machines.
- Property tests pay off on code that reads raw bytes or stored data, where the inputs we would think to write by hand are the least likely to break it.
- Steering and hooks are most useful for rules that are easy to forget under deadline pressure, such as color tokens and security boundaries.

## Known limits

- Only prompts raised by `tccd` are covered. Chrome's local network prompt, for example, comes from the networking stack and writes no TCC log line.
- Older macOS releases are covered by the parser's Ventura and Sonoma wordings but have not been run live.
- HUD placement uses the main display, so on a multi-display Mac it can land on a different screen from Apple's dialog.

## What's next

- Capture Ventura and Sonoma logs to back the macOS 13+ target.
- Place the HUD on the same display as Apple's dialog.
- Optional rules, for example highlighting `curl | sh` patterns more strongly, while still leaving the decision to the user.
- A signed, notarized build and a Homebrew cask.

## Try it

Requires macOS 13+ (verified on macOS 27.0.1 and 27.2.1) and a Swift 6 toolchain (Xcode 16 or matching Command Line Tools).

```bash
git clone -b Kiroween2026 https://github.com/iolaire/TheGatekeepersWard.git
cd TheGatekeepersWard
swift test
scripts/run_ward.sh
touch ~/Documents/.ward_canary
scripts/run_ward_trigger.sh docs rg "AWS_SECRET" ~/Documents/prod.env
```

Stop the app with `scripts/run_ward.sh --stop`. Re-arm the first-prompt state with `scripts/reset_ward_trigger.sh`.

## Built with

swift · swiftui · appkit · darwin · sysctl · unified-log · swift-testing · python · mcp · hypothesis · remotion · kiro
