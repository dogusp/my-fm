---
name: remote-files
description: Rules for SFTP, SMB and archives as folders in my-fm - identity, credentials, connection loss, resuming, live tests. Read before touching crates/remote or crates/archive.
---

# Servers and archives

## Trust and secrets
- SSH host keys are checked against `known_hosts` (hashed entries and certificates too). Unknown: ask, with the
  fingerprint. Changed: stop; no "continue anyway" button.
- The agent and keys come first, passwords last. Stored only in the system's credential store, only when asked.
- `ssh_config` is read as OpenSSH reads it; what is not supported is said, never ignored silently.
- SMB: version 3 with signing or encryption by default; version 1 never.

## Losing the connection
- Every request has a timeout and can be cancelled. The pane keeps the last list, marked with its time.
- A job waits, reconnects with growing pauses and goes on. A part is continued only if size and time of the
  source are unchanged; otherwise the file starts again.
- "Unknown whether it happened" is a state: after a reconnect, look before repeating a rename or delete.

## Differences to show, not hide
- No trash on most servers: deleting there asks. Case, allowed names, times and permissions differ.
- Archives: reading in place; a change writes a new archive beside the old one, then renames (`file-safety`).

## Live tests
OpenSSH and Samba in containers, several versions, on a private network; a hostile fake server; cutting the
network at every step. Never the owner's servers.
