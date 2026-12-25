---
name: perf
description: "Measures the execution time and the peak memory of each scenario. The first time in a project, adds the measurement command and the CI job that records a dated measure in docs/performance/ at each merge on the main branch. Afterwards, measures locally and shows the result next to the recorded measures, without recording it. At the end of /cuke:build, measures the code before and after the change on the same machine. Use to set up the performance record, or at any time to see how speed and memory change from one implementation to the next. Judges nothing: it shows the numbers."
argument-hint: "[.feature file]"
---

# Perf: how fast, how much memory, compared with before

Performance here is measured, dated and recorded, never estimated. The recorded measures all come from CI, so that they come from the same kind of machine. A measure taken on a laptop is an indication and is never recorded.

Talk to the team in the language of the project's `.feature` files.

## 1. Is the record set up?

It is when the project has both a measurement command and a CI job that runs it at each merge on the main branch. If one is missing, do step 2. If both exist, go to step 3.

## 2. Set up the record (first time only)

If the project has no scenario runner, say that `/cuke:build` sets one up, and stop.

### The measurement command

Write it in the project's stack, with the tools the project already has, next to its other development scripts, and expose it the way the project exposes its commands (a package script, a make target).

What it does:

1. List the scenarios, or those of the file given as argument.
2. **Time, measured warm.** In a single process, run the scenarios one after the other through the BDD runner, then again, pass after pass. A scenario leaves the next passes once it has run 30 times, or once it has used 2 seconds and run at least 3 times: a slow scenario does not make the whole suite repeat 30 times. For each scenario run 10 times or more, drop the first third of its runs, and keep the median of the others; with fewer runs, keep the median of them all. On 76 scenarios of a web page, the median of 3 runs changed less from one measure to the next (36 ms) than that of 5 runs without the first (56 ms), in 40 % less time. `duration_ms` is the time of the scenario's steps and hooks as the runner reports it. Keep open from one pass to the next a tool that is slow to start, such as a browser: closed after each pass, it adds its start to the first scenario that uses it, every time.
   A new process per run would measure the start of the runtime and of the framework: on a small API, about 190 ms of start-up hid a scenario of 2 ms, and a search made 5 ms slower did not show.
3. **Memory, measured apart.** Run each scenario alone in its own process, 3 times, and keep the median. Several of these processes may run at once, up to half the processors: each has its own memory. Never while the time is being measured. `peak_memory_kb` is the peak resident memory of the process that executes the code under test, as the operating system reports it. When a wrapper starts another process, measure the one that does the work. On Linux, read `VmHWM` in `/proc/<pid>/status`, at the end of the work of that process. Do not take the maximum resident size of the resource usage (`ru_maxrss`, `maxRSS` in Node, `Maxrss` in Go): it can hold the memory of the process that started it. `/bin/true` started by a Go program of 300 MB was reported at 310 MB, and a change of the measured program below that size does not show. The runtime itself is part of the number: only the change between two measures means something. A tool that only some scenarios need, such as browser automation, must not be loaded for the others: it would add its memory to theirs.
4. No video, no debug output, no report file: a measure must not overwrite the evidence of the last test run.
5. Print the result as CSV on the standard output, with this header:

```
date,commit,scenario,duration_ms,peak_memory_kb
```

- `date`: UTC, ISO 8601, the same for the whole measure. `commit`: the short hash of `HEAD`.
- `scenario`: the `.feature` path, a colon, the scenario's title (`features/cart.feature:Empty cart is refused`), plus the values of the row for an example of a `Scenario Outline` (`… [100.00, 5.00, 95.00]`). Not the line number, nor the number of the example: both move when the file is edited. A row added at the top of a table would then compare each example with the one that used to have its number. Quote the field as CSV requires.
- `duration_ms`: keep the decimals the runner gives. A fast scenario rounded to a whole number shows no change.

With the option `--record`, it writes the same content to a new file `docs/performance/<date>-<commit>.csv` (`2026-12-20T140211Z-4a5be8a.csv`) instead. It never rewrites an existing file.

If the runner cannot repeat scenarios in one process, start one process per pass and say in the file that defines the command that its times include the start-up.

A scenario that fails, in any pass, is not measured: the command names it on the error output, measures the others, and exits with an error at the end. It writes no line for it.

A measure that finds no scenario (a wrong file name, a runner that did not start) is an error: the command says so, exits with an error and writes no file. An empty record would look like a valid one.

When the command works on one operating system only, the rest of the project must still build and pass its tests on the others: a teammate on macOS runs the same test command. Check it when the stack can (`GOOS=darwin go vet ./...`), and make the command itself say which system it needs.

### The CI job

Add it to the CI the project already uses, GitHub Actions or GitLab CI. If the project has none, ask the team which one before adding it.

- It runs at each push on the main branch (the project's real one: read its name, do not assume `main`), after the tests, on a fixed runner image (`ubuntu-24.04`, not `ubuntu-latest`): a new image changes the numbers.
- It runs the command with `--record`, commits the new file and pushes it, with a message that keeps the push from starting CI again (`[skip ci]`). On GitHub Actions, commit as `github-actions[bot]` with the address `41898282+github-actions[bot]@users.noreply.github.com`, copied exactly: another number is another account.
- It has the right to write to the repository, and no other right.
- Two merges close together must both be recorded: run one measure at a time without cancelling the running one, and pull with rebase before pushing. A GitHub Actions concurrency group keeps a single waiting run by default: tell the team that with three merges close together, the middle one may have no record.

Then tell the team what it has to check itself: that the job may push to the main branch. A protected branch refuses it until the team allows it.

### Check it

Run the command once with the name of a `.feature` file that does not exist: it must exit with an error. Then run it, without `--record`:

1. three times on the code as it is. Every passing scenario has a line and both numbers are above zero. The spread between the three is the noise: for each `.feature` file, keep the largest spread among its scenarios;
2. once with the code under test slowed down on purpose, in a temporary copy of the project, by about twice the largest noise. Not more: with a noise of one second, a slowdown of two seconds stands out, but one of 300 ms stays hidden, and a longer pause would not show it. The change must stand out of the noise. If it does not, the command measures something else than the code: find what, and fix it before going on.

Show the team the noise of each `.feature` file, the slowdown that was detected, and the load of the machine during the measures. Say in plain words what follows from it: a change smaller than the noise does not show in a measure taken here. With scenarios that drive a browser on a busy machine, that can be more than a second. The noise in CI is not known until the job has recorded the same code twice: say so, do not give the local one for it.

## 3. Measure and compare

Run the command locally, without `--record`. Read the two latest files of `docs/performance/` in full, by the date in their name. Do not filter them: a scenario missing from a filtered output is not missing from the record.

Show one table, one row per scenario:

| Scenario | Time, previous record | Time, last record | Change | Memory, previous record | Memory, last record | Change | Local time | Local memory |

- The change is computed between the two recorded measures only. Never compute one between a local measure and a recorded one: the machines differ. Say so under the table.
- A scenario present in one record only is shown as new or removed, with no change. A scenario in neither record has never been recorded: show its local numbers, and `not recorded yet` in the other columns.
- With fewer than two records, say so and show what there is.
- Give the date and commit of each record, and the branch and commit of the local measure.

Show the numbers and stop there. Do not call a change a regression or an improvement, and do not propose a fix: the team judges. If it asks why a scenario changed, look at the commits between the two records.

When the project has a `.cuke/dashboard.json`, invoke the `cuke:publish` skill for the recorded measures.

## 4. Before and after a change

`/cuke:build` asks for this one at the end of its work. It shows what the change does to speed and memory before it is merged. Both sides are measured on the same machine, one after the other, so they can be compared; neither is recorded.

1. Put the starting commit in a temporary folder outside the project (`git worktree add --detach`, or an export of the commit), and install its dependencies from its own lock file.
2. Measure **all** the scenarios of the project, not only those just built: the ones that existed before are those the change can slow down. Run the command three times, without `--record` and without starting anything else yourself (in the background if the session limits the length of a command). Do not wait for the machine to be idle: give its load with the results. The order is: on the starting commit, on the current code, on the starting commit again. The starting commit may hold scenarios that nothing implements yet: the command names them and exits with an error, which is expected there. When that leaves no "before" for scenarios that existed already (the change alters what every scenario expects), take instead the last commit whose code passes its own scenarios, and name it: `git log -- <features folder>` shows where the scenarios changed.
3. Look at the changes together before believing them. When most scenarios of a `.feature` file change beyond their noise in the same direction, the machine may have changed speed between two measures: it slows or speeds up everything at once, and two measures of the starting commit can miss it. Run the three measures a second time, in the same order. A real change is found again in the second series, the machine's is not. Compare within each series, never across: the machine may run at another speed in the second one. When the first series took more than 20 minutes, do not run a second one: the busy machine that made it slow would blur the second as well. Show the first, with its duration and the load, and say that these changes were not confirmed and that the measures of CI will tell.
4. Remove the temporary folder.

Show one table, one row per scenario:

| Scenario | Time before | Time after | Change | Noise | Memory before | Memory after | Change | Noise |

- "Before" is the mean of the measures of the starting commit, "after" the mean of those of the current code.
- "Noise" is, for time and for memory, the largest difference between the two measures of the starting commit, in the same series, among the scenarios of the same `.feature` file. Two values of one scenario can be equal by chance, which would make any change look real; one noise for the whole suite would let the scenarios that open a browser, which vary by tens of milliseconds, hide a change of 5 ms in all the others.
- Show first the scenarios whose change is larger than their noise, and the new ones. Then say how many others changed less than their noise, which says nothing, and put the full table in a `<details>` block.
- A scenario the change added has no "before": show it as new.
- With two series, the change is the mean of their two changes, and the noise the larger of their two noises. A change counts as larger than the noise only when it is so in each series, in the same direction. Say that there were two series, and whether the change was found again.
- If the change touched the tests, say it: a difference can come from there and not from the application. If it touched the measurement command, copy the new one into the temporary folder, so that both sides are measured the same way; if it cannot run there, say so and show no change.
- Give the starting commit, and the branch and commit of the current code with whether it has uncommitted changes.

When every scenario of a program changes by about the same amount, the cause is shared by all: the start of the program, a library now loaded. Look for it (`python -X importtime`, the list of the modules loaded) and name it under the table with what you ran to see it, or say that you did not find it. It is a fact, not a verdict.

The same rule as above: numbers, no verdict. The numbers go in the message only, never to the dashboard.

Do not commit unless asked.
