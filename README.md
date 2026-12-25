# cuke

A Claude Code plugin for teams of developers who no longer write the code themselves. Claude writes it; the team controls quality, through Gherkin scenarios, automated tests, diagrams and measures.

## Install

```
/plugin marketplace add neolao/claude-plugin-cuke
/plugin install cuke@cuke
```

## From a ticket to reviewed code

1. **`/cuke:discover <ticket>`** reads the ticket (GitHub, GitLab, Jira, or pasted text), asks you what it leaves open, and writes the scenarios in `features/`. Nothing goes further until you approve them.
2. **`/cuke:build`** implements the approved scenarios test first. Seven review agents then read the result, and it fixes what they find. You get the test report, a video of each scenario that drives a user interface, and a message ready for the pull request. When the program itself did not change, for a missing test for example, it skips the videos that would show nothing new and the measures, and says so.

A bug goes the same way: its scenarios fail until it is fixed. So does a technical ticket, such as a finding of `/cuke:audit`: when it changes no behaviour it adds no scenario, and the existing ones must still pass.

`/cuke:build` never changes a scenario without your approval. Neither command commits unless you ask.

## Check the project at any time

| Command | The question it answers | Where the answer goes |
|---|---|---|
| `/cuke:status` | Which scenarios pass right now? | the session |
| `/cuke:audit` | Is the code well written? | `docs/quality/` |
| `/cuke:arch` | How is it structured? | `docs/architecture/` |
| `/cuke:perf` | Is it slower, does it use more memory than before? | `docs/performance/`, written by CI |

None of them changes the application's code. The first `/cuke:perf` adds a measurement command and a CI job to the project; the job must be allowed to push to the main branch.

`/cuke:audit` can create tickets in your tracker for the findings you pick. The plugin keeps no backlog in the repository.

## Follow the team live

`/cuke:dashboard` creates one page for the project, as a Claude artifact: who is building what, the scenarios of each branch, the latest audit, the measures over time, the diagrams. The other commands keep it up to date.

It is created once per project, by one person, who then has to:

- share it with the team as **Contributor**, from its Share menu;
- commit `.cuke/dashboard.json`, which holds its link.

The team must be in the same Claude organization. Without a dashboard, every other command works the same.

## What the agents look at

Correctness, tests, architecture, SOLID, security, performance, readability. They are models reading code: they can miss a defect, and rate the same one differently from one run to the next. The scenarios, the tests and the measures are what you can verify yourself.

## Contributing

`claude plugin validate . --strict` must pass. The design and its reasons are in [docs/plan.md](docs/plan.md).
