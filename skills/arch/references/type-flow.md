# Flow

**Question**: which path does a piece of data or a process follow?
**For**: steps with their branches, an algorithm, a pipeline.
**Not this type**: several participants that talk to each other (`type-sequence.md`).

## Layout

- Top to bottom. The normal path on one column; the secondary branch (failure, rare case) leaves on the side, then comes back or stops there.
- The start and the end are boxes with round ends (`rx` equal to half the height).

## Conventions

- **The shape says the role**: rectangle for a step, diamond for a decision, round ends for the start and the end.
- The diamond has the width and height of a box: `<polygon points="cx,y x+w,cy cx,y+h x,cy"/>`. Its question holds in three words.
- Three exits at most per diamond, each with its answer on the link. The normal exit goes down, the others leave on the side.
- A step is a verb and its object ("validate the cart").
- Branches that join do so on a solid dot, before the next step.

## Pitfalls

- A diamond with one exit is a step.
- A loop back that crosses the column: it goes around by the side opposite the secondary branch.
