---
name: platforms
description: The rules for supporting Linux, Windows and macOS in my-fm - where system code lives, what differs, what counts as supported. Read before touching crates/platform or anything system-specific.
---

# Three systems

## Rules
- One interface per need in `crates/platform`, one file per system. Tests of the interface run on all three.
- "Supported" means it ran there. Status is kept per system in ROADMAP; an untested one says "not verified".
- Look behaviour up in the system's documentation or source; the main session tries it in the build. Mark what
  comes from neither as unknown.

## What differs
- **Linux**: Wayland first, X11 too; KDE, GNOME and a plain compositor. Names are bytes. Trash follows the
  freedesktop specification, also on other disks. Btrfs, ext4, XFS, FAT, exFAT, NTFS and network mounts behave
  differently; Btrfs subvolumes look like separate devices.
- **Windows**: drive letters, network paths, long paths, reserved names (`CON`, `NUL`…), names ending in a dot or
  space, files locked by other programs, junctions, alternate streams, OneDrive files that download when read.
  Case is usually ignored, but can be on per folder.
- **macOS**: folders that need the user's permission, packages that are folders shown as files, extended
  attributes and tags, names compared across Unicode forms, `.DS_Store`. Command, not Control; Return renames
  in Finder and Command+Down opens.
- **Everywhere**: input methods, dead keys and AltGr must work. On a Turkish keyboard `@ # $ { [ ] } \ |` come
  from AltGr; a shortcut never takes them. Drag and drop with other programs works in both directions.
