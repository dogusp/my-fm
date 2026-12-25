---
name: large-folders
description: How my-fm stays quick with large folders and how speed is measured. Read before changing listing, sorting, watching, search, thumbnails or the list view.
---

# Large folders and speed

- The Qt thread touches no file. A slow disk or server shows what is known and a quiet sign that more is coming.
- Entries arrive in batches; sorting and filtering run in Rust on a worker; the view gets inserts, moves and
  removes, never a reset for a small change. Selection and position survive updates, by identity.
- Only visible rows ask for thumbnails, folder sizes and git state. Scrolling away cancels.
- Changes on disk are collected briefly before the view changes; an overflowed watch lists again.
- Every long task has a cancel token that is checked inside its loops.

## Measuring
- Agents write the measuring programs; the main session builds and runs them on the owner's word, one at a time
  on a quiet machine. Those that open a window run on the computer's real screen (`testing` skill).
- Folders made by a script: 1,000, 10,000 and 100,000 entries; deep trees; many pictures.
- Measured: first rows, all rows, a key press to the changed row, scrolling frames, memory. Cold and warm cache
  are named separately; several runs, median and spread.
- A claim carries machine, disk, file system, method and number. Scripts and results live in `research/`.
- A slower result than before is a bug, not noise, until explained.
