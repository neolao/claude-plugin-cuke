# Entities

**Question**: which data, how many on each side?
**For**: a data model, tables, aggregates and their relations.
**Not this type**: types with behaviour (`type-classes.md`).

## Layout

- The central entity in the middle of the main column, those that depend on it below, those it refers to beside it.

## Conventions

- A line without arrowhead between two entities. The cardinality is written at each end, 8 from the border of the box: `1`, `0..1`, `0..n`, `1..n`.
- The label is the verb of the relation, read from top to bottom or left to right ("places", "contains").
- The key, or the field the text speaks of, is the second line. Never the list of columns: that is a table in the page.

## Pitfalls

- A cardinality on one side only.
- A join table drawn as an entity when it holds no data of its own: write `0..n` on both sides.
- A cardinality the code does not enforce: draw what the schema or the types allow, and say in the text what nothing enforces.
