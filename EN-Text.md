# Text

<img src="images/inspector_text.png" align="right" alt="Text settings" width="300">

## Typography

In the Inspector's **Text** section:

- **Content**: the default text, replaced by CasparCG's data when the element has a key.
- **Font**: the list shows each font in its own style. The project's fonts come first. You can also drag a font from **Assets › Fonts**.
- **Size**, **Weight** (100 to 900), **Style** (italic).
- **Tracking** (letter spacing) and **Leading** (line spacing).
- **Align H** (left, centre, right, justified) and **Align V** (top, centre, bottom).
- **Case**: uppercase, lowercase, capitalized. Incoming data is transformed automatically.

Text can also have a **gradient fill**, a **stroke**, a **text shadow** and a **background box** (*Box*).

> **Fonts on air**: a font installed on your computer is not necessarily installed on the CasparCG server. Graphixx automatically embeds the installed fonts used by your texts (**File › Embed Missing Fonts**, and a setting in **Preferences › Fonts**). The [Project Check](EN-Preview-and-checks#project-check) lists the missing ones.

<br clear="right">

## Layout: the three modes

**Layout** section:

| Mode | Behaviour | Typical use |
|---|---|---|
| *(no box ticked)* | One line, fixed width. A text that is too long overflows | Short, controlled titles |
| **Squeeze** | One line. If the text is too long, it is **squeezed horizontally** to fit its box | Player and team names |
| **Multiline** | Automatic line wrapping within the width of the box | Quotes, long texts |
| **Auto width** | The box takes the width of the text | Texts paired with a background that follows them |

## A background that follows the text

To make a rectangle (or an ellipse, an image) take the width of a text:

1. Select **the text and its background(s)**, in any order.
2. Choose **Layer › Use as Text Background**.

In the background's **Text fit** section:
- **Width of**: the text it follows;
- **Offset**: the margin added to the text width;
- **Pivot = align**: the background grows from the side the text is aligned to (to the right for a left-aligned text, both ways when it is centred).

The background adapts in the editor and on air, with every new piece of data.

![Background following the name](images/lower_third.png)

## Ticker (scrolling text)

**Ticker** section:
- **Mode**: `left`, `right`, `up` or `down` (scrolling direction);
- **Speed**: the speed in pixels per second;
- **Gap**: the space before the text repeats.

The text loops, in the editor as in the template.
