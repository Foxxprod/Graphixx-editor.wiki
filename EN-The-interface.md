# The interface

![Overview](images/editor.png)

## Areas of the window

| Area | Role |
|---|---|
| **Left toolbar** | Selection, transform and creation tools |
| **Layers** | The layers of the open composition, from top (front) to bottom (back) |
| **Compositions** | Every graphic of the project, organized in folders |
| **Assets** | Images, fonts, media, colours, gradients and flags of the project |
| **Canvas** | The work area, with rulers, guides, grid and safe areas |
| **Inspector** | All the settings of the selected element (or of the composition) |
| **Timeline** | Animations: timelines, keyframes, markers, actions |
| **Code** | The JavaScript of the project |
| **Preview** | The template played in Chromium, as in CasparCG |

Every panel can be moved by its title, detached into its own window and grouped into tabs. **View › Save Workspace** stores your layout, and **View › Reset Layout** brings back the original one.

## The toolbar

<img src="images/tools.png" align="right" alt="The toolbar" height="560">

From top to bottom:

- **Select** (`V`), **Hand** (`H`), **Zoom** (`Z`)
- **Rotate** (`R`), **Scale** (`S`), **Anchor Point** (`Y`): rotation, scale and anchor point with the mouse
- **Text** (`T`), **Rectangle** (`M`), **Ellipse** (`E`), **Pen** (`P`), **Line** (`N`)
- **Image** (`I`), **Image Loader**, **Composition** (`C`), **Group**, **Mask** (`Q`)
- **Flag**, **Progress Bar**, **QR Code**: drag on the canvas to draw the element at the size you want
- **Image Sequence**, **Video**, **Lottie**: insert the last imported media of that kind
- **Eyedropper** (`D`): colour picker

The cursor changes with the active tool.

With the selection tool:
- a click on an element inside a group selects the **group**;
- **Ctrl+click** selects the element inside the group;
- an element that is already selected moves directly, even inside a group.

<br clear="right">

## The Layers panel

Each row shows the icon of the element type, its name and its key. Icons flag the masks:

- the orange icon marks a shape **used as a mask**;
- the blue icon marks a layer **with a mask applied**;
- the invert icon shows that the mask is **inverted**.

![The Layers panel](images/layers_masks.png)

The small yellow key marks an element that has a key. The eye and lock icons show / hide and lock a layer. A right-click opens the commands: group, mask, label colour, etc.

## The Inspector

The Inspector shows the settings in collapsible sections. Click a section header to collapse or expand it.

- **Number fields can be dragged with the mouse**: drag on the setting's name or in the field. **Shift** goes 10 times faster, **Ctrl** 10 times slower.
- **The diamond ◇** adds or removes a keyframe. Settings that cannot be animated have no diamond.
- **Drag and drop**: a colour, gradient, image or font from the Assets panel can be dropped straight onto the matching field.
- **Right-click a setting's name**: *Link to data key*, to drive it from CasparCG. See [Data links](EN-Data-links).

## The canvas

- **Mouse wheel**: zoom. **Middle button** or **Space + drag**: pan.
- **Ctrl+0**: fit to the window. **Ctrl+1**: 100 %.
- **View**:
  - rulers, guides (drag them out of the rulers), grid and **Snap**;
  - **Safe Zones**;
  - **Bounding Boxes**: shows the frame of every element;
  - **Mask Outlines**;
  - **Demo Background**.
- **Drag and drop from Windows Explorer**: an image or a font dropped on the canvas is imported and placed.
