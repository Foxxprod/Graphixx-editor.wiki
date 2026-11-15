# Data links

Keys fill the main content of an element: the text, the image, the flag, the value of a bar. **Data links** go further: **any setting** of any element can follow data sent by CasparCG.

A few examples:
- the **colour** of a background follows the team colour (`teamColor`);
- the **width** of a bar follows a score (`score`);
- the **position** of the serve indicator follows the server (`serve` = 1 or 2);
- the **opacity** of a "LIVE" banner follows a switch (`live` = `true` / `false`).

## Creating a link

1. Select the element.
2. **Right-click the setting's name** in the Inspector (or its diamond), then **Link to data key (CasparCG)…**.
3. Set up the link:

![The link window](images/data_link.png)

- **Key**: the name of the data field. The list offers the keys already used in the project.
- **Multiply** and **Add** (numeric settings): `value = data × Multiply + Add`.
- **Transition** and **Easing** (numbers and colours): the value slides instead of jumping.

## Spotting linked settings

A linked setting has its **name in blue** and a **link icon** after its value. Hover over the icon to see the key and the formula. Click it to edit the link, right-click it to remove the link.

![A linked setting](images/inspector_link.png)

## Example: the serve indicator

In the tennis demo, the yellow serve dot sits on player 1's row (y = 92) or player 2's row (y = 157). The dot's **Y** setting is linked to the key `serve` with Multiply = 65 and Add = 27:

- `serve = 1` → 1 × 65 + 27 = **92** (player 1);
- `serve = 2` → 2 × 65 + 27 = **157** (player 2).

With a 0.3 s transition, the dot slides from one row to the other:

```
CG 1-20 UPDATE 1 "{\"serve\":\"2\"}"
```

## Conversions

| Setting type | Accepted data |
|---|---|
| Number | `42`, `3.5`, `3,5`. A non-numeric value is ignored |
| Checkbox | `true`, `1`, `yes`, `on` = ticked; `false`, `0`, `no`, `off`, empty = unticked |
| Colour | `#rrggbb` or `#rrggbbaa` |
| Text, list | the value as is |

## Good to know

- **One key can drive several settings**, on several elements at once.
- A key can both fill an element (its key) and drive linked settings.
- If the setting is **animated by keyframes** in the playing timeline, the keyframes keep priority.
- Linked keys appear in the template's field definition (GDD / SPX).
- In JavaScript, `gfx.setData("score", 75)` gives a key a value as if CasparCG had sent it. See [JavaScript code](EN-JavaScript-code).
