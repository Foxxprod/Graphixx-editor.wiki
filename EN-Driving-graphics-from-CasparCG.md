# Driving graphics from CasparCG

A Graphixx template is a **standalone `.html` file**. Copy it into the `templates` folder of the CasparCG server, then drive it with the usual `CG` commands, from your control software, CasparCG Client or a script.

## Keys

An element's **Key** (at the top of the Inspector) is the name of the data field that fills it.

| Element | The data received… |
|---|---|
| Text | replaces the content |
| Image Loader | loads the image (URL, or code of an image set) |
| Flag | picks the flag by its IOC code |
| Progress Bar | sets the value (`65`, `65%`, `12/20`), animated |
| QR Code | changes the content |
| Nested composition | acts as a prefix: `_row1._name` fills the `_name` element of the `_row1` composition |

To drive **any other setting** (colour, width, position…), use **[data links](EN-Data-links)**.

## Commands

```
CG 1-20 ADD 1 "scoreboard" 1 "{\"_name1\":\"M. DURAND\",\"_flag1\":\"FRA\"}"   load and play the entrance
CG 1-20 UPDATE 1 "{\"_pts1\":\"40\"}"                                          update
CG 1-20 NEXT 1                                                                   next step
CG 1-20 INVOKE 1 "flash"                                                         trigger a timeline or a function
CG 1-20 STOP 1                                                                   play the exit
```

Data can be sent as **JSON** or in CasparCG's **XML** format (`<templateData><componentData id="f0">…`).

## In, out, update

![Composition settings](images/comp_settings.png)

Click the composition's name at the top of the Layers panel to show its settings. In the **Playout** section, each command is mapped to a timeline and a start frame:

| Command | Default |
|---|---|
| `play()` | plays the `in` timeline from frame 0 |
| `stop()` | plays the `out` timeline, then removes the graphic (**remove** box) |
| `next()` | plays the `next` timeline, or resumes after a stop point |
| `update()` | plays the `update` timeline, if there is one, with every new piece of data |

The **Hidden until play()** option keeps the template invisible until `PLAY` is received, even if data arrives first.

> **The graphic vanishes at once on STOP?** Check that `stop()` points to an `out` timeline with a duration and keyframes. Also check that no script hides the graphic before the exit ends.

## Test data

The **Test Data** section of the composition settings (*Key · Value* table or JSON) stores sample data. The [preview](EN-Preview-and-checks) sends it with the **UPDATE** button. It is saved in the project, never in the template.

## CG INVOKE

Two ways to answer `CG INVOKE`:

- **Timeline trigger**: in the timeline, the *invoke* field names the timeline. `INVOKE 1 "flash"` plays it.
- **Invoke function** (**Code › Add Invoke Function**): a JavaScript function with parameters, for example `INVOKE 1 "setScore(3, 2)"`.

Both can be tested from the preview, with the *invoke* field and the **INVOKE** button.

## Control software

The template contains the **definition of its fields** in **GDD** format (and the **SPX** definition). Compatible software builds the input form automatically. **File › Export Template Definition…** also writes this definition to a separate file. The **Field** box in the Inspector exposes an element without a key in this definition.
