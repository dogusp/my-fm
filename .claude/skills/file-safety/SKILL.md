---
name: file-safety
description: The invariants of my-fm's file operations and how to prove a change keeps them. Read before any change that writes, moves, renames or deletes files.
---

# File safety

## Invariants (must hold after every change)
1. **No content is lost.** At every moment of an operation, and after a crash at any moment, each file's content
   exists complete under its old name, its new name or in the trash.
2. **Nothing is replaced unasked.** The final step is a rename that fails if the name exists; checking first and
   renaming after is not enough. Replacing puts the old file in the trash first; where there is no trash, the
   question says that it cannot be undone.
3. **No half files.** Data goes to a temporary name in the target folder, is flushed and checked, then renamed.
   Only temporary files recorded in the journal are ever cleaned up.
4. **A move is a copy until proven.** Across disks, the source is removed only after the copy is in place and
   checked, and only if the source has not changed since it was read.
5. **Delete means trash.** Final deletion is a separate, named action that asks. A place without a trash says so.
6. **Journal first.** A step is recorded before it runs. After a crash the journal finishes or takes back, and
   tells the user.
7. **Links are links.** They are copied, moved and deleted as links. Deleting never walks through one, nor
   through a junction or a mount point.
8. **Never into itself.** Copying a folder into itself, or a file onto itself through a link or another
   spelling of its name, is recognised by identity, not by path.
9. **Undo is honest.** It checks that files are still what the operation left. What changed since is left alone and named.
10. **Errors belong to files.** One failure never stops the others or is hidden; the end report names each one.

## How to prove it
- Kill between every two steps, then restart: invariants 1, 3 and 6 hold.
- Disk full, target removed, permission lost, source changed or deleted while copied.
- Two operations on the same files; the same name in another case on a file system that ignores case; names
  that Unicode forms make equal.
- Names not valid as text, with line breaks, 255 bytes long; paths past the usual limits; names Windows refuses.
- Hard links, sparse files, FIFOs, sockets, devices, attributes, access lists, alternate streams, read-only files.
- Property tests: random trees and operations against a model, then undo, then compare.
- Only in temporary folders and disk images (`testing` skill).
