---
name: publish
description: "Sends what a cuke command just produced to the project's live dashboard: work in progress, scenario results and videos, audit, performance records, diagrams. Holds the format of every record the dashboard page reads. Invoked by the other cuke commands when the project has a dashboard; never invoked directly by users."
user-invocable: false
---

# Publish: send a result to the dashboard

This skill is the only place that says what the dashboard stores. The page of `/cuke:dashboard` reads exactly these fields.

## When there is nothing to do

Read `.cuke/dashboard.json` at the root of the project. No file: the project has no dashboard. Return without a word.

The file gives the `slug`. The dashboard is written with the Claude artifact tools of the session (`db_get`, `db_write`, `upload_asset`; search the available tools for them). For a record built from files (diagrams, performance, scenarios), write the JSON to a file outside the repository and send it with `db_write_files` when the session has it: the content is copied exactly, without passing through you. If the session does not have them, or a write is refused, **the command that called you goes on**: say once, in its final message, that its results were not sent to the dashboard, and why. Never retry in a loop, and never let the dashboard block the work.

## Rules for every write

- **Only what the command just produced.** Never fill a field from memory or from an earlier run.
- A document that exists is replaced only with its current version: `db_get` first, then `db_write` with `ifVersion`. If someone wrote in between, read again and write once more.
- `date` is the current UTC time, ISO 8601. `author` is `git config user.name`. `commit` is the short hash of `HEAD`, followed by `+` when the working tree has uncommitted changes. `branch` is the current branch.
- `<branch>` in a path is the branch name with every character other than letters, digits, `_`, `-` and `.` replaced by `-`. `<author>` is the author's name in lower case, same rule.
- A document holds at most 256 KiB: shorten the longest texts (`message`, `consequence`) before writing, and say so.
- **No secret.** The whole team reads this, and so does anyone the dashboard is shared with. Before writing an error message, remove any token, password or personal data it carries.

## The records

**Work in progress**: `work/<author>.<branch>`, written by `/cuke:build` when it starts, at each change of phase or scenario, and each time it waits for the team.

```json
{"author": "", "branch": "", "date": "", "phase": "Implementing", "scenario": "title of the current scenario", "progress": "2 of 5 scenarios pass", "lastRun": "14 passed, 3 undefined", "ticket": "https://…", "waitingFor": "what the team has to answer"}
```

`phase` is one of `Preparing`, `Implementing`, `Reviewing`, `Measuring`, `Ready for review`. Leave out `waitingFor` when nothing is waited for: `set` the whole document, so that an old value does not stay. Delete the document when the team abandons the work.

**Scenarios**: `scenarios/<branch>`, written after each run of the whole suite.

```json
{"author": "", "branch": "", "commit": "", "date": "", "results": [{"feature": "", "rule": "", "title": "", "result": "passed", "message": "", "stepCount": 4, "videoAsset": "", "videoUrl": ""}]}
```

`result` is `passed`, `failed`, `undefined`, `pending` or `skipped`. `message` only for a failure. Videos are sent only for the last run of a command, not for each run on the way: an artifact holds 5,000 files and 1 GiB, and a run of 14 scenarios takes about 7 MB. When the new document replaces one that named videos, delete those with `delete_asset` once it is written, if the session is allowed to. For a video, upload the MP4 or WebM file (32 MiB at most) with `upload_asset` and store the `opaque_id` it returns in `videoAsset`. The answer gives no file name: match each `opaque_id` to its file by `sha256`, so that no scenario shows the video of another one. If the upload is refused, and the CI of the project keeps the video, store its `https://` address in `videoUrl`. Leave out the fields that have no value.

**Audit**: `audits/<date>-<commit>`, one per audit, the same name as its report in `docs/quality/`.

```json
{"author": "", "branch": "", "commit": "", "date": "", "counts": {"Tests": {"high": 0, "medium": 0, "low": 0}}, "findings": [{"level": "high", "where": "path:line", "what": "", "consequence": ""}]}
```

`counts` has the seven dimensions, with exactly these names: Correctness, Tests, Architecture, SOLID, Security, Performance, Readability. The page puts them in this order.

**Performance**: `performance/<date>-<commit>`, one per file of `docs/performance/`, with the same name. Send those the dashboard does not have yet. Never send a local measure.

```json
{"author": "CI", "branch": "main", "commit": "", "date": "", "rows": [{"scenario": "", "durationMs": 2.7, "peakMemoryKb": 134390}]}
```

**Diagrams**: `diagrams/<branch>.<page>`, one per page of `docs/architecture/`.

```json
{"author": "", "branch": "", "commit": "", "date": "", "question": "", "answer": "two sentences at most", "svg": "<svg …>", "page": "docs/architecture/….md"}
```

`commit` and `date` are those written in the page.
