---
name: untrusted-files
description: How my-fm treats names, contents, archives, previews, repositories and server answers written by an attacker. Read before parsing, previewing, extracting, displaying or opening anything.
---

# Untrusted files

- **Looking runs nothing.** Listing, previewing and searching start no program named by a file, a desktop
  entry, a folder's settings or a repository.
- **Names** are shown as plain text; control, line break and direction characters are made visible. The type
  shown comes from the content and the real ending.
- **Paths from outside** (archives, servers) are resolved inside the target folder's handle. `..`, absolute
  paths, drive letters, reserved names and links pointing outside are refused and named.
- **Archives**: limits on total size, ratio, number and nesting; free space checked before; no extraction of
  special files; permissions such as setuid dropped.
- **Decoders** (pictures, PDF, media, archives) run in the helper process without network or write access, with
  time and memory limits. A crash shows "no preview" and nothing else.
- **HTML, SVG and Markdown** previews load nothing from the network and run no scripts.
- **Git**: `core.fsmonitor`, hooks, filters, external diff and other settings that run programs are ignored; a
  repository owned by someone else is not read until the user agrees.
- **Opening** goes through the system with a list of arguments, never a shell. A program or script from another
  computer is asked about first; the system's mark for downloaded files is kept when copying and extracting.
- **Terminal here** passes the folder as a working directory, never inside a command.
- Every parser has a fuzz target and a corpus.
