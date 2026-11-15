# JavaScript code

Graphixx covers the essentials without programming. For special cases (score logic, formatting, conditional behaviour), you can add **JavaScript**, run inside the template.

![The Code panel](images/code.png)

## Where to write code

| Location | When it runs | `this` |
|---|---|---|
| **Global Script** (Code › Global Script) | When the template loads | — |
| **Composition Action** (Code › Composition Action) | When the composition loads, before playback | the composition |
| **Frame Action** (Code › Add Frame Action at Playhead) | When playback reaches the frame | the composition |
| **Invoke Function** (Code › Add Invoke Function) | On `CG INVOKE` | the composition |

The Code panel always shows which composition and which timeline you are working on.

## The editor

- Syntax highlighting and bracket checking.
- **Auto-completion** of the API: `graphixx.`, `gfx.`, element methods…
- **Ctrl+F**: search.
- **F1** on a word: opens its documentation.

## The API at a glance

Code talks to the template through the **`graphixx`** object (alias `loopic`, for existing templates) and through **`gfx`**:

```js
// Composition Action: react to data before showing it
const points = this.findElementByKey("_pts1");

graphixx.useOnUpdate("_pts1", (key, value, next) => {
  points.set("fill", value === "AD" ? "#ffffffff" : "#0d1b2eff");   // "AD" in white
  next();                                                            // then the normal fill
});

graphixx.useOnPlay((next) => {
  // prepare the entrance…
  next();                                                            // then the "in" timeline
});
```

A few useful functions:

| | |
|---|---|
| `this.findElementByKey("_name")` | find an element by its key |
| `el.setText("…")`, `el.set("x", 960)`, `el.get("opacity")` | read / change an element |
| `el.animateTo({x: 1200}, 25, "ease-out")` | free animation, outside the timeline |
| `el.setFlag("ESP")`, `el.setValue("62%")` | flag, progress bar |
| `gfx.setData("score", 75)` | give a key a value, as CasparCG does (elements and data links) |
| `graphixx.useOnUpdate / useOnPlay / useOnStop` | intercept the commands |
| `this.playTimeline("flash")`, `this.goToAndPlay(0)` | control timelines |

## The full documentation

**Help › API Documentation** opens the complete API reference, with examples and a search field. It explains the life cycle of a template, CasparCG's commands and common pitfalls. *(The built-in reference is written in French.)*

![The built-in help](images/help.png)

> **Compatibility**: code runs in the Chromium of your CasparCG server (version 63 for CasparCG 2.3). The [Project Check](EN-Preview-and-checks#project-check) flags JavaScript features too recent for your server.
