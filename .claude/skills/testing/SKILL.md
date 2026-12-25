---
name: testing
description: How my-fm is tested and what runs when. Read before writing tests, before the build and before claiming anything works.
---

# Testing

Nothing is done until it ran. Report real results.

| Layer | What |
| --- | --- |
| Unit, property | `cargo test -p <crate>`; more cases with `PROPTEST_CASES=10000` |
| Interrupted operations | killing, full disk, pulled target at every step (`file-safety` skill) |
| File systems | disk images: ext4, Btrfs, XFS, FAT, exFAT; NTFS on Windows, APFS on macOS |
| Fuzz | archives, server answers, journal, settings, names |
| Servers | OpenSSH and Samba in containers (`remote-files` skill) |
| Interface | Qt Quick Test, in a visible window: roles, names, keyboard, focus |
| Speed | `large-folders` skill |

## The owner's files are not test data
- Every test works in its own temporary folder and refuses to start if its root is the home folder or outside
  the temporary directory.
- Tests use their own trash, settings, journal and credential store, through their own `HOME`, `XDG_*` and D-Bus
  session bus.
- Mounting images needs rights: done in a VM, a container or CI, not on the owner's running system.

## What runs when
"Write first, build once" in `CLAUDE.md` holds.
- While writing and reviewing: nothing is compiled or run, except `cargo fmt`. The state is "not built".
- The build starts on the owner's word, and the main session alone runs it: check, clippy with `-D warnings`, all
  tests once with `--no-fail-fast`, then the program. Output goes to a log file in the scratch folder.
- After a mend: only what failed and what the mend touched. A change to `Cargo.toml` or `Cargo.lock` touches all.
- A failure is mended at its cause. A test that fails now and then has a cause: find it.
- End of a milestone: also `cargo deny`, 10,000 property cases, long fuzzing, each system and desktop.
- CI: everything, on every push, on three systems.

## Running the app
"On the computer's own screen" in `CLAUDE.md` holds: whatever opens the application is visible to the owner.

- `MY_FM_TEST_DISPLAY` says where tests that open a window run:
  - `window`: a nested compositor shown as a window on the desktop (`kwin_wayland --wayland-display`, with a socket
    of its own). Always set on the owner's computer.
  - `hidden`: only for CI, which has no screen.
  - not set: these tests stop and say so. They never hide by themselves.
- Simulated keys and clicks go only into the test's own window or display. Where that cannot be guaranteed, the
  owner is asked before the run.
- Before a run that opens many windows: tell the owner about how many and how long. If they disturb, run fewer at
  a time; skip none.
- Look at every changed screen with mouse and keyboard, light and dark. Report what was seen and where it ran, and
  close what was opened.
- A system or desktop this computer does not run is tried in a VM, with the VM's window visible.
- Screenshots go to a scratch folder and show only our window with made-up files.
- Tests without a window need no display and stay as they are.

Never weaken or ignore a test to get it green.
