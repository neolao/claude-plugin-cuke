---
name: audit
description: "Audits the quality of the whole project, or of a path, with the cuke review agents (correctness, tests, architecture, SOLID, security, performance, readability) and writes the findings by level in a new dated report under docs/quality/. Use at any time to check that the project is well written, when taking over a project, or before a release. Fixes nothing; on request, creates tickets in the team's tracker for the findings the team picks."
argument-hint: "[path]"
---

# Audit: is the project well written, right now

The team does not write the code and wants to check its quality at any time. This command gives that check: every review agent, on the code as it is, and a report the team can read and compare with the previous one.

Write the report in English. Talk to the team in the language of the project's `.feature` files.

## 1. Settle the scope

The path given as argument, or the whole project: its source code and its tests, not its dependencies, its generated files or what git ignores.

When the scope is too large for one agent to read in full, split it by top-level source folder and review each part in turn. Say how you split.

An audit in several parts is long, and a session can stop before the end. Create the report of step 3 before the first part, with every part listed in its header as `not reviewed`. After each part, add its findings to the report and mark the part `reviewed`, before starting the next one. When the user asks to resume an audit, continue its report from the first part not reviewed, if `HEAD` is still its commit and the source files have not changed; otherwise start a new one.

## 2. Review

Invoke the `cuke:review` skill on the scope, with the project's scenarios as context. For a split scope, invoke it once per part.

`cuke:review` returns findings it already checked. Do not add findings of your own and do not drop any.

## 3. Write the report

Write a new file `docs/quality/<date>-<commit>.md`, where `<date>` is the current UTC date and time (`2026-12-20T140211Z`) and `<commit>` the short hash of `HEAD`. Never rewrite the report of an earlier audit, except to resume it as step 2 says: the team compares them over time, and team members who audit in parallel must not touch the same file.

The report holds:

1. **Header**: date, commit, branch, scope, whether the working tree had uncommitted changes. If the report needs the name of the main branch, read it with git (`git symbolic-ref refs/remotes/origin/HEAD`, or `git branch -a`): the one given in your context can be a default. When git does not give it, trust the one the project's CI names.
2. **Summary**: a table of the number of findings, one row per dimension, one column per level.
3. **Findings**, by level, most severe first. For each: `path:line`, the dimension, what is wrong, the consequence, the direction of the fix.
4. **Dropped**: the findings `cuke:review` dropped as wrong, one line each.
5. **Doubts**: the questions the agents could not decide.

## 4. Show the result

Give the team the summary table, the high findings in full, the path of the report, and the change against the previous report when there is one: how many findings of each level then and now. Do not compare with a report that has parts not reviewed. Compare counts only: a finding is not matched to an older one by its line, which moves.

When the project has a `.cuke/dashboard.json` and the whole project was audited, invoke the `cuke:publish` skill for the audit.

Do not commit unless asked.

## 5. Tickets, on request only

Nothing is created in the tracker unless the team asks and says which findings.

When it does: one ticket per finding, or per group the team defines, with the `path:line`, what is wrong, the consequence and the direction of the fix. Use what the session has: `gh issue create`, `glab issue create`, or a connector for another tracker. Show the tickets' text and wait for the team's go before creating them. When the session cannot reach the tracker, hand over the text of each ticket instead.

## What this command never does

- It fixes nothing: no code, no test, no scenario.
- It keeps no list of work in the repository. The report is a dated record of the state of the code; what the team decides to do about it lives in its tracker.
