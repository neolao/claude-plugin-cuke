---
name: arch
description: "Draws the architecture of the project as it is in the code, so the team can check it without reading the code: one SVG diagram per question (what it is made of, who depends on whom, what happens during a scenario, which data), each in a page of docs/architecture/ that explains the answer and cites the file and line proving every link. Use at any time to check the structure, when taking over a project, or to refresh the diagrams a change made stale. Changes no code."
argument-hint: "[question, module, or .feature scenario]"
---

# Arch: the structure of the code, drawn

The team does not write the code. It checks the architecture on these diagrams, so a link that is not in the code, or a missing one, makes it approve something that does not exist. Draw what the code does, never what it should do or what its documentation says.

Talk to the team in the language of the project's `.feature` files. Write the pages and the diagrams in English unless the project's documentation is in another language.

## 1. Choose the questions

A diagram answers **one** question, that you can write in one sentence before drawing.

- **With an argument**: the question it asks, or the module or scenario it names.
- **Without one, and no page in `docs/architecture/` yet**: the questions a newcomer would ask to judge the structure. Always "What is it made of, and who depends on whom?". Then only those the code gives something to draw for: what happens during the most important scenario, which data and how they relate, which states a central thing goes through.
- **Without one, and pages exist**: refresh. For each page, compare the commit in its header with `HEAD` (`git diff --name-only <commit> HEAD`), and redo the pages whose cited files changed, or whose question a new file answers. Leave the others untouched. Then see whether the code raises a new question.

Draw only when the answer has at least one of these: an element linked to two others or more, a loop, a branch whose sides lead to different places, several participants answering each other. Otherwise, a sentence says it: write the sentence, no diagram.

## 2. Read the code

For each question, list the elements and the links **from the code**: the imports, the calls, the types, the schema, the manifests. For each link, note the `path:line` that proves it, with the number taken from `grep -n`, never counted by hand.

- Not found in the code: not drawn.
- Decided at run time (injection, configuration, a name in a string), so that no line proves it: drawn with a `?` in its label, and listed under "Not verified" in the page.
- A dependency that looks wrong (a cycle, business code that imports the database client) is drawn like the others. It is what the team is looking for: mark it, as the charter says, and name it in the text.

## 3. Choose the type

| The question | Type | File |
|---|---|---|
| What is it made of, who depends on whom? | Bricks | [references/type-bricks.md](references/type-bricks.md) |
| Which types, and how do they relate? | Classes | [references/type-classes.md](references/type-classes.md) |
| Which data, how many on each side? | Entities | [references/type-entities.md](references/type-entities.md) |
| What happens, in which order, between whom? | Sequence | [references/type-sequence.md](references/type-sequence.md) |
| Which path does a piece of data or a process follow? | Flow | [references/type-flow.md](references/type-flow.md) |
| Which states does a thing go through? | States | [references/type-states.md](references/type-states.md) |

One type per diagram. Read [references/charter.md](references/charter.md), then the file of each type you use.

## 4. Compose

- **Nine elements and twelve links at most**, all at the same level of detail. Beyond that, group ("the three workers") or make an overview and a zoom: two diagrams. When you group, the page says what the group holds.
- **Only what serves the question.** Remove an element: if the answer does not change, it stays out.
- **An element carries its name in the code**, unchanged, the same in the text and in every diagram.
- **A link says what it carries**, in four words at most: a verb or a piece of data. Exception: when every link means the same thing, the legend says it once.
- **One marked point at most**: the cycle, the wrong dependency, the gap. Nothing to point at, nothing marked.

Write the plan first, in the format of the charter, then compute the drawing from it. Never use Mermaid, PlantUML or another language that places the elements for you.

## 5. Write the page

One page per question, `docs/architecture/<question-in-a-few-words>.md`, with its diagram next to it, `<same-name>.svg`:

```markdown
# <the question>

As of <date>, commit `<short hash>`.

<the answer, in full, in text: it can be understood without the diagram>

![<what the diagram shows>](<name>.svg)

## Evidence

| Link | Proof |
|---|---|
| `Search route` → `searchProducts` | `src/app.ts:11` |

## Not verified

<the links marked `?`, and why no line proves them; no section when there is none>
```

- Every link of the diagram has its row in "Evidence", and every row has its link in the diagram.
- `docs/architecture/README.md` lists the pages, one line each: the question, and the link.

## 6. Check before showing

1. Open each `path:line` of "Evidence": the line proves the link, in the direction drawn.
2. Take the opposite path: from the imports of the files the diagram covers, look for a link you did not draw. A missing dependency misleads as much as an invented one.
3. Check the drawing against the last section of the charter. If the session can turn the SVG into an image (a browser, `rsvg-convert`, ImageMagick), do it and look at the result.

Then give the team, for each page: the question, the answer in two sentences, the path, and the marked point if there is one. After a refresh, say which pages changed and what changed in the structure, and which pages did not need it.

When the project has a `.cuke/dashboard.json`, invoke the `cuke:publish` skill for the pages written.

Do not judge the architecture here: `/cuke:audit` does. Do not commit unless asked.
