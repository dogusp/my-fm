# my-fm roadmap

Work is tracked here and nowhere else.

## Now

- [x] Founding decisions: stack, systems, features, way of working (2026-12-24, the owner)
- [x] Repository prepared: rules, agents, skills, plan (2026-12-24)
- [x] First round of drawings: three layouts, ten flows, macOS and Windows (2026-12-24)
- [ ] The owner picks a layout and corrects the flows
- [ ] Second round: settings, menus, first start, empty and failed states, narrow window, icon view, grid of
      pictures, properties, trash, drag and drop, high contrast, app icon
- [ ] M0

## Milestones

- **M0 Measurements.** Every "M0" in ARCHITECTURE: copying methods and checking cost per disk kind; listing
  100,000 entries in Qt Quick; operations outliving the window; decoder sandbox; SFTP, SMB and git libraries.
  *Done when* each is a decision with its evidence.
- **M1 Skeleton.** Workspace, CI on three systems, window, design tokens, one pane that lists a folder live.
  *Done when* it opens a folder on each system.
- **M2 Operations.** Plan, journal, queue, name questions, trash, undo; tests that kill it at every step.
  *Done when* no kill, full disk or pulled drive in the test matrix loses a file.
- **M3 Everyday file manager.** Two panes, tabs, sidebar, disks, keyboard, Ctrl+K, drag and drop, open with,
  settings. *Done when* the owner uses it in place of Dolphin.
- **M4 Finding and looking.** Search by name and content, quick look, thumbnails, git state.
- **M5 Archives and servers.** Archives as folders; SFTP and SMB with resuming.
- **M6 Many at once.** Renaming many, comparing and matching folders, disk usage.
- **M7 Finish.** Accessibility, performance, packages, guide, the owner's test, then one release.

## To decide

| Decision | When | Leaning |
| --- | --- | --- |
| Layout A, B or C | now, the owner | B |
| Extract formats beyond zip, tar and 7z | M5 | reading only, where a maintained and free library exists |
| Packages | before M7 | direct downloads from GitHub first; a Flatpak sandbox conflicts with managing all files |

## Things only the owner can do

| What | Needed for |
| --- | --- |
| Pick the layout | the second round of drawings, then M1 |
| Say when building starts | M0 |
| Say where Windows and macOS builds are tried | until then both stay "not verified" |
