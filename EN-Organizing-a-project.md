# Organizing a project

A Graphixx project is **a single `.gfx` file**: compositions, animations, images, fonts, colours and code. You can send it to a colleague as is; nothing will be missing.

## Compositions

<img src="images/compositions.png" align="right" alt="Compositions" width="280">

The **Compositions** panel lists every graphic of the project.

- **Folders**: organize compositions by show, sport or client. Drag and drop to move them, or right-click › *Move to folder*.
- **Status** (coloured flag): *To do*, *In progress*, *To review*, *Done*, *Blocked*. Right-click › *Status*.
- **Notes** (note icon): instructions, a to-do list, the expected data. They are also passed to the [Claude assistant](EN-Claude-assistant).
- **Template or sub-composition**:
  - a **template** (orange icon) is exported for CasparCG;
  - a **sub-composition** is used in other compositions but is not exported on its own.
- **Double-click**: opens the composition. **Right-click**: duplicate, set as main, export…

<br clear="right">

## Assets

The **Assets** panel holds everything the project uses:

| Tab | Contents |
|---|---|
| **Images** | Imported images, with preview, size and the list of elements using them |
| **Fonts** | Embedded fonts. Several weights of one family are grouped |
| **Media** | Image sequences, videos, Lottie animations, image sets |
| **Colors** / **Gradients** | The project's colours and gradients, to drag onto an element or a field |
| **Flags** | The 206 flags shipped with the software |

- **Import**: the import button, or drag files from Windows Explorer onto the panel or the canvas.
- **Drag an asset** onto an Inspector field (image, font, colour) to fill it directly.

## Brand guidelines: colours and gradients

Store your brand colours in **Assets › Colors**, from the colour picker or the + button. Reuse them with a drag and drop, or a double-click on the selected elements. Gradients work the same way.

## Backups and undo

- **Unlimited undo** (`Ctrl+Z` / `Ctrl+Y`), including the changes made by Claude.
- **Automatic save** every 2 minutes (adjustable in **Edit › Preferences…**), with **recovery** offered at start-up after a crash.
- **Backup copies**: on every save, the previous version is copied into the `.gfx_backups` folder next to the project (the last 5 are kept).
- **Quitting** asks for confirmation when there are unsaved changes.
