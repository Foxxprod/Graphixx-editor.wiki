# Flags

Graphixx ships with the **flags of the 206 National Olympic Committees**, named by their **IOC code**: `FRA`, `GER`, `SUI`, `NED`, `RSA`, `KOS`… They are available in every project, with nothing to import.

## The Flags tab

<img src="images/assets_flags.png" align="right" alt="The Flags tab" width="280">

In **Assets › Flags**:
- **drag a flag onto the canvas** to create a Flag element;
- **drag it onto an existing Flag element** to change its country;
- **double-click** to apply it to the selected Flag elements;
- hover over a flag to see the country's name.

<br clear="right">

## The Flag element

<img src="images/inspector_flag.png" align="right" alt="Flag settings" width="300">

Create it with the **Flag** tool of the left toolbar, or from the Flags tab.

- **Country**: the IOC code. The list shows each flag and the country's name; you can also type the code.
- **Shape**:
  - `rectangle`: the whole flag in 4:3, **always in proportion** whatever the size of the frame;
  - `square` and `circle`: a square version **designed for it**, not a cropped rectangle.
- **Fit** (rectangle): `contain` keeps the whole flag, `cover` fills the frame by cropping.
- **Radius**: rounds the corners.
- **Border** and **Border W**: an outline of the colour and width of your choice, following the shape.
- **Flag set**: an image set of the project that **replaces** flags (see below).

<br clear="right">

## Changing the flag from CasparCG

Give the Flag element a **Key**, for example `_flag1`, then send the code:

```
CG 1-20 UPDATE 1 "{\"_flag1\":\"ESP\"}"
```

- Case is ignored: `esp` works.
- **An unknown or empty code shows no flag** on air.
- In the editor, a grey dashed frame with the code ("XYZ ?") marks its place. This marker is never exported.

## What goes into the template

- A Flag **with a key** embeds every flag of its shape (about 2 MB), since any country can come in.
- A Flag **without a key** only embeds its own flag.

## Your own flags: image sets

For a particular flag, such as the Olympic flag of *Chinese Taipei*, or a club or regional flag:

1. Prepare a folder with one image per code: `TPE.png`, `BRE.svg`…
2. In **Assets**, use the flag button **Import image set folder**.
3. Pick this set in the **Flag set** setting of the Flag element.

The codes of your set replace the built-in flags; the other codes use the built-in flags.

An image set also works with the **Image Loader**, for team logos for example: CasparCG sends the code and the matching image is shown.

---

*Flag designs: [flag-icons](https://github.com/lipis/flag-icons), MIT license.*
