# Bricks and dependencies

**Question**: what is it made of, who depends on whom?
**For**: modules, services, packages, files, and what links them.
**Not this type**: types with inheritance or composition (`type-classes.md`); what happens at run time (`type-sequence.md`).

## Layout

- What depends is above what it depends on: the entry of the system at the top, the storage at the bottom. An arrow that goes up is then visible at once.
- The main chain on one column. What serves a single element is on its row, in the next column.
- A layer (interface, business, infrastructure) is a frame that groups, titled at its top left. Two levels of nesting at most.

## Conventions

- All the arrows have the same meaning, "depends on" by default, and the legend says it. Never mix "depends on" and "calls".
- A system the project does not own is an external box. A file, a database or a queue is a storage box.

## Pitfalls

- Drawing every module: keep those the question needs, group the rest.
- A link in each direction between two boxes is a cycle: draw both links and mark it.
- Tests that import the code are not part of the structure: leave them out, unless the question is about them.
