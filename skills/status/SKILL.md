---
name: status
description: "Runs the project's scenarios and lists each one with its result and the evidence of the run: passed, failed, undefined or pending, the report file, and the video for a scenario that drives a user interface. Use at any time to see which scenarios the project honours right now. Changes no code and fixes nothing."
argument-hint: "[.feature file or folder]"
---

# Status: which scenarios pass, with the evidence

The team checks the project through its scenarios. This command answers one question: which scenarios does the code honour right now, and what shows it.

Talk to the team in the language of the project's `.feature` files.

## 1. Run

Find how the project runs its scenarios: the manifest, the CI configuration, the README. Run them, all of them or only the file or folder given as argument, with the runner's report written to a file, and with the project's recorded run when it has one, for the videos of the scenarios that drive a user interface.

If the project has no scenario runner, say so in one line, say that `/cuke:build` sets one up, and stop.

If the run itself breaks (the runner does not start, a dependency is missing), show the error as it is. Do not repair the project: this command changes nothing.

## 2. Report

For each `.feature` file, then each `Rule`, list every scenario with its result:

- **passed**;
- **failed**: the step that failed and the message, as the runner gave them;
- **undefined**: at least one step has no definition, which ones;
- **pending** or **skipped**: as the runner reports it.

Then:

- the totals by result;
- the command you ran, and the branch and commit it ran on, with whether the working tree had uncommitted changes;
- where the evidence is: the report file, and the video of each scenario that has one.

Report only what this run gave. Never carry over a result from an earlier run or from what the code looks like.

When the whole suite was run and the project has a `.cuke/dashboard.json`, invoke the `cuke:publish` skill for the scenarios.

## What this command never does

It writes no code, no test and no step definition, and it does not commit. A failing scenario is reported, not fixed: fixing is `/cuke:build`.
