---
name: discover
description: "Turns a ticket into Gherkin scenarios the team approves before any code is written. Reads the ticket (GitHub, GitLab, Jira link or identifier, or pasted text), finds in the project what it can find by itself, asks the team only what the ticket leaves open, writes the scenarios under features/, has them reviewed by the gherkin-reviewer agent, then stops and waits for the team's explicit approval. Use when a new need arrives or when the expected behaviour of an existing feature changes. Writes no code, no step definition and no test."
argument-hint: "<ticket link, identifier, or text>"
---

# Discover: from a ticket to approved scenarios

The team no longer writes the code. The scenarios you write here are how it states what the software must do, and what it will check the result against. A scenario the team cannot read, or that hides a decision nobody made, defeats the purpose.

Write the scenarios and talk to the team in the language the project's existing `.feature` files use. With no existing file, use the language of the ticket.

## 1. Read the ticket

The argument is a link, an identifier, or the text itself.

- GitHub: `gh issue view <id> --json title,body,author,labels,comments` (`--comments` alone fails with older versions of `gh`, still installed by some systems). GitLab: `glab issue view <id> --comments`. Jira or another tracker: a connector of the session, if there is one.
- If the session cannot reach the tracker, say so in one line and ask for the ticket's text. Never guess the content of a ticket from its title or its identifier.
- With no argument, ask which ticket.

Read the comments too: decisions are often taken there, after the description was written.

## 2. Read the project

Before asking anything, look for what the project already answers:

- the existing files under `features/` (or wherever the project keeps its `.feature` files): vocabulary, language, how scenarios are grouped, behaviour already specified that the ticket touches;
- the code and its tests, for how the feature behaves today;
- a glossary or domain documentation, when there is one.

## 3. Settle what the ticket leaves open

Write two lists.

**What the ticket states**: each rule, each example, each constraint, with the sentence it comes from.

**What it leaves open**: for each rule, the questions a scenario will have to answer and that the ticket does not: the limit values, what happens on invalid input, on missing data, without the right permission, when the same action is done twice, when two entries overlap or contradict each other (two bookings of the same hours, two prices for one product), when a dependency does not answer.

For each open point:

- a **fact** (how the software behaves today, what a field contains, which roles exist) is yours to find in the project. Do not ask the team what you can read;
- a **decision** (what the software should do) is the team's. Ask it, a few questions per round, each with the option you recommend and why. Continue round by round until no decision is assumed silently;
- a **detail** with one sensible answer, that follows what the project already does (the wording of an error, which of two errors comes first), is not worth a question each. List them together after the questions, under "Unless you object", one line each with the answer you will write. A detail that changes an amount, a right or what is accepted is a decision, not a detail;
- a point the team chooses to leave out is written down as out of scope, not dropped.

Go to step 4 only when every question has its answer. While one waits, no `.feature` file changes: a scenario written on the option you recommend looks decided to whoever opens the file, and is written again when the answer differs. Show in the question itself, with an example, what each option gives.

Never fill a gap with what seems reasonable. An invented rule becomes a scenario the team approves without having decided it.

## 4. Write the scenarios

One `.feature` file per capability of the product, not per ticket: a ticket that changes an existing behaviour changes the existing scenarios, it does not add a second file that contradicts the first.

Rules for every scenario:

- **One behaviour.** One `When`, and the `Then` steps that check its outcome. Two behaviours are two scenarios.
- **An observable outcome.** Each `Then` states something a user or a client of the system can see. Not a database row, not an internal call.
- **What, not how.** No selector, no button label, no URL, no status code, unless the interface or the API is itself what the ticket specifies. "When the customer pays the order", not "When the customer clicks the green button".
- **Concrete values.** "a cart of 3 items worth 45 €", not "a cart with some items".
- **The team's words.** One name per concept, the one the project and the ticket already use, the same in every scenario.
- **A title that states the rule**, so that the list of titles reads as the specification.
- **Readable alone.** A `Background` holds only what every scenario of the file needs to be understood; a reader should not have to scroll up to know the starting state.

Group the scenarios of one business rule under a `Rule:`. Use a `Scenario Outline` when the same rule is checked with different values, not to merge different rules.

Cover each rule the ticket states with its nominal case, its limits, and its failures, as far as step 3 settled them.

## 5. Have the scenarios reviewed

Launch the `cuke:gherkin-reviewer` agent. Give it the paths of the `.feature` files you wrote or changed, the text of the ticket, and the answers the team gave in step 3.

- Fix every finding of high or medium level, then launch the review again on the files you changed. Stop when a review returns no finding of those levels.
- A finding you can only fix by taking a decision goes back to the team, as in step 3.
- A finding you believe wrong: say why to the team, do not drop it silently.

## 6. Ask for approval, and stop

Show the team:

1. the scenarios, in full, file by file: the Gherkin text itself, however long. The team cannot approve what a table of cases sums up; such a table may come before the text, never instead of it. When scenarios that existed before change, show first a table with one row for each scenario or example changed or removed: what it said, what it says now, and why. The team approved the old ones, and the full text of the new ones does not show what disappeared;
2. the decisions taken in step 3, one line each;
3. what was left out of scope;
4. the low-level findings left open, if any.

Then ask for explicit approval and wait. Apply the changes the team asks for, review again when a scenario's meaning changed, and ask again. The scenarios are approved only when the team says so: silence, or an answer about something else, is not an approval.

Once approved, say which files were written and that `/cuke:build` implements them. List the decisions the scenarios do not show (the format of a file, a case left without a scenario): `/cuke:build` may run in another session, started by someone else, that knows only the ticket and the scenarios. Add, under their own title, the points that still wait for an answer of the team, each with an example and the option you recommend: otherwise that session settles them without knowing they were asked. Give them as a text ready to paste in the ticket, and offer to post it when the session can reach the tracker. Post it only if the team says yes. Do not commit unless asked.

## What this command never does

- It writes no step definition, no test and no production code: that is `/cuke:build`.
- It keeps no list of work in the repository: the ticket lives in the team's tracker.
