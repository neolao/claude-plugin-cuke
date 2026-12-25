---
name: build
description: "Implements approved Gherkin scenarios test first, then has the result reviewed by the cuke review agents and fixes their findings until none of high or medium level remains. Use when the team has approved scenarios written by /cuke:discover and wants them implemented; the argument names the scenarios (a .feature file, a scenario title, or the ticket), and without it the command lists the scenarios that do not pass yet and asks which ones. Leaves a test report for every scenario and a video for each scenario that drives a user interface. Changes a scenario only after the team's explicit approval."
argument-hint: "[.feature file, scenario title, or ticket]"
---

# Build: from approved scenarios to reviewed code

The team does not write this code and will not read most of it. It will read the scenarios, read the tests, and look at the evidence that the tests ran. Everything else that makes code good is yours and the review agents' to guarantee.

Talk to the team in the language of the project's `.feature` files.

When the project has a `.cuke/dashboard.json`, the team follows the work live: invoke the `cuke:publish` skill for the work in progress when you start, at each change of phase or scenario, and each time you wait for the team, and for the scenarios after each run of the whole suite. End with the phase `Ready for review`.

## 1. Settle what to build

- With an argument: the scenarios it names.
- Without one: run the project's scenario suite, list the scenarios that are undefined, pending or failing, and ask which ones to implement.

Only scenarios the team approved are built. If nothing in the session or in the request says the scenarios you are about to build were approved, ask before starting.

Read the ticket the scenarios come from when you can reach it: it says why, which the scenarios do not.

Then look for what others will depend on and that neither the scenarios, the ticket nor the project settles: the route, the parameters and the error format of an API, the name and the options of a command, the format of a file. Ask the team before implementing, in one round, with the option you recommend for each. Once clients use a contract, changing it breaks them, so it is not reported afterwards as a choice already made.

## 2. Make sure the scenarios can run

Find how the project runs its scenarios and its unit tests: the manifest, the CI configuration, the README. Run the suite once before changing anything and note the result and the commit: it is the starting state the final result is compared with.

If the project has no scenario runner yet, set up the standard Cucumber implementation for its stack, with the smallest configuration that runs one scenario, and say what you added. If the stack offers several serious choices, ask the team.

The team, its CI and `/cuke:status` run the scenarios without you. When you set up or change how they run, put the full command where the project keeps its commands (a manifest script, a make target), or in the README when it keeps none: one short command that runs them all and writes the report.

For scenarios that drive a user interface, the steps drive the real interface through the project's browser automation tool. Set this up the same way if it is missing. Three things to settle in that setup:

- **A recorded run**: a second command, or an option of the first, that runs the scenarios with one video each. The other runs record nothing and stay fast.
- **The browser tool is loaded only by the scenarios that use it.** Loaded with all the step definitions, it adds its own memory to the measure of every other scenario.
- **Several scenarios at once**, in both commands, when the runner can: half the processors, four at most. A user interface scenario mostly waits, for a pause in the typing or a delayed answer: 94 scenarios went from 92 seconds to 36, and their videos from 15 minutes to 4, as readable. Each scenario then has its own port, its own data and its own files, and what clears a folder runs once, before the runner starts, never in a hook that each process runs. Run the suite three times in a row before keeping it: a scenario that fails only then shares something with another one. The measurement command of `/cuke:perf` keeps running them one at a time. In a project that already runs them one by one, do not change its commands: when the suite takes more than a minute, say in the final message what it would gain.

A video is evidence for a person who has not seen the test. At the speed of a test, a scenario lasts about one second and nothing can be followed. In the recorded run:

- the whole scenario, tables included, is shown in a panel beside the page, with the current step highlighted. The panel covers nothing of the page, and the steps cannot read it (a closed shadow root, in a browser);
- what the scenario is about and the browser shows outside the page, such as the address or the title of the tab, is written in the panel: the video holds the page only;
- each action is slow enough to be seen: the text typed appears before it is submitted, and the element about to be clicked is marked;
- the final state stays visible for two seconds.

These additions live in the recording setup, never in the step definitions or in the application.

## 3. Implement, one scenario at a time

For each scenario, in the order of the file, launch the `cuke:tdd-implementer` agent. One scenario per agent, one agent at a time: two implementers working at once would write the same files.

Give it:

- the scenario: file, line, full text;
- the commands that run the unit tests and chosen scenarios. Do not ask it for the whole suite, nor for its totals: you run it when it returns;
- the files the previous scenarios created or changed, so that it extends them instead of writing next to them;
- the conventions of the project it must follow (structure, naming, the documented architecture when there is one).

When it returns:

- **Its report says the scenario passes**: run the scenario and the whole suite yourself. A report is a claim; the run is the proof. If it fails, send the output back to the implementer.
- **It returns a doubt about the scenario** (it contradicts another one, it cannot be satisfied as written, a value is missing): see "When a scenario must change".
- **It returns another doubt**: a fact is yours to find in the project; a decision goes to the team.

## 4. Review, fix, review again

When every scenario passes, invoke the `cuke:review` skill on the whole change, with the scenarios as context.

- **High and medium findings**: have them fixed by `cuke:tdd-implementer`, grouped by file. A finding that is wrong behaviour is fixed test first: the test that shows it, then the fix. Then run the whole suite, and invoke `cuke:review` again on what the fixes changed.
- **Stop** when a review returns no finding of high or medium level.
- **The same finding back in another form** (a check moved from one function to another, a rule split differently): correcting it once more only moves it. Find the cause the rounds have in common, and correct that instead.
- **After three rounds** with such findings still coming, stop the loop, and sort what remains:
  - what changes the behaviour is a decision of the team: show it as they would see it, with an input and its result, and wait;
  - what concerns only the structure of the code is yours. The team does not read the code and cannot choose between two designs. Take the option you recommend, have that change alone reviewed once more, go on to step 5, and say in the final message what you chose and what remains open.
- **A finding you believe wrong**, or one whose fix would change what a scenario states: show it to the team, do not drop it and do not apply it.
- **A finding on a case no scenario states** (a negative amount, an empty file): when only one behaviour can be right, fix it. When there is a choice, such as refusing the input or accepting it, the choice is the team's: ask it, and propose the scenario that would state the answer. Never write that behaviour silently.
- **Low findings** are not fixed here. They go in the final message.
- **A finding on the test or recording setup**, on a case that no scenario and no command of the project reaches today (a third visitor when every scenario has two, an option of the runner nobody passes): treated as a low finding, whatever its level. This is about the tooling only: a test that would miss a defect of the program is fixed.
- **Code changed later**, during step 5 for example, is reviewed too: invoke `cuke:review` on it before the final message. No code reaches the team unreviewed.

## 5. Leave the evidence

**When the program did not change** (`git diff --stat` from the starting commit shows only tests, documentation or comments: no application code, no dependency, no configuration it reads), do the last run of the suite and refresh the architecture pages, but not the measure before and after: it would compare the program with itself. Do the recorded run only when a scenario, a step definition or the recording setup changed. Say in the final message what was not run, and why.

Run the whole suite one last time, with the runner's report written to a file. When scenarios drive a user interface, do the recorded run as well: both must pass.

Then look at the videos yourself: extract a few images from each one, the last one included, and check that they show the steps and the outcome the scenario states. A video that shows nothing useful is not evidence: fix the recording.

- The report and the videos are not committed. Make sure the folder they go to is ignored by git.
- Never report a result you did not get from this last run. If the code changes after it, run it again.
- Write the whole output of each run to a file, with its exit code. Filtered through `tail` or `grep`, a run loses both the reason of a failure and the exit code that says whether it failed.
- A run that fails: read its output and find the cause before running again. Never report a failure, or its cause, that the output does not show; a run that passes at the second try with no cause found is reported as unexplained.

Then, when the project has pages in `docs/architecture/`, invoke the `cuke:arch` skill to refresh those the change made stale. When it has none, say in the final message that `/cuke:arch` draws them; do not create them here.

Then, when the project has the measurement command of `/cuke:perf`, invoke the `cuke:perf` skill for its step 4, "Before and after a change", from the commit the work started on. When it has none, say in the final message that `/cuke:perf` sets it up; do not set it up here.

## 6. Report

Before writing it, open every `path:line` you are about to cite and correct the ones that moved: the review cited them before the fixes changed the files.

End with one message that the team can paste into a pull request description. It opens with what the team has to know, in a few lines and without a word about the code:

- the result: how many scenarios pass out of how many, copied from the runner's report;
- **To decide**: each question left to the team, with an input, what happens today, and the option you recommend. "Nothing" when there is none;
- **Chosen without a scenario**: each behaviour a user can see, that you settled and that no scenario states, with an example and the test that fails if it breaks. The team learns it here or never. A behaviour with no such test gets one before the message is sent. "Nothing" when there is none.

Then the details:

1. **Scenarios**: each one built, with its result in the last run, and where its evidence is (the report file, the video).
2. **Scenarios changed**: each one, what changed, and that the team approved it. "None" when none.
3. **Suite**: the command, and the totals before and after.
4. **Performance**: the before and after table from `/cuke:perf`, with its noise, when the project has the measurement command. Say that CI will record this work at its merge, on the branch its performance job names: read that name in the job, do not assume it. The main branch given in your own context can be a default when the repository has no remote: it is no reason to doubt the job.
5. **Architecture**: the pages refreshed, and what changed in the structure.
6. **Review**: how many findings were fixed, by level; the findings dropped as wrong, one line each.
7. **Left open in the code**: the low findings, and anything that stopped the loop, each with `path:line`, in a `<details>` block: they are for whoever works on the code next.

Do not commit unless asked.

## When a scenario must change

A scenario is the team's. You never edit a `.feature` file on your own, not to make a test pass, not to fix a typo.

When a scenario is wrong or cannot be implemented as written:

1. stop the work on that scenario;
2. show the team the scenario, what is wrong with it, and the exact change you propose;
3. wait for explicit approval. Silence, or an answer about something else, is not an approval;
4. apply exactly the approved change, then resume.

Every scenario changed this way is listed in the final message.

## What this command never does

- It does not weaken or delete a test to make the suite pass. A test that fails after a change is either a real defect, or a test of behaviour the scenarios changed: say which, and for the second, show the team.
- It does not keep a list of work in the repository. What remains goes in the final message, for the team's tracker.
