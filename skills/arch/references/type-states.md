# States

**Question**: which states does a thing go through, and what makes it change?
**For**: the life cycle of an order, a connection, a job, a document.
**Not this type**: the steps of a process (`type-flow.md`): a state is what the thing *is*, not what is done to it.

## Layout

- The normal path on one column, from the first state at the top to the last at the bottom.
- Failure states and abnormal ends on the side, at the height of the state that leads there.
- A way back (retry, reopen) goes around the column by the opposite side.

## Conventions

- A state is a box named by an adjective or a participle, as the code names it.
- **The start** is a solid dot, `<circle r="6"/>`, above the first state. **An end** is a circled dot, `r="8"` hollow and `r="4"` solid, under or beside a final state. Their links have no label.
- Each transition carries what triggers it: `event`, or `event [condition]` when two transitions leave the same state on the same event.
- A transition possible from every state is not drawn from each: a legend row says it.

## Pitfalls

- More transitions than twice the number of states: two cycles are mixed, split them.
- A state with no exit that is not marked as an end.
- A transition the code allows but no caller uses: draw it, and say so in the text.
