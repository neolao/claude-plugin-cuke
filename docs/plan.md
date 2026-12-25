# cuke plugin implementation plan

Status: **in progress**. Steps 1 to 6 are done. On the sample project, three tickets with a web page went from `/cuke:discover` to the end of `/cuke:build`, with a video of each page scenario and a measure before and after. Three more followed (the search kept in the address, the title of the tab, a length limit): of 18 defects put on purpose in the page once the builds had ended, the scenarios detected 17, and the last one changed nothing a visitor can see. The same commands ran on a small Go program that had no scenarios at the start, and `/cuke:arch` and `/cuke:audit` on Miniflux, an open source project of about 47,000 lines of Go (the audit on two of its folders). Two tickets with a web page also went from `/cuke:discover` to the end of `/cuke:build` on Miniflux, which had no scenarios: the first one set up the runner, the browser and the videos, the second one reused them. On the Go program, five more tickets were built, two of them after a full dialogue with `/cuke:discover`, and their amounts matched an independent calculation on thousands of random invoices. A bug ticket that gave only the symptom went through the same two commands: the cause was found before the scenarios were written, and the tests detected the 10 defects put on purpose in the fix. A technical ticket that changes no behaviour did too, without a new scenario: the program gave the same answer before and after on 6,000 random files. A ticket in French, in a repository that held only a README, went to the end too, with scenarios, messages and reports in French; the program matched an independent calculation on 700 random inputs. `/cuke:audit` on the sample project after nine tickets found 4 high defects. All dated from before the correctness reviewer and the rule that each guard has a test; the current review, run again on the change that brought three of them, reports the three. Three of them became two tickets, written by `/cuke:audit` and closed by `/cuke:build`: with the defects put back, the new tests fail. Given an approved scenario that contradicted older ones, `/cuke:build` stopped before writing code, then a second time on a conflict it met later, and changed the four scenarios concerned only as approved. A Python program with no scenarios went through two rounds of `/cuke:discover` and `/cuke:build`, with the same kind of check on thousands of random files, then `/cuke:perf`. `/cuke:arch` refreshed its pages in a fresh clone after two branches were merged, one of them squashed. Step 7 is written: a trial dashboard holds the records and the videos of the sample project, sent by following the `publish` skill. A session started with `claude -p` has no artifact tools, so the commands have not fed it by themselves yet. Step 8 is written and waits for the team to read it. The CI job written by `/cuke:perf` has not run on a real forge yet.

## 1. Purpose

cuke is for a team of developers who no longer write the code themselves. Claude writes it; the team controls quality.

- The team states what the software must do through Gherkin scenarios. Claude writes the tests that run them; the team verifies those tests, and verifies that they really ran: a test report, and for a user interface a video of each scenario.
- The agents are responsible for everything that makes code good: correctness, SOLID, architecture, security, performance, readability, test quality.
- At any time, the team can check that the project is well structured and well written, without writing it: diagrams drawn from the real code, and a quality report.
- Performance is measured, not estimated: execution time and memory use are recorded with their date after each implementation, so the team can compare them over time.
- Team members work in parallel, so the project state and each member's work in progress are visible to all on one live dashboard, which nobody edits by hand.
- The team's work items live in its own tracker (GitHub, GitLab, Jira). The plugin keeps no backlog and no task list in the repository.

## 2. Commands

| Command | When | What it does | What the team gets |
|---|---|---|---|
| `/cuke:discover <ticket>` | A new need | Reads the ticket, interviews the team on what it leaves open, writes the scenarios, has them reviewed by `gherkin-reviewer`, then stops and waits for the team's explicit approval in the session. | `features/*.feature` |
| `/cuke:build` | Scenarios approved | Implements the approved scenarios test first, then runs the review agents and fixes their findings until none of high or medium level remains. Refreshes the architecture diagrams the change made stale, then measures performance before and after the change on the same machine. | Code, passing scenarios, the performance comparison, the list of findings left open |
| `/cuke:status` | Any time | Runs the project's tests and lists each scenario with its result. | Which scenarios pass, fail, or have no step definitions, with the evidence of each run |
| `/cuke:perf` | Once per project, then any time | The first time, adds to the project the measurement command and the CI job that records a measure at each merge. Afterwards, measures locally and shows the result next to the recorded measures. | The measurement in CI; a local measure on demand |
| `/cuke:dashboard` | Once per project, then any time | The first time, creates the project's dashboard artifact and commits its link in the project. Afterwards, rebuilds the artifact's data from the repository. | The dashboard, live |
| `/cuke:arch` | Any time | Reads the code and draws its real structure: one diagram per question (what it is made of, who depends on whom, what happens during a given scenario, which data). | `docs/architecture/*.md` + `*.svg` |
| `/cuke:audit` | Any time | Runs every review agent on the whole project (or a path) and reports the findings by level. Fixes nothing. On request, creates a ticket in the team's tracker for the findings the team picks. | a new dated file in `docs/quality/` |

`/cuke:discover` and `/cuke:build` follow the life of a need. The other five are the team's control: they can be run on any project state and change no code.

A ticket is given as a link, an identifier, or pasted text. The commands read and create tickets with what the session already has: the `gh` or `glab` CLI, or a connector for Jira. The plugin ships no tracker integration of its own; when the session cannot reach the tracker, the command asks for the ticket text and hands back the text of the tickets to create.

Findings that `/cuke:build` leaves open are listed in its final message, ready for the pull request description. They are not stored in the repository.

## 3. Agents

| Agent | Role |
|---|---|
| `gherkin-reviewer` | Checks scenarios: one behaviour each, observable outcome, no implementation detail, no contradiction between scenarios. |
| `tdd-implementer` | Implements one scenario test first: failing step definitions and unit tests, then the code that makes them pass. |
| `review-correctness` | Wrong behaviour in the cases no scenario covers: inputs handled wrongly, limits, ignored errors, broken callers. |
| `review-tests` | Each test can fail, checks the behaviour the scenario states, and does not restate the code. Also checks that a test reads easily: the team verifies the tests itself, this review prepares that reading and does not replace it. |
| `review-architecture` | Module boundaries, dependency direction, responsibilities in the right place. |
| `review-solid` | The five SOLID principles. |
| `review-security` | Injections, missing access control, secrets, dangerous primitives. |
| `review-performance` | N+1 queries, quadratic loops on large collections, blocking I/O on hot paths. |
| `review-readability` | Naming, tangled control flow, duplication, needless complexity, comments. |

All review agents are read-only and share one finding format: `file:line`, what is wrong, the concrete consequence, a level (high, medium, low). `/cuke:build` and `/cuke:audit` both use them; only `/cuke:build` fixes.

The list of review agents and the finding format are written once, in an internal `review` skill that `/cuke:build` and `/cuke:audit` invoke. Users do not call it.

The agents read the project to find its stack and its test commands. The plugin holds no per-stack configuration.

## 4. Test evidence

The team does not take a green result on trust: each test run leaves evidence it can look at.

- **Every scenario**: the runner's report, with each step and its result.
- **A scenario that drives a user interface**: a video of its execution, recorded by the browser automation tool of the project (Playwright records one per test), in a run slowed down for a person: the scenario is shown beside the page with its current step highlighted, each action can be seen, and the final state stays visible. On the sample project, videos recorded at the speed of the tests lasted one second and showed nothing that could be checked.

`/cuke:build` and `/cuke:status` produce this evidence at each run and attach it to the scenario on the dashboard. `/cuke:build` skips the videos when neither the program nor the scenarios and their steps changed, and says so. Videos are not committed to the repository: they are too heavy and are replaced at each run.

A scenario is the team's. When `/cuke:build` finds that a scenario is wrong or cannot be implemented as written, it stops, shows the change it proposes, and waits for explicit approval in the session before touching the `.feature` file. Every scenario changed this way is listed in its final message.

## 5. Diagrams

The diagram rules are adapted from the `schema` skill of the `neolao` plugin, copied into this plugin (the plugin cannot assume `neolao` is installed) and translated to English:

- A diagram answers one question, written in one sentence before drawing.
- The diagram type follows the question: bricks (what it is made of, who depends on whom), classes, entities, sequence, flow, states.
- At most nine elements and twelve links; beyond that, an overview plus a zoom.
- Nothing invented: every element and link is observed in the code. In the page next to the diagram, each link cites the file and line that prove it, so the team can check a link without searching.
- SVG computed from a written layout plan kept as a comment in the file, following one graphic charter. No Mermaid, no PlantUML: they place the elements themselves.
- No information carried by colour alone.

`/cuke:arch` writes each diagram as an `.svg` next to a Markdown page that states the question and explains the answer in text.

## 6. Performance record

**What is measured.** Each scenario, run through the project's own BDD runner: the execution time of its steps as the runner reports it, without the runner's start-up, and the peak memory of the process that runs it. Scenarios are the unit because the team already reads them, and every implementation adds or changes some.

**How.** The measurement is a command committed in the target project, written in the project's stack with the project's tools, so that two measures taken months apart are produced the same way. Time is measured warm: the scenarios are repeated in a single process, the first passes are dropped, and the median is kept. Memory is measured apart, one process per scenario. A first version started a new process for each time measure; on the sample project the start-up (about 190 ms) hid the scenario (about 2 ms), and a search slowed down by 5 ms did not show. The time of a cold start is therefore not part of the record. Measured warm on a laptop, the same code gave medians from 1.7 to 2.8 ms: a 3 ms slowdown stands out, a 1 ms one does not reliably. For memory, 20 MB more stands out and the noise is about 5 MB. The noise on a CI runner is still to be measured.

**Where it runs.** Recorded measures are taken in CI only, at each merge on the main branch, so that they always come from the same kind of machine. `/cuke:perf` adds the measurement command and the CI job to the project the first time. Run locally by `/cuke:perf`, the measurement is shown next to the last recorded one as an indication, and is not recorded: a laptop and a CI runner do not give comparable numbers.

**Before the merge.** At the end of `/cuke:build`, the starting commit and the new code are measured on the same machine, one after the other, and the change is shown with the noise. Nothing is recorded. When the work changed only tests or documentation, there is nothing to compare and nothing is measured. Without it, the effect of an implementation only appeared after its merge: on the sample project, a browser tool loaded for every scenario added 70 MB that no column of change showed.

**Where it is kept.** `docs/performance/`, one new file per measure, committed by the CI job, named by date and commit (`2026-12-20T140211Z-4a5be8a.csv`), one line per scenario, never rewritten. One file per measure rather than one shared history file, so that two measures never touch the same file.

```
date,commit,scenario,duration_ms,peak_memory_kb
2026-12-20T14:02:11Z,4a5be8a,features/cart.feature:Empty cart is refused,18.4,65212
```

A scenario is identified by its title, not its line: a line moves when the file is edited, and the scenario would lose its history. Renaming a scenario starts a new history.

**Comparison.** The plugin shows, per scenario, the change in time and memory from one recorded measure to the next, as numbers and as curves on the dashboard. It sets no threshold and never calls a change a regression: the team judges.

`review-performance` keeps reading the code for defects a measure does not show at today's data volume (N+1 queries, quadratic loops).

## 7. Dashboard

**One Claude artifact per project.** The dashboard is a Claude artifact with a shared database, opened by the whole team. The page updates live when its data changes, so it shows the work in progress of each member as it happens, not only what has been pushed.

**Fed by the sessions.** The commands write to the artifact's database as they run:

| Block | Written by | When |
|---|---|---|
| Work in progress: who, which ticket, which scenario, which phase, last test result | `/cuke:build` | at each phase change |
| Scenarios, their result and their evidence (report, video for a user interface) | `/cuke:status`, `/cuke:build` | at each test run |
| Quality findings by level | `/cuke:audit` | at the end of the audit |
| Execution time and memory over time, per scenario | any command, from the files CI committed in `docs/performance/` | when it runs |
| Architecture diagrams | `/cuke:arch` | at each drawing |

Every record carries its date, author, branch and commit. The page shows the main branch by default and each branch in progress next to it, so a stale block and an unmerged result are both visible.

**A view, not the source.** The repository stays the source for what lasts: `features/`, `docs/performance/`, `docs/quality/`, `docs/architecture/`. Each audit writes a new dated file in `docs/quality/`, for the same reason as the performance record. `/cuke:dashboard` can rebuild the artifact's data from the repository at any time. Only the work in progress exists in the artifact alone.

**What it requires.**

- The team is in one Claude organization, and the artifact's owner shares it with the team once, by hand: the plugin cannot change sharing.
- The artifact's link is committed in the target project, in `.cuke/dashboard.json`, so that every session finds it. It is the only file the plugin adds for its own use.
- A session without the artifact tools keeps working; the command says its results were not sent to the dashboard.

Charts follow the same rule as diagrams: no information carried by colour alone.

## 8. Repository layout

```
claude-plugin-cuke/
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── skills/
│   ├── discover/SKILL.md
│   ├── build/SKILL.md
│   ├── review/SKILL.md          # internal: the review agents and the finding format
│   ├── status/SKILL.md
│   ├── perf/SKILL.md
│   ├── dashboard/
│   │   ├── SKILL.md
│   │   └── page/index.html      # the page of the dashboard
│   ├── publish/SKILL.md         # internal: what the dashboard stores, and how it is sent
│   ├── arch/
│   │   ├── SKILL.md
│   │   └── references/          # graphic charter, one file per diagram type
│   └── audit/SKILL.md
├── agents/                      # the nine agents of §3
├── .github/workflows/ci.yml     # claude plugin validate --strict
├── docs/plan.md
└── README.md
```

No hooks and no scripts in the plugin; no backlog in the target project, and one file of its own there: the dashboard link.

## 9. Out of the first version

- Performance thresholds, blocking or not: the record shows the changes, the team judges them.
- Load testing (k6) and security scanning by tools (ZAP).
- Mutation testing with a tool, over the whole code. `tdd-implementer` only takes out, one at a time, the guards it has just written, to see a test fail.
- Validating a proposed architecture before the code is written: the team checks the architecture as built, with `/cuke:arch`.
- Approving scenarios through a pull request: approval is given in the session.

## 10. Open points

1. Not verified with a second account: that a member's session can write to a dashboard owned by another member. Tested by simulating the roles on a trial artifact: a Contributor can write work and scenarios and cannot write the project settings, a Viewer can write nothing.
2. A Contributor's session may be refused the upload of a video: the upload tool describes itself as limited to artifacts the user owns, with exceptions. A video was stored from the owner's session (WebM; the limits are 32 MiB a file, 5,000 files and 1 GiB for an artifact; the 100 MB of the database hold the records, not the videos). If the upload is refused, the video stays with the CI run and the dashboard links to it.

## 11. Steps and commits

| Step | Content | Verification |
|---|---|---|
| 1 | This plan | approval |
| 2 | `/cuke:discover`, `gherkin-reviewer`, CI | `claude plugin validate --strict`; run on a sample project |
| 3 | `/cuke:build`, `tdd-implementer`, the seven review agents | run on the sample project: scenarios pass, findings reported |
| 4 | `/cuke:status`, `/cuke:audit` | run on the sample project |
| 5 | `/cuke:perf`, the measurement command, its CI job, the local measure of `/cuke:build` | two merges on the sample project, two recorded measures compared |
| 6 | `/cuke:arch`, charter and diagram types | diagrams of the sample project checked against the charter |
| 7 | `/cuke:dashboard`, the artifact page, the writes from the other commands | two accounts working on the sample project, both visible live on the dashboard |
| 8 | README | read by the team |

Each step ends with a commit, then I wait for the go-ahead.
