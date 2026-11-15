# Animation

![The timeline](images/timeline.png)

## Keyframes

Every setting with a diamond ◇ in the Inspector can be animated.

1. Put the playhead on a frame.
2. Click the setting's diamond ◇: it fills ◆ and a keyframe is added with the current value.
3. Go to another frame and change the value: once a setting is animated, the keyframe is created automatically.

With **Auto-key** (`Shift+K`), every change adds a keyframe. For a quick animation of position, scale and rotation, `K` adds a full transform keyframe.

In the timeline:
- drag keyframes to move them, and draw a rectangle to select several;
- **`J` / `L`** jump to the previous / next keyframe;
- **Space** plays or pauses.

> 🔴 **Red keyframe**: a keyframe outside the range where the element is visible (*In / Out*, **Layer** section) is shown in red. Hover over it to see why. It is often why an element "pops in" instead of animating.

### Copy and paste

- **Ctrl+C / Ctrl+V** copies elements. If they have keyframes, Graphixx asks whether to paste them too.
- **Ctrl+Shift+V** pastes without the keyframes.

## Easing

Easing sets the acceleration between two keyframes. Select keyframes, then **Animation › Easing…**: pick a preset (*ease-out*, *ease-in-out*, *out-expo*, *out-back* with a slight overshoot…), or draw the curve.

## The graph editor

The timeline's **Graph Editor** button (`Shift+F3`) shows the value curves of the animated settings. You can:
- move keyframes in time and value;
- pull the **Bézier handles** to shape the acceleration;
- zoom with the mouse wheel (value) or Ctrl+wheel (time).

![The graph editor](images/lower_third.png)

## Several timelines per composition

Each composition has several **named timelines**, picked from the list at the top left of the timeline:

| Timeline | Usual role |
|---|---|
| `in` | The entrance, played by `PLAY` |
| `out` | The exit, played by `STOP` |
| `update` | An animation played on every `UPDATE` (a flash on the score, for example) |
| `next` | The next step, played by `NEXT` |
| *your own* | Triggered by `CG INVOKE` or by code |

For each timeline you set the duration and what happens on the last frame:
- `hold`: keep the last frame;
- `hide`: hide the graphic;
- `loop`: loop;
- `reset`: go back to the start.

The values reached at the end of a timeline are kept when the next one starts: the exit starts from the state of the entrance.

The link between CasparCG commands and timelines is set in the **Playout** section of the composition settings. See [Driving graphics from CasparCG](EN-Driving-graphics-from-CasparCG#in-out-update).

## Stop points, markers and actions

- **Stop point** (red STOP sign, **Code › Add Stop Point at Playhead**): playback stops on this frame and waits for `NEXT` or `STOP`. Useful for an entrance in several steps.
- **Marker** (**Animation › Add Marker**): a named cue on the timeline.
- **Action** (**Animation › Add Frame Action**): a short JavaScript run on a given frame. See [JavaScript code](EN-JavaScript-code).
- **Reversing a timeline** (*Reverse* button in the composition settings): builds an exit automatically from the entrance.
