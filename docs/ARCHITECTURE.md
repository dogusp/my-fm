# my-fm architecture

Status: draft of 2026-12-24. The decisions in `CLAUDE.md` are the owner's. Everything marked **M0** is a
proposal that M0 measures or settles before code depends on it.

## 1. Shape

```
app/ (Qt Quick)  <--->  core: panes, selection, commands, undo
                          |-- places: local | archive | sftp | smb     one interface
                          |-- operations: plan, journal, queue
                          |-- search, preview, git, compare, usage
                          `-- platform: one file per system
```

- One process holds the window and the core; disk and network work runs on worker threads.
- **Operations and the window (M0).** A copy should not die with the window. Options: keep the process alive
  without a window until the queue is empty, or a separate operations process. Proposal: the first, with the
  journal covering crashes; settled by trying logout, crash and update on each system.
- **Decoding files (M0).** Thumbnails, previews and archives are parsed from untrusted bytes. Proposal: a
  separate helper process without network or write access, one sandbox per system.

## 2. Places

One interface for everything that looks like a folder: list, read, write, rename, remove, watch, free space,
and a statement of what it can do. The interface shows only actions a place supports.

- **Names are bytes** on Linux, UTF-16 on Windows, and are kept exactly as they are. A name that is not valid
  text is displayed with replacements and still works.
- **Listing** streams in batches; the first screen appears before the folder is read to the end.
- **Watching**: inotify, `ReadDirectoryChangesW`, FSEvents; servers by asking again. A lost or overflowed
  watch means a new listing, never a stale one.

## 3. Operations

Copy, move, trash, rename, extract and match are all the same thing: a **plan** made of steps, written to a
journal before it runs, executed by a queue. The invariants are in the `file-safety` skill. In short:

- A file is written under a temporary name in the target folder, flushed, checked, then renamed into place
  with the system's "do not replace" rename. A half-written file never has the real name.
- A move across disks deletes the source only after the copy is in place and checked.
- Existing names are questions. They wait; everything else goes on.
- Undo is a new plan made from the journal. It checks that the files are still what the operation left, and
  says what it cannot take back.
- Copies share blocks where the file system can (reflink, `clonefile`, block cloning), and keep sparse files,
  times, permissions, extended attributes and alternate streams. What the target cannot hold is reported.
- One disk works on one job at a time; different disks work side by side (**M0**: measured on SSD, HDD, USB
  and network).
- **M0:** what "checked" means by default: size and errors, or reading back and comparing. The cost is
  measured first; the interface claims only what was done.

## 4. Servers

- **SFTP**: `russh` with an SFTP client on top is the proposal; OpenSSH's `known_hosts`, `ssh_config` and
  agent are respected (**M0**: gaps against OpenSSH, and against `libssh2`).
- **SMB (M0)**: Windows opens it itself. For Linux and macOS: `libsmbclient`, a Rust client, or the system's
  mount, compared by safety, licence, maintenance and speed.
- A lost connection pauses the job and resumes it. What was last seen stays visible and is marked as old.

## 5. Search, git, preview

- **Search** walks the folder live, by name and content, and respects ignore files when asked. No index in the
  first release unless M0 shows the walk is too slow on real folders.
- **Git (M0)**: `gix` or `git2`. Reading state never runs hooks, filters or a file system monitor named by the
  repository's own configuration.
- **Preview**: text with colours, Markdown, pictures, PDF, audio and video facts; decided per kind in M4.

## 6. Per system (`crates/platform`)

| Part | Linux | Windows | macOS |
| --- | --- | --- | --- |
| Trash | freedesktop Trash specification | Recycle Bin | Trash |
| Rename without replacing | `renameat2` | `MoveFileExW` without replace | `renamex_np` |
| Disks | UDisks2 | volume notifications | Disk Arbitration |
| Open with | desktop entries, portals | shell associations | Launch Services |
| Secrets | Secret Service | Credential Manager | Keychain |
| Be the file manager | `org.freedesktop.FileManager1`, `inode/directory` | "show in folder" from other apps (**M0**: what is possible) | the same (**M0**) |
| Window frame | our own title bar | our own, with snap layouts | the system's buttons in our bar |

Each entry is checked against the system's documentation when it is built.

## 7. Threats

| Threat | Answer |
| --- | --- |
| An archive writes outside its folder, through `..`, absolute paths or links | paths resolved inside the target folder; anything else refused and named |
| An archive or picture that grows without end | limits on size, ratio, count and depth; free space checked |
| A link swapped in while deleting or copying | work relative to open folder handles, never following links |
| A name that hides its ending or looks like another | direction and control characters shown; real type beside the name |
| Opening a program by accident | files from elsewhere marked executable are asked about once |
| A repository whose git settings run programs | those settings are ignored |
| A server that is not the one expected | host keys verified; a changed key stops the connection |
| Terminal or shell injection through a name | no shell anywhere; arguments passed as lists |

## 8. Code layout (planned)

```
crates/places      the folder interface, local files     crates/preview    thumbnails, text, helper
crates/operations  plan, journal, queue, undo            crates/search     names, contents, usage, compare
crates/archive     zip, tar, 7z                          crates/git        state of files
crates/remote      SFTP, SMB                             crates/platform   one file per system
crates/core        panes, commands, settings             app/              window: cxx-qt, QML
research/          M0 measurements, standalone
```
