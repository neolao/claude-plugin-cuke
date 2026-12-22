# Sequence

**Question**: what happens, in which order, between whom?
**For**: participants (modules, services, people) that answer each other over time, typically one scenario.
**Not this type**: a single process that moves forward with no exchange (`type-flow.md`); the states of a thing (`type-states.md`).

## Layout

- One column per participant, its box at the top, in the order they come in: the one that triggers on the left.
- Under each box, its lifeline: a vertical line dashed `2 4`, opacity 0.6, down to the last message.
- An activation bar shows how long a call lasts: a rectangle 12 wide centred on the lifeline, from the message received to its return, border 1.25, filled with the page colour. Arrows leave from and arrive at the edge of the bar.
- Messages are horizontal arrows, the first at the top, 44 between two messages.
- The gap between two columns is wide enough for the longest label that crosses it.
- Five participants and ten messages at most. Beyond that, two sequences: the normal case, then the failure.

## Conventions

- The label is above the arrow, 8 from the line: the call or the data.
- A return is a dashed arrow in the other direction. A call whose result is used afterwards always has its return, labelled with what it gives back.
- A participant that calls itself: `M x y H x+32 V y+20 H x`, the label on the right.
- A repetition or a condition is a UML fragment: a frame around its messages, its operator in a tab at the top left (`loop`, `alt`, `opt`, 12, weight 600), and the condition in brackets just to the right. An `alt` is cut by a dashed line between its branches, each with its condition. The left edge of the frame is far enough from the first lifeline for the tab and the condition to fit before it.
- No number on the messages: the vertical order gives it.

## The plan

`participants` and `messages` replace `elements` and `links`. A fragment is written at its place in the list (`loop [condition]`, `alt [condition]`, `else [condition]`), its messages indented. A line `activations` says, for each participant, from which message to which its bar runs.

## Pitfalls

- A participant with no message: remove it.
- Two messages at the same height: the order becomes ambiguous.
- A step the code does not take in this scenario: a sequence shows one path, name it in the title.
