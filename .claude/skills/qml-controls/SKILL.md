---
name: qml-controls
description: my-fm's own controls and design tokens - Theme, states, lists, accessibility, keyboard. Read before writing QML.
---

# Controls and Theme

- `app/qml/Theme.qml` holds every token of `docs/DESIGN.md`; a test compares the two. Views use only `Theme` and
  `Controls/`; no inline colour, size, font or duration.
- Controls are built on `QtQuick.Templates` or `Item`, with all visible parts ours. No lines: tone parts surfaces.
- States: normal, hover, pressed, keyboard focus, disabled, selected, selected in the pane not in use; dark,
  light and high contrast.
- `Accessible.role` and `name` on every control; the file list is a table with rows, columns and selection.
- Text goes through `Label`, always plain text. Long names are shortened in the middle, keeping the ending.
- After closing a menu, palette or dialog, the focus returns to the row it came from.
- Lists reuse their rows; a delegate starts no work of its own (`large-folders` skill).
- Motion is short, never delays input, and stops when the system asks for reduced motion.
