---
name: capture-evidence
description: Plan and capture before/after evidence for a change (screenshots, recordings, Mermaid flow diagrams, failing-then-passing tests, request transcripts, benchmarks) so a PR can prove it works. Use when the user asks for before/after screenshots, a recording, a diagram, or proof of a change, and when another skill (such as autopilot) needs evidence for a PR.
---

# capture-evidence

Reviewers trust what they can see. This skill decides what evidence a
change needs, captures "before" on the unchanged base and "after" on the
branch under identical conditions, and leaves the files ready for
`open-pr` to attach.

## 1. Plan

Classify the change and pick **every** row that applies:

| Change type | Verification (proof it works) | Evidence (proof for reviewers) |
|---|---|---|
| Visual web UI | Run the app; check mobile, desktop and wide-desktop viewports, in light and dark mode when the site supports both | Before/after screenshots via `agent-browser` |
| Interaction / animation / multi-step UX | E2E test of the interaction when the project has an E2E setup (Playwright, Cypress, Maestro, XCUITest) | Screen recording (before/after when the old behavior exists) |
| iOS / native app | Build and run on the iOS Simulator; XCTest/XCUITest when present | Simulator screenshots or recording, before/after |
| Flow / state machine / architecture / data flow | Unit or integration tests over each branch of the flow | Mermaid diagram of the flow (`pretty-mermaid`), before and after |
| Logic / bug fix | Unit test that fails on the base and passes with the fix (write it first) | Test name + failing-then-passing output |
| API / backend | Integration test; real request against the local server | Request/response transcript, recorded through the secret filter in "Secrets" |
| Performance | Benchmark or profile on base vs branch | Numbers table, same machine and conditions |
| Refactor (no behavior change) | Existing suite green; characterization tests where coverage is thin | Test output + explicit "no behavior change" statement |
| Data migration / schema | Run migration up and down locally against a disposable DB | Migration output; note rollback path |

- Prefer proof from an automated test over manual checking whenever the
  project has a test setup for that layer. Don't add a new test
  framework just for this.
- **Proof or permanent test.** Proving the change and adding to the CI
  suite are separate decisions. Commit a test only when it clears the
  repo's testing bar (its testing rules in `AUTOPILOT.md`, `AGENTS.md`,
  `CLAUDE.md`, or the contributing docs). With no such rule, commit it
  when it guards a realistic, user-facing regression that types, lint,
  and existing tests would miss. Otherwise the failing-then-passing run
  is still valid proof: save the test's source and both outputs under
  `.autopilot/captures/`, and delete the test from the tree before
  committing. A test the issue asks for is always committed.
- If a row applies but can't be done (no simulator, the app needs secrets
  you don't have), record it as a **Verification gap** with the reason.
  Never paper over it. For a device row, first look everywhere it could
  run (next section).
- Rank evidence the way `open-pr` does: screenshots or recordings when
  the change is visible; otherwise execution (the test that failed and
  now passes, or output that changed). Every row should end in a
  before → after pair.
- When only part of the table matters to the user (e.g. "just
  screenshots"), do that part.

### Where a device check can run

"This machine is Linux" is not a gap while a Mac is linked. In T3 Code,
`device_list` shows only this machine and its device hosts, so also call
`t3_environment_links`. When a linked machine can run the platform (a Mac
for iOS, iPadOS, and watchOS), delegate the check to it:

- Push the branch first (no PR needed), then `delegate_task` with that machine's
  `target.environmentId`, `isolation: "worktree"`, and a test-only brief.
  It sees only the brief, so the brief carries the rules:
  - the branch and head SHA to check out, the screens, states, and
    acceptance criteria, `device_open` for the simulator;
  - no code edits, commits, pushes, or comments;
  - "Shared simulators and devices" (section 3) in full, the caller's
    device and build locks, and no reading credential files
    ("Secrets");
  - change no tracked file (installs, Pods, and build output inside
    its worktree are fine), save captures under its worktree's
    `.autopilot/captures/`, delete only files it created, change no
    local database (no migrations, seeds, resets), and stop every
    server, Metro, emulator, or container (Colima, `supabase start`) it
    started before it returns;
  - return the absolute path of each capture.
- Its captures are on that machine. Copy them into this checkout's
  `.autopilot/captures/` (when the machine is reachable over SSH,
  `scp <host>:<path> .autopilot/captures/` with the paths it returned)
  and look at them yourself. Try that before publishing the PR. If they
  can't be brought over, report its written result and record the
  missing captures as a gap, saying what you tried.
- The check covers the head it ran on. When a later fix changes that
  platform's behaviour, delegate it again on the new head, or record a
  gap ("iOS checked on <sha>, before <fix>") that counts against
  merge-risk.
- For a web page in iOS Safari, use the Preview URL. If Vercel protects
  it, the simulator can't sign in: have the delegate build and serve that
  commit locally on its machine.
- **watchOS:** T3's device tools open only iOS and Android. Use `xcrun
  simctl` for the watch and its paired iPhone (boot, install, launch,
  `io <udid> screenshot`); that is this skill's standing instruction, for
  watchOS only. What `simctl` can't do, such as placing a complication on
  a watch face, is a **Verification gap**.

Record a gap only when no linked machine can run it or the delegate
failed, and say which you tried.

## 2. Where evidence lives

**Evidence never gets committed.** Everything goes under `.autopilot/`
(captures in `.autopilot/captures/`). The folder ignores itself, so git
config, `.git/`, and tracked files stay untouched. Before creating
anything there:

```bash
mkdir -p .autopilot/captures
[ -f .autopilot/.gitignore ] || printf '*\n' > .autopilot/.gitignore
```

Never write evidence anywhere else in the repo (not `captures/`,
`test-results/`, `screenshots/`, the repo root). Point tool output that
lands elsewhere by default into `.autopilot/` too (Playwright
`--output .autopilot/test-results`, and its HTML reporter's
`PLAYWRIGHT_HTML_REPORT=.autopilot/playwright-report`), unless the repo
already gitignores it.

## Secrets

Evidence must never put a credential in front of you or a reviewer.

- Copy gitignored env files (e.g. `.env.local`) with `cp`; never print,
  read, or summarize them, or any other credential file (`~/.npmrc`,
  `~/.config/gh`, keychains, cloud CLI configs). A brief for a delegate,
  trial, or test subagent says the same in its own words, since it
  doesn't see this file. When a tool needs a clean config, give it a
  throwaway one (`HOME="$(mktemp -d)"`, `npm_config_userconfig=/dev/null`)
  rather than inspecting the real one.
- Let the local server read its own credentials from its env. Don't put
  tokens, cookies, or API keys on a command line you write.
- Record request/response transcripts through a filter, so secrets are
  gone before you read the output. Save the result straight to the file:

  ```bash
  curl -sS -i <url> 2>&1 \
    | sed -E 's/^((authorization|proxy-authorization|cookie|set-cookie|x-api-key|x-auth-token)[^:]*):.*/\1: [redacted]/I' \
    | sed -E 's/("[^"]*(token|secret|password|api_?key|session)[^"]*"[[:space:]]*:[[:space:]]*)"[^"]*"/\1"[redacted]"/Ig' \
    > .autopilot/captures/api-after.txt
  ```

- If a request needs a credential you would have to read or type, don't
  make it: record a **Verification gap** and cover the path with a test.
- Before using a transcript, check it for anything token-shaped the
  filter missed (long random strings, JWTs, `sk_…`, `ghp_…`). If you find
  one, delete the file and record the gap instead.

Use whitespace-free names that pair up: `desktop-before.png` /
`desktop-after.png`, `mobile-before.png`, `flow-before.mp4`,
`flow-before.mmd`.

## 3. Local servers

Other agents and worktrees may be running dev servers at the same time,
so never assume a port belongs to this branch.

- Get the URL, never guess it: use the dev URL from project config
  (`AUTOPILOT.md` or an `## Autopilot` section in `AGENTS.md` /
  `CLAUDE.md`), or the URL the dev command prints once it's ready
  (Next.js `Local:`, Vite, portless, Expo). Don't hardcode
  `localhost:3000`. Use the `run` skill when unsure how to launch the app.
- Before starting a server, check whether its port is taken
  (`lsof -iTCP:<port> -sTCP:LISTEN`). If it is and you didn't start it,
  don't use it and don't kill it: start yours on a free port (`PORT=<n>`
  or the framework's `--port` flag).
- Never capture against a server you didn't start. After starting one,
  confirm it serves this checkout (the change is visible, or the
  process's cwd is this checkout) before trusting it.
- Test runners that reuse a running server (Playwright
  `reuseExistingServer`, Cypress `baseUrl`) can silently hit another
  worktree's app. When the default port is busy, point the runner at your
  own server (base URL env var or CLI flag) or run it with `CI=1` where
  that disables reuse, and say which.
- Stop every server, Metro bundler, and simulator you started when you're
  done. Leave everyone else's alone.

### Shared simulators and devices

A simulator, emulator, or device may hold the owner's real data: a
signed-in Apple Account, iCloud or CloudKit records, an installed app
with months of use. Test on one that holds only test data:

- Before installing, check the simulator. Signed in to a real account
  (Settings shows a name, or the app syncs real records): use another
  one, or create a throwaway (`xcrun simctl create`) and delete it when
  you're done. The app already installed (`xcrun simctl listapps`, `adb
  shell pm list packages`) on a simulator with only test data: reuse it
  as it is (an installed dev client with your Metro is fine), but don't
  reinstall over it or touch its data. Anything else (real data in the
  app, or the test needs a reinstall or new records): use another
  simulator or a throwaway.
- Erase or reset only a simulator this run created. Uninstall, reset
  app data, or add, edit, and delete records only in an install this
  run created, and never where a real account is signed in. Anything
  else: ask first. Data on another simulator can't be brought back.
- Leave a simulator the way you found it: no crash loop, no
  half-installed build, no system dialogs left open. One you broke and
  couldn't fix goes under **Harness problems** with its name.
- Save captures under `.autopilot/captures/` only, never a shared temp
  folder (`/var/folders/…/T`, `/tmp/shots`) where another run's files
  live, and delete only files you created.

## 4. Capture "before"

"Before" must come from the unchanged base.

- **Change not written yet** (e.g. autopilot): capture now, in the
  current checkout.
- **Change already on the branch or in the working tree**: don't stash,
  reset, switch branches, or add worktrees. Export a plain copy of the
  base to a folder on disk, outside the repo, which changes nothing in
  the repo. Not `/tmp`: it can be memory shared with every other run,
  and a copy with its dependencies fills it. Not inside the repo either:
  tools that scan the tree (Tailwind, bundlers) can treat it as part of
  the app, or skip it as ignored and build it wrong.

  ```bash
  mkdir -p ~/.autopilot/tmp
  before="$(mktemp -d ~/.autopilot/tmp/<repo>-before-XXXXXX)"
  git archive origin/<base> | tar -x -C "$before"
  ```

  Install dependencies there with the lockfile, copy the gitignored local
  files the app needs (see "Secrets"; copy, never symlink), run the app on
  a free port, capture into this checkout's `.autopilot/captures/`, then
  stop it and delete the temp folder. If production shows the base
  behavior and is reachable, it can be "before" instead; say so.

What to capture:

- **Web:** with `agent-browser` (load its core instructions with
  `agent-browser skills get core --full`), screenshot the exact screens
  and states the change touches, at mobile (390 px) and desktop (1280
  px) widths. Pass `screenshot` an absolute path: a relative one can land
  outside this checkout. For a bug, capture it reproducing. Also:
  - **Both color schemes** when the site supports light and dark mode
    (a `prefers-color-scheme` rule, a theme toggle, or `dark:` classes):
    capture each, set through the browser's color-scheme emulation,
    not by editing the page. Name them `desktop-dark-after.png`, etc.
    Themes, colors, borders, and anything else that styles a surface
    must look right in both.
  - **Wide desktop** (1920 px) when the change touches layout, spacing,
    or text that can wrap: a line that wraps although there's room, or
    a layout that stretches, only shows up there.
- **iOS:** on this machine or a linked Mac ("Where a device check can
  run"). In T3 Code, use the device tools (`device_list` →
  `device_open` → its `agent-device` command); elsewhere `xcrun simctl io
  booted screenshot` / `recordVideo`. Give every screenshot and
  recording an absolute path under `.autopilot/captures/`: without one,
  `agent-device` writes into the current directory, often the repo root. In a fresh worktree, reuse the
  installed dev client and only run Metro from that checkout on a free
  port, unless the change touches native inputs.
- **Flow:** write the "before" Mermaid diagram (with `pretty-mermaid`)
  from reading the base code.
- **Logic / API / performance:** run the new test, request, or benchmark
  against the base and keep the output.

## 5. Capture "after"

On the branch, with the identical viewport, state, data, and order as
"before" (equal heights, per `before-and-after`). For flows, write the
"after" diagram with the same node names.

Look at every capture yourself (read the image, watch the recording's
key frames). If it doesn't clearly show the change, recapture. Check
each one for what a reviewer would catch: text that wraps or truncates
although there's room, a theme or color that ignores the light or dark
mode, borders or edges that glitch, controls covered by an overlay, and
anything that differs between the two schemes or widths. Fix it before
the PR, or record it as a known issue. Never
publish a capture that shows secrets, tokens, or real user PII.

## 6. Hand off

Report the list of files in `.autopilot/captures/`, which rows of the
table they cover, and any gaps. To put them on a PR, use `open-pr`: media
and test output go in its **Evidence** section (attached with
`before-and-after`), and flow diagrams become its **Summary** visual
(posted as Mermaid source).
