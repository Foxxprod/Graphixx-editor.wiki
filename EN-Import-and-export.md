# Import and export

## Exporting a template

<img src="images/export_dialog.png" align="right" alt="The export window" width="300">

**File › Export HTML Template…** (`Ctrl+E`):

- **Composition**: the graphic to export, any composition of the project.
- **Format**:
  - **Single HTML file** (recommended): one file holding everything;
  - **HTML + asset folder**: images kept separately, in a folder.
- **Write .gdd.json**: also writes the field definition to a separate file.
- **Embed SPX definition**: embeds the definition for SPX.
- **Scale to window size**: the template adapts to the size of the browser window.

<br clear="right">

### Exporting every template

**File › Export All Templates (no sub-compositions)…** writes each template into a folder, for example directly into CasparCG's `templates` folder. Sub-compositions are embedded in the templates that use them.

### The weight of a template

A template contains the engine, the fonts, the images and the flags it uses. A few tips to keep it light:
- prefer **SVG** or **WebP** to PNG for large images;
- only embed the **font weights** you actually use;
- a **Flag element with a key** embeds every flag of its shape (about 2 MB).

## Importing

### Photoshop files (PSD)

**File › Import Photoshop File (PSD)…** turns a mock-up into Graphixx elements:
- each layer becomes an image, in place;
- **groups** become groups;
- **text layers** become **editable** texts (font, size, colour, alignment);
- **layer masks** and **blend modes** are kept.

You choose the layers to import and the target composition.

### Existing projects and templates

**File › Import Source Project / Template…** opens:
- **`.loo`** projects;
- **HTML templates** already exported.

An **import report** lists what was converted, what was approximated and what is not supported. The JavaScript of existing templates keeps working thanks to the compatible API (`loopic.` and `graphixx.` are the same object).

### Media

**File › Import Assets…** imports everything you need, or simply drag from Windows Explorer:
- images (PNG, JPG, WebP, GIF, SVG);
- fonts (TTF, OTF, WOFF, WOFF2);
- videos (WebM, MP4);
- Lottie animations (JSON).

A folder of images is imported as an **image sequence**, or as an **image set** (flag button of the Assets panel).
