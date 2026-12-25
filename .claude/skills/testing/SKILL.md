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
| Interface | Qt Quick Test: roles, names, keyboard, focus |
| Speed | `large-folders` skill |

## The owner's files are not test data
- Every test works in its own temporary folder and refuses to start if its root is the home folder or outside
  the temporary directory.
- Tests use their own trash, settings, journal and credential store, through their own `HOME` and `XDG_*`.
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
Synthetic keys and clicks go only to a private display, a nested compositor or a VM, never to the owner's
session. Screenshots go to a scratch folder and show only our window with made-up files.

Never weaken or ignore a test to get it green.
