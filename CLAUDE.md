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
- **Test what changed, once.** While writing: the tests of the changed crates or QML files. Before a commit:
  fmt, clippy and the tests of the changed crates and their dependents. At the end of a milestone: everything,
  with the long runs. CI runs the whole suite on every push; a red CI comes first.
- **At most 5 agents at once** (the owner, 2026-12-25, permanent). Every running agent counts: writers,
  reviewers, searchers, built-in ones and those of a workflow. The sixth waits until one has finished.
- **Agents write code and may review; the main session puts the work together** (the owner, 2026-12-25). It gives
  each agent its own files, so that no two write the same one; reads every diff; joins the parts and settles what
  clashes; runs the checks on the whole; and stages, commits and pushes (with permission). Agents never do these.
- **Agents** in `.claude/agents/`: `file-operations`, `remote-files`, `rust-core`, `platform-integration`,
  `qml-ui` (after `ux-designer`), `test-engineer`, `code-reviewer`, `security-reviewer`, `release-engineer`.
  Independent parts run in parallel, within the limit of 5; reviewers' findings are fixed before a commit. An
  agent's report is not proof: look at the diff and the screens yourself.
- **Skills** in `.claude/skills/`: `file-safety`, `untrusted-files`, `large-folders`, `remote-files`,
  `platforms`, `testing`, `cxx-qt-bridge`, `qml-controls`, `release`. Read the one for your area first.
- **Synthetic input never goes to the owner's desktop**, only to a private display or a VM.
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
