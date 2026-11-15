# FAQ and troubleshooting

### The graphic vanishes at once on STOP, with no exit animation

Check three points:
- in the composition settings (**Playout** section), `stop()` must point to an `out` timeline with a duration and keyframes;
- if a script intercepts the stop (`graphixx.useOnStop`), it must call `next()`, otherwise the exit is not played;
- no script must hide the graphic during the exit.

Test it in the [preview](EN-Preview-and-checks) with the **STOP** button.

### An element pops in instead of animating

Its animation probably starts **before** the element is visible (its *In / Out* range, **Layer** section). The keyframes concerned are **red** in the timeline, and the [Project Check](EN-Preview-and-checks#project-check) reports them. Move the keyframes, or the start of the range.

### The fonts are wrong in CasparCG

The font is probably neither embedded in the template nor installed on the server. Use **File › Embed Missing Fonts**, or the Project Check button, then export again.

### The flag does not show

The code sent is not a known IOC code. Germany is `GER`, not `DEU`; Switzerland is `SUI`; the Netherlands is `NED`. In the editor, a grey "XYZ ?" frame flags the unknown code.

The full list is in the **Assets › Flags** tab: hover over a flag to see its country.

### The template works in the preview but not in CasparCG

- Run the **Project Check** with your server's version (CasparCG 2.3 uses an old Chromium, version 63).
- Make sure no image is referenced by a **local path** of your computer.
- Make sure the file you copied is the latest export.

### The data does not land in the right element

The key sent must be **exactly** the element's key: watch out for uppercase letters and `_`. For an element inside a nested composition, use `compositionKey.elementKey`.

### How do I animate the entrance up to a received value (bar, score)?

For a progress bar, animate its **Reveal** setting from 0 to 100 % in the `in` timeline: the bar grows to the received value. For any other setting, use a [data link](EN-Data-links) with a transition.

### Graphixx closed unexpectedly

On restart, Graphixx offers to **recover** the last automatic save. Previous versions are also kept in the `.gfx_backups` folder next to your `.gfx` file.

### Where do I report a problem?

Open an *issue* on the GitHub repository. Include the error message, the Graphixx version (**Help › About**) and, if possible, the `.gfx` project concerned.
