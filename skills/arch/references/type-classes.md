# Classes

**Question**: which types, and how do they relate?
**For**: classes, interfaces, records, unions, linked by inheritance, implementation, association, composition or use.
**Not this type**: modules or services (`type-bricks.md`); tables and cardinalities (`type-entities.md`); what happens at run time (`type-sequence.md`).

The drawing follows UML.

## Layout

- The main chain on one column, following the links of use.
- The interface or parent of a type of the chain is on its row, in the next column, so the inheritance link is horizontal.
- The tops of the boxes of a row are aligned. The next row starts under the tallest one. A horizontal link leaves at mid-height of the name compartment.

## The box

Three compartments separated by a horizontal line (1, opacity 0.6), corners `rx="3"`:

1. **The name**, centred, 14, weight 600, at `y + 20` in a compartment of 30. An interface, an abstract class or an enumeration has its stereotype above (`«interface»`), 11 italic, at `y + 17`, the name then at `y + 35` in a compartment of 44.
2. **The attributes**, `name: Type`.
3. **The methods**, `name(param: Type): Return`.

- One member per line, `ui-monospace` 12, left aligned at `x + 10`, 18 between lines, visibility first (`+`, `-`, `#`).
- A compartment of members is 8 + 18 × its lines high; an empty one keeps 12.
- One width for all the boxes: the longest line at 7.2 per character plus 20, rounded up to a multiple of 4.
- Only the members the text speaks of, and those that carry a link.

## Relations

| Relation | Line | End |
|---|---|---|
| inherits | solid | hollow triangle, parent side |
| implements | dashed `6 4` | hollow triangle, interface side |
| association: an attribute that refers to the other type | solid | open arrow, labelled with the attribute |
| dependency: uses or creates the other type without keeping it | dashed `6 4` | open arrow, labelled |
| composition: contains, and the content lives with the container | solid | solid diamond on the container side, multiplicity on the other |

- Hollow triangle, tip at (`x`, `y`), to the right: `<polygon points="x,y x-12,y-7 x-12,y+7"/>`, filled with the box fill. The line stops at its base.
- Open arrow, to the right: `<path d="M x-10 y-6 L x y L x-10 y+6" fill="none"/>`, the only diagonal the charter allows.
- Solid diamond, on the bottom border of the container at (`x`, `y`): `<polygon points="x,y x-6,y+8 x,y+16 x+6,y+8"/>`; the line starts from its opposite tip.
- Each end used has its row in the legend.

## Pitfalls

- Listing every member: the box becomes a page of code.
- More than nine types: split by role.
