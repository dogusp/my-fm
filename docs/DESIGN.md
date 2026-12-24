# my-fm design

Status (2026-12-24): the owner chose **B, Workbench**, and approved both rounds of
screens and **app icon 1, "Two panes"**. The drawings are on the owner's private design canvas ("my-fm design").

## Directions

| | Idea | For | Against |
| --- | --- | --- | --- |
| A Commander | two equal panes edge to edge, places in a menu, the F keys along the foot | most room for names, keys visible at all times, closest to Midnight Commander | no sidebar; the foot is always there; busiest look |
| **B Workbench** (chosen) | sidebar, two panes as calm cards, one field for going, finding and running | works as a commander and as an ordinary file manager; servers, disks and transfers always in sight | names get less width than in A |
| C Columns | the path as columns, a large preview, a shelf that holds files on their way | best for looking through folders; the path is always visible | no real second pane; copying goes through the shelf |

## Screens

**Approved, first round:** the main window, dark and light; transfers; a name that is already taken; Ctrl+K; quick
look with Space; search; renaming many; comparing two folders; disk usage; connecting to a server; a server that
went away; inside an archive; macOS; Windows 11.

**Approved, second round:** a folder of pictures; menus; dragging; trash; properties; a full disk; empty,
locked, pulled out and vanished folders; first start; settings for appearance, copying and keyboard; high
contrast; narrow window; the app icon.

**Not drawn yet:** settings for panes and lists, search, servers, git, and About; light versions of the dialogs.

## Behaviour the drawings promise

- The other pane says "Target" and the key that copies there, so a copy never goes the wrong way.
- One question never stops a job: it waits in the queue while the other files go on.
- "Keep both" is the default answer to a taken name. Replacing is a choice, never the Enter key.
- Trash and undo in place of "are you sure"; a question only where nothing can bring a file back.
- Every finished job says what it left out, and shows it.
- Search results are files: they can be selected, copied, renamed and dragged.
- Matching two folders shows each step first; what is newer on the target is left alone until decided.
- Second round: dragging names the action and the target before the button is let go; an error says what arrived
  and what did not; the first start asks three things, and both key sets (Commander, like other programs) are
  complete; a narrow window shows one pane and names the target on the copy button.
- A server that is gone leaves the last list visible, marked with its time.

## The look, from my-kde

- No lines, except in high contrast. Surfaces differ by tone: window `#323232`, view `#1e1e1e`, menus `#383838`; light `#ececec`,
  `#ffffff`, `#fafafa`.
- One accent, blue at first. A selected row is the accent in full with white text; in the pane that is not
  in use it is grey.
- Hover is the text colour at 7%, pressed at 11%. Corners: 8 for cards, 6 for controls, 10 for dialogs.
- Ubuntu Sans for the interface, Ubuntu Sans Mono for file names, sizes and dates. Ion icons for folders and files.
- Round window buttons on Linux; Windows and macOS keep the system's.
- State is never shown by colour alone: git marks are letters, a lost server has a sign.
- Sentence case, plain words, buttons that say what they do. Nothing smaller than 12 px, text at 4.5:1.

Tokens are written here with measured contrast in M1, before the first control is built.
