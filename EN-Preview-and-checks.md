# Preview and checks

## The Preview

**File › Preview** (`F5`) opens the **Preview** panel. It exports the template and plays it in a real **Chromium** engine, as CasparCG does: what you see there is what goes on air.

![The preview](images/preview.png)

- **UPDATE**, **PLAY**, **NEXT**, **STOP**, **REMOVE**: CasparCG's commands.
- **INVOKE**: type a timeline name or a function call (`setScore(3, 2)`).
- **Auto**: sends the data again automatically after every change.
- **XML**: sends the data in CasparCG's XML format instead of JSON.
- **Key · Value / JSON table**: the composition's test data.
- **The console** (on the right): the calls sent and the messages of the JavaScript code, errors included.
- **The background** (list at the top): transparent, black, colour bars or a photo, to judge the graphic in context.

## Interlace preview

**View › Interlace Preview (1080i)…** simulates interlaced broadcast (1080i50). It reveals the flicker of thin horizontal lines and the combing of fast moves. You choose:
- the mode: woven frame, even field or odd field;
- the field order;
- the cadence.

## Project Check

**File › Check Project (self-contained, CasparCG)…** inspects the project before going on air:

![Project Check](images/project_check.png)

- **Self-contained**: a font that is not embedded, an image referenced by a local path (missing on the server) or loaded from the internet.
- **CasparCG compatibility**: JavaScript too recent for the Chromium version of your server. Pick the version at the top right: 2.3, 2.4 or 2.5.
- **Animation**: an animation that starts before the element appears (it "pops in"), or that is still running when it disappears.
- **Assets**: a flag with an unknown code, a missing file.

**Double-click a row** to jump to the element or the code concerned. The **Embed missing fonts** button fixes the fonts in one click.

The Project Check also runs automatically on export when it finds a blocking problem.
