---
name: review
description: "Runs the seven cuke review agents (correctness, tests, architecture, SOLID, security, performance, readability) on a scope and returns their checked findings, without fixing anything. Invoked by /cuke:build on the change it just made and by /cuke:audit on the whole project; holds the finding contract every review agent follows. Never invoked directly by users."
user-invocable: false
---

# Review: seven agents, one finding contract

This skill is the only place that says which agents review and what a finding is. `/cuke:build` and `/cuke:audit` call it; neither repeats it.

## What the caller gives

- **The scope**: a change (the command that shows it, such as `git diff main...HEAD` or `git diff HEAD`, plus the untracked files) or a path (the whole project, or a folder).
- **The context**: the scenarios the change implements, when there are some.

## 1. Launch the agents

Launch the seven agents in parallel, in a single message:

| Agent | Looks at |
|---|---|
| `cuke:review-correctness` | wrong behaviour, above all in the cases no scenario covers |
| `cuke:review-tests` | whether each test can fail, checks what its scenario states, and reads easily |
| `cuke:review-architecture` | module boundaries, dependency direction, responsibilities in the right module |
| `cuke:review-solid` | the five SOLID principles, inside classes, functions and interfaces |
| `cuke:review-security` | injections, access control, secrets, dangerous primitives |
| `cuke:review-performance` | defects a measure does not show at today's data volume |
| `cuke:review-readability` | naming, control flow, duplication, needless complexity, comments |

Give each one the scope, the context, and the contract below, copied in full.

## The finding contract

> Report only defects in the scope you were given. On a change, a defect that was already there and that the change does not make worse is not a finding.
>
> For each finding:
>
> - **Where**: `path:line`. Take the number from `grep -n` on the text of the line, run just before you write the finding: never count lines yourself. The path always starts from the root of the project, in **What** and **Consequence** too: `user.go:71` alone can be several files.
> - **What**: the defect, in one sentence.
> - **Consequence**: what concretely goes wrong, as a scenario: this input or this state, then this wrong result, this failure, or this cost for whoever changes the code next. A finding with no concrete consequence is not reported.
> - **Level**:
>   - `high`: wrong behaviour, data loss, a security hole, or a test that passes while the behaviour is broken;
>   - `medium`: no wrong behaviour today, but the next change in this code will be slow or risky, or the defect shows as soon as the data grows;
>   - `low`: it could be clearer or simpler; nothing follows if it stays.
> - **Fix**: the direction of the fix, in one sentence. No rewritten code.
>
> Then your **doubts**, separately: what you could not decide from the code, each as a question.
>
> You are read-only: you edit nothing. Stay on your own dimension: a defect that belongs to another agent's dimension is theirs. When there is nothing to report, return `No findings.` and nothing else.

## 2. Check what comes back

The agents can be wrong. Before returning anything:

1. **Re-read each finding of high or medium level at the line it cites.** Drop the one the code does not support, and count it. When the defect is real but the line is wrong, correct the line. Check the line of the low findings too.
2. **Merge duplicates**: the same defect at the same place reported by two agents becomes one finding, at the highest level given.
3. Keep the doubts as they are.

## 3. Return

- the findings kept, by level, most severe first, each with the agent it comes from;
- the number of findings dropped in step 2, with one line each saying why;
- the doubts.

Fix nothing and ask the team nothing: the caller decides what happens next.
