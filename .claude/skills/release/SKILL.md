---
name: release
description: How my-fm is versioned, built in CI and released on three systems. Read before changing CI or preparing a release.
---

# CI and releases

- CI on every push: fmt, clippy, docs and tests on Linux, Windows and macOS; `cargo deny`; short fuzz runs; the
  hook tests. `permissions: contents: read`; runners by number, never `-latest`; actions pinned to a commit;
  downloaded tools pinned by SHA-256. CI has no screen: it sets `MY_FM_TEST_DISPLAY=hidden` (`testing` skill).
- One release, when the product is complete, and only on the owner's word.
- Semantic Versioning; `CHANGELOG.md` in Keep a Changelog form, in words for users.
- Every binary ships `LICENSE` and the notices of what is built into it, fonts and icons included.
- Packages are an open decision (ROADMAP). Unsigned programs warn on Windows and macOS: the guide says so
  plainly, and signing is decided before the first release.
- An update never interrupts a running job, and reads the previous version's journal: test the upgrade.
