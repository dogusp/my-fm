# my-fm

The owner's own file manager for **Linux, Windows and macOS**: a Rust core, a Qt Quick interface, the look of
my-kde. Two panes, everything from the keyboard, copying that can be trusted. It stands on its own: no code
is shared with the owner's other projects.

Read `docs/ARCHITECTURE.md`, `docs/ROADMAP.md` and `docs/DESIGN.md` before any work: they are the plan.

## Hard rules

- **Never lose a file.** Every change is judged by this first. Nothing is overwritten, deleted or moved
  without a way back or an explicit choice, and an interrupted operation leaves the source whole
  (`file-safety` skill).
- **Files are untrusted.** Names, contents, archives, thumbnails, a repository's git settings and a server's
  answers may be written by an attacker. Looking at a folder runs nothing (`untrusted-files` skill).
- **The interface never waits for a disk or a network.** Listing, copying, previews and searching run off the
  Qt thread and can be cancelled.
- **Speed is measured, never claimed.** A statement about speed carries the machine, the method and the
  number (`large-folders` skill).
- **Three systems from the start** (the owner, 2026-12-24). What belongs to one system stands behind an
  interface with one file per system, never as `cfg` branches through logic. A system counts as supported
  only after my-fm ran on it; a green build is not a run (`platforms` skill).
- **No desktop dependency.** No KDE Frameworks, KIO, GVfs, Kirigami, libadwaita or desktop styles. Our own
  controls draw everything; fonts and icons are bundled. On Linux only freedesktop standards and portals;
  Wayland first, X11 too.
- **The boundary.** All logic and state live in Rust (`crates/`); QML only draws and reports input.
- **Secrets** live only in the system's credential store or the SSH agent; never in files, logs, command
  lines, test fixtures or commits.
- **Everything in the repository is English**: code, comments, docs, tests, messages, commits, mock-ups and
  the interface, which has no translations. (Conversation with the owner is Turkish.)
- **Free and open source, forever**: GPL-3.0-or-later. No paid tier, ads, telemetry or server of ours.
- **The repository is public.** No real host names, IPs, user names, directory listings or credentials, not in
  tests or screenshots either. Read the diff before every commit. The commit email is the GitHub noreply
  address (set in this repo's config).
- **No shortcuts.** No stub left behind, no workaround in place of the cause, no test skipped or weakened.
  Every change in behaviour comes with its tests.
- **Verification is real.** Something works only after it ran; say where (system, file system, desktop,
  Wayland or X11). What was not verified is written as "not verified".

## How to work

- **Technical decisions: do not ask, decide and continue** (the owner, 2026-12-24). The choice is always the most
  correct and most solid path, never the shortest. For this repository this replaces the global "decisions
  first" rule:
  - look at the real options first (specification, documentation, upstream source, a measurement);
  - write the decision down with its date, the options left out and the reason: ARCHITECTURE for technical
    ones, DESIGN for the interface, the headline below;
  - tell the owner in the report; a correction from them is final. What they already decided is not changed;
    new evidence against it is reported.
- **Screens are approved first** (the owner, 2026-12-24). They are drawn dark and light on the design canvas, and no
  interface code is written for a screen until the owner has approved its drawing.
- **What else needs the owner's word:** a release; `git commit` and `git push` (next rule); changing anything
  of theirs outside this repository; money, accounts and signing identities.
- **Commit and push only with the owner's permission, asked each time.** No attribution trailers.
- **Never release on your own.** No tag, GitHub release or package until the owner tested the build and says so.
- **`main` only**: no feature branches, worktrees or agent isolation (`.claude/settings.json` and a hook deny
  them). Everyone shares one tree. The main session stages by path and reads `git diff --cached`. Nobody runs
  `git add -A`, `stash`, `reset --hard`, `checkout -- .` or `clean`.
- **Tests never touch the owner's files.** File operations are tried only in temporary folders and disk images
  made for the test; never in the home folder, the real trash or a mounted disk (`testing` skill).
- **Write first, build once** (the owner, 2026-12-25, permanent):
  1. **Agents only write.** Each writes its whole part: code, docs and complete tests. No agent compiles or runs
     anything: no `cargo build`, `check`, `clippy`, `test` or `run`. `cargo fmt` is fine. As no compiler tells
     them, they read the types and signatures they use at their source, and their own diff from start to end.
  2. **Agents review every part by reading**, also without building. The writer mends what the review finds.
  3. **Everybody works in the repository itself**: no copies of the code, no patches to join, no second target
     folder. Each agent has its own area; two parts that need the same file come one after the other. Agents
     never stage, commit, push, stash, reset or check out. The main session looks through everything.
  4. **At most 5 agents at the same time**, reviewers, searchers, built-in ones and those of a workflow included.
     The rest waits in a queue.
  5. **The build starts only when the owner says so.** When all the code is written and reviewed, the main
     session says it is ready and waits for their word.
  6. **The main session builds, once for everything**, in this order:
     - `cargo check --workspace --all-targets --keep-going --locked`, so that all errors that can be found come
       in one round. They are mended in bulk, and it is repeated until there are none. Crates that depend on a
       broken one are only checked in the next round, so new errors there are normal.
     - `cargo clippy` over the workspace with the same flags; the warnings are mended in bulk.
     - All tests once, with `--no-fail-fast`. After a mend, only what failed and what the mend touched.
     - The program itself is run.
  7. **The main session mends everything that falls in the build itself**, never an agent.
  8. **Never two cargo runs in the same target folder at once**: the second only waits for the first.
  9. **Nothing is left out for speed**: no test skipped, weakened or made smaller, no warning silenced without a
     reason. A cause is mended, not its symptom.
  10. **"Not built" is said plainly** until the build was green, and "works" is never written before it ran. When
      the owner asks how far it is: look at the log first, then give the round, the number of errors and what is
      left.
  11. **Clean up afterwards**: scratch files and build output that is no longer needed are deleted. Look at
      anything you did not create before deleting it, and ask the owner if it holds something unexpected.
- **Code is committed after its build was green**, with the owner's permission as above. CI runs the whole suite
  on every push; a red CI comes first.
- **Agents** in `.claude/agents/`: `file-operations`, `remote-files`, `rust-core`, `platform-integration`,
  `qml-ui` (after `ux-designer`), `test-engineer`, `code-reviewer`, `security-reviewer`, `release-engineer`.
  Independent parts are written in parallel, within the limit of 5. An agent's report is not proof: look at the
  diff yourself, and at the screens once it is built.
- **Skills** in `.claude/skills/`: `file-safety`, `untrusted-files`, `large-folders`, `remote-files`,
  `platforms`, `testing`, `cxx-qt-bridge`, `qml-controls`, `release`. Read the one for your area first.
- **On the computer's own screen** (the owner, 2026-12-25, permanent):
  1. Every test that opens the application, and every run to look at it, happens on this computer's real screen,
     where the owner can watch. No hidden display: no Xvfb, no virtual compositor, no headless browser, no
     offscreen platform.
  2. Tests that start a display of their own keep it isolated but visible: a window on the desktop, such as a
     nested `kwin_wayland` with `--wayland-display` instead of `--virtual`. The switch is
     `MY_FM_TEST_DISPLAY=window`, always set here. CI has no screen and sets `hidden` (`testing` skill).
  3. Simulated keys and clicks go only into the test's own window or display, never into the owner's other
     windows. If that cannot be guaranteed for a test, tell the owner and ask before running it.
  4. Tests and trial runs use made-up data and folders of their own, never the owner's real accounts, files,
     passwords or settings.
  5. Before a run that opens many windows, say about how many there will be and how long it takes. If they
     disturb each other or the owner, run fewer at the same time; never skip a test for it.
  6. Looking at it is part of the work: open the changed screens, use them with mouse and keyboard, light and
     dark, and tell the owner what was seen and where it ran. Close what was opened when done.
  7. Tests without a window (unit tests, parsers, journal) stay as they are.
- **`.claude/settings.json` and `.claude/hooks/` run code** on the machine of whoever opens this repository:
  review changes like executable code. Their tests:
  `python3 -I -m unittest discover -s .claude/hooks -p 'test_*.py'`.
- **Tracking** is `docs/ROADMAP.md` and Claude's local project memory. No InfraWise Desk items (the owner,
  2026-12-24).

## Decisions

- **Name: `my-fm`**, a technical name like its siblings.
- **Rust + Qt Quick through `cxx-qt`** (2026-12-24, the owner), over C++ with Qt Quick and Rust with Tauri.
- **Linux, Windows and macOS** (2026-12-24, the owner).
- **The look follows my-kde** (2026-12-24, the owner): its greys, accent, fonts, radii and Ion icons, no lines.
- **What it must do better than Dolphin and GNOME Files** (2026-12-24, the owner): the look; keyboard and two
  panes; copying and moving; search, preview and speed.
- **Features of the first release** (2026-12-24, the owner), beside tabs, two panes, trash, undo, search and
  preview: servers over SFTP and SMB; archives opened like folders; git state in the list; renaming many files,
  comparing and matching folders, disk usage.
- **The layout: B "Workbench"** (2026-12-24, the owner): sidebar, two panes, one field to go, find and run. DESIGN.
- **Both rounds of drawings and app icon 1, "Two panes"** (2026-12-24, the owner). What is not drawn yet: DESIGN.

Open technical points: `docs/ROADMAP.md`.
