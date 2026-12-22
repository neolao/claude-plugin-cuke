# Graphic charter

Every diagram is drawn this way, whatever its type. The file of the type gives its layout and its own signs; it does not redefine what follows.

## Principles

- **Three levels, read in this order**: the boxes, then the marked point, then the links and their labels. When everything weighs the same, the diagram reads as a grid of lines.
- **Colour repeats, it never carries information alone.** Thickness, dash, shape or a word says it first. A colour-blind reader, or a black and white print, loses nothing.
- **Nothing decorative**: no shadow, no gradient, no icon, no rotated text.
- **You place everything yourself**, from the plan.
- **Order is carried by position** (top to bottom, left to right), importance by thickness, category by dash, shape or a word. Boxes of different sizes would say "more important": all boxes have the same size.

## Grid and measures

Every position and size is a multiple of 4.

| Element | Value |
|---|---|
| Margin around the drawing | 20 |
| Width of a box | 8 × the number of characters of the longest name, plus 24, rounded up to a multiple of 4 |
| Height of a box | 44 with the name only, 56 when one box has a second line |
| Gap between two boxes | at least 60; when a horizontal label crosses it, 7 × its characters plus 40 |
| Corners of a box | `rx="6"` |
| Gap between a label and its line | 8 |

All the boxes of a diagram have the same width and height. Only class boxes vary in height (`type-classes.md`).

A box carries its name. A second line exists only when the type allows it, never as filler ("service", "module").

## Lines

| Role | Width | Style | Opacity |
|---|---|---|---|
| Border of a box | 1.25 | solid | 1 |
| Border of the marked box | 2.5 | solid | 1 |
| Border of an external box | 1.25 | dashed `5 4`, no fill | 1 |
| Link | 1.25 | solid | 0.6 |
| Marked link | 2.5 | solid, accent | 1 |
| Optional, asynchronous or return link | 1.25 | dashed `5 4` | 0.6 |
| Frame that groups | 1 | dashed `2 4` | 0.6 |

## Colours

Safe for colour-blind readers (from Okabe-Ito). Written `light-dark(light, dark)`.

| Role | Light | Dark | The sign it repeats |
|---|---|---|---|
| Ink: borders, links, text | `currentColor` | `currentColor` | none |
| Accent: the marked point | `#0072B2` | `#56B4E9` | thick line |
| Fill of a box | `#eef2f9` | `#1f2836` | none |
| Fill of a repeating frame (`loop`) | `#fdf0d5` | `#3a2c12` | the tab of the frame |
| Fill of a choosing frame (`alt`, `opt`) | `#ececef` | `#2a2d33` | the tab of the frame |
| Fill of the legend | `#f6f7f9` | `#1d2129` | its frame and title |
| Page | `#ffffff` | `#1a2029` | none |

Never red, green or purple: colour-blind readers confuse them with each other or with blue. Use a colour only for a role of this table.

## Text

| Role | Size | Weight | Opacity |
|---|---|---|---|
| Name of an element | 14 | 600 | 1 |
| Second line, link label, legend | 12 | 400 | 0.75 |

- Font `system-ui, sans-serif`. A technical value (path, type, field) is in `ui-monospace, monospace`.
- The name is centred in its box: at `y + 27` in a box of 44, at `y + 25` with the second line at `y + 43` in a box of 56.
- Sentence case. No text under 12, except the stereotype of a class.

## Links

- **Right angles only**: a `<line>` with `x1 = x2` or `y1 = y2`, or a `<path>` made of `M`, `H` and `V`.
- **They stop at the border of the boxes** and never pass behind or through one. They go around by a free corridor.
- **No crossing, no overlap.** Two parallel links are at least 12 apart.
- **Two links to the same box** join on a solid dot (`r="3"`) before the arrowhead, or arrive at two points at least 12 apart.
- **The arrowhead** is a solid triangle, 9 long and 9 wide, its tip on the border of the target. Class diagrams use the UML ends of their file.
- **The label** is above a horizontal segment or to the right of a vertical one, 8 from the line, in an empty space. Never on a line, never on a box.

## Roles of a box

| Role | Drawing |
|---|---|
| Ordinary | solid border 1.25 |
| Marked | border 2.5 of the accent |
| External: a system the project does not own | dashed border, no fill |
| Storage: a file, a database, a queue | ordinary, with a second horizontal line 6 under the top border |

## Legend and title

- Every sign that no label explains has its row in the legend. A sign absent from the diagram has none. No such sign, no legend.
- A row shows the sign itself, drawn as in the diagram, then its meaning 12 to its right.
- The legend is in a frame under the drawing, 24 below its last element, on the left margin: `<path d="M x y H x2 V y2 H x Z">`, border 1 at opacity 0.35, the legend fill. Title `Legend`, 12, weight 600, at `x + 12`, `y + 20`. First row at `y + 44`, 28 between rows, 16 under the last one.
- `<title>` is the first child of `<svg>`: one sentence saying what the diagram shows. The `<svg>` has `role="img"`.

## The plan, before the drawing

Write the plan first, compute the drawing from it, and keep the plan in the SVG, in a comment right after `<title>`. It is the plan that is read and changed later, not the coordinates.

```
<!-- plan
question: what is the search made of, who depends on whom?
type: bricks
grid: 1 column x 2 rows, box 152 x 44, vertical step 104
chain: A1 > A2
elements:
  A1 Search route | - | ordinary
  A2 searchProducts | - | ordinary
links:
  A1 -> A2 : passes the text
legend: none
-->
```

- **One cell per element**: the column is a letter, the row a number. Each line gives the cell, the name, the second line or `-`, and the role.
- **The main chain first**: the longest sequence of links the text follows. It fills one column, from top to bottom, without a gap. The rest is placed beside the link of the chain it belongs to.
- **One line per link**: `from -> to : label`, then `| dashed` or the sign of the type. A link that goes around says by where: `| by the right`.
- **Coordinates follow from the plan**: `x = 20 + (column - 1) × horizontal step`, `y = 20 + (row - 1) × vertical step`, the step being the size of the box plus the gap.
- A comment cannot contain `--`: write a dash alone.
- **To change a diagram**, change its plan, then compute the whole drawing again. Never move a coordinate by hand.

## The SVG

Written in this order: legend frame, frames, links, arrowheads, boxes, names, other texts.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 296 188" width="296" height="188" role="img" font-family="system-ui, sans-serif">
  <title>The search route passes the text to searchProducts</title>
  <!-- plan ... -->
  <style>svg{color-scheme:light dark;color:light-dark(#1f1f1f,#e6e6e6);background:light-dark(#ffffff,#1a2029)}</style>
  <g fill="none" stroke="currentColor" stroke-width="1.25" stroke-opacity="0.6">
    <line x1="96" y1="64" x2="96" y2="115"/>
  </g>
  <g fill="currentColor" fill-opacity="0.6">
    <polygon points="96,124 91.5,115 100.5,115"/>
  </g>
  <g fill="light-dark(#eef2f9, #1f2836)" stroke="currentColor" stroke-width="1.25">
    <rect x="20" y="20" width="152" height="44" rx="6"/>
    <rect x="20" y="124" width="152" height="44" rx="6"/>
  </g>
  <g fill="currentColor" font-size="14" font-weight="600" text-anchor="middle">
    <text x="96" y="47">Search route</text>
    <text x="96" y="151">searchProducts</text>
  </g>
  <g fill="currentColor" font-size="12" opacity="0.75">
    <text x="104" y="98">passes the text</text>
  </g>
</svg>
```

Escape `<`, `>` and `&` in names and labels.

## Before showing it, compute again

- The file is well-formed XML.
- Each text fits in its box: 8 per character at 14, 7 at 12.
- The `viewBox` ends 20 after the lowest element and 20 after the rightmost one, labels included.
- No link goes through a box, no two links cross, no label touches a line or a box.
- Each colour repeats a sign that reads without it.
- The drawing and its plan say the same thing: same elements, same links, same directions.
