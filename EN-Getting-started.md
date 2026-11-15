# Getting started: a lower third in 10 minutes

This tutorial builds an animated name/title lower third, filled by CasparCG.

![The finished lower third](images/lower_third.png)

## 1. Create the project

**File › New** creates a project with a `root` composition, 1920×1080 at 50 frames per second. To rename and set it up, click its name at the top of the **Layers** panel: the **Inspector** then shows the composition settings.

![Composition settings](images/comp_settings.png)

To judge the result in context, pick a demo background (stadium, tennis court, colour bars…) with **View › Demo Background**. It is never exported.

## 2. Type the name

1. Take the **Text** tool (`T` key), click on the canvas and type `CAMILLE MARTIN`.
2. In the Inspector, **Text** section, choose the font, size and weight.
3. Still in the Inspector, give it the **Key** `_name`. This is the name of the field CasparCG will fill.
4. Create a second text the same way for the job title, with the key `_title`.

> Keys often start with `_` by convention, but it is not required.

## 3. A background that follows the length of the name

1. Take the **Rectangle** tool (`M` key) and draw a background behind the name.
2. Select **the rectangle and the text** (Ctrl+click), then **Layer › Use as Text Background**. The background width now follows the text. The *Offset* setting adds a margin, and the anchor follows the text alignment.

A short or very long name is always nicely framed. See [Text](EN-Text#a-background-that-follows-the-text).

## 4. Animate the entrance

The **`in`** timeline is the entrance animation.

1. Put the playhead on frame 0, select the background, set **Scale X** to 0 % and click the diamond ◇ next to the setting: a keyframe is added.
2. Go to frame 16 and set **Scale X** to 100 %: a second keyframe appears.
3. Do the same with the **Opacity** of the texts, a few frames later.
4. For smoothness, select the keyframes and use **Animation › Easing…**, or open the graph editor.

The **`out`** timeline holds the exit animation, played by CasparCG on `STOP`. See [Animation](EN-Animation).

## 5. Test it

Open **File › Preview** (F5). The preview plays the real template in Chromium. In the **Key · Value** table, type a value for `_name` and `_title`, then click **UPDATE** and **PLAY**.

![The preview](images/preview.png)

## 6. Export and go on air

1. **File › Export HTML Template…**, then save `lowerthird.html` in CasparCG's `templates` folder.
2. In CasparCG:

```
CG 1-20 ADD 1 "lowerthird" 1 "{\"_name\":\"CAMILLE MARTIN\",\"_title\":\"Head coach\"}"
CG 1-20 STOP 1
```

That's it. To go further, see **[Driving graphics from CasparCG](EN-Driving-graphics-from-CasparCG)**.
