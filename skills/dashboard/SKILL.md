---
name: dashboard
description: "Creates the project's live dashboard, or rebuilds its data. The dashboard is a Claude artifact the whole team opens: who is building what right now, each scenario with its result and evidence, quality findings, time and memory over time, architecture diagrams. The first time, creates the artifact and writes its link in .cuke/dashboard.json; afterwards, brings its page up to date with the plugin, sends again what the repository holds and removes the work of branches that no longer exist. Use once per project, then when the dashboard is out of date or after an update of the plugin."
---

# Dashboard: one live page for the team

The other commands feed the dashboard as they run, through the internal `cuke:publish` skill. This command creates it, and puts it right when it drifted from the repository. Nobody edits it by hand.

The dashboard needs the Claude artifact tools (publish from files, declare capabilities, database). Search the available tools for them. If the session does not have them, say so and stop: this command has nothing to do without them.

Talk to the team in the language of the project's `.feature` files.

## 1. First time: create it

When `.cuke/dashboard.json` does not exist, first check that nobody else created it: `git fetch`, then look for the file on the main branch of the remote. If it is there, tell the user to update their branch, and stop. Two dashboards for one project would each show half of the work.

1. Publish the page `${CLAUDE_PLUGIN_ROOT}/skills/dashboard/page/index.html`, as it is, as `index.html` of a new artifact titled `<project name> dashboard`.
2. Declare its capabilities, exactly:

```json
{"db": {"rules": [{"path": "", "read": "view", "write": "interact"}, {"path": "meta", "read": "view", "write": "admin"}]}, "assets": {"upload": "interact"}}
```

3. Write `meta/project`: `{"name": "<project name>", "mainBranch": "<main branch>"}`. Read the name of the main branch with git (`git symbolic-ref refs/remotes/origin/HEAD`, or `git branch -a`): the one given in your context can be a default value.
4. Write `.cuke/dashboard.json`: `{"slug": "<slug>", "url": "<url>"}`.
5. Do step 3 below.

Then tell the user what only they can do:

- **share the artifact with the team as Contributor**, from its Share menu. A Viewer sees the dashboard but their sessions cannot feed it. The plugin cannot change sharing;
- commit `.cuke/dashboard.json`, so that every member's session finds the dashboard;
- after a merge, run `/cuke:status` on the main branch: no session sees the merge, so the main branch shows the results of the last run made on it;
- keep it inside the organization: it shows findings, including security ones, that are not fixed yet.

## 2. Any time: update the page

An update of the plugin can bring a corrected page, and a dashboard that exists keeps the old one until someone sends it. When the user owns the artifact, publish `${CLAUDE_PLUGIN_ROOT}/skills/dashboard/page/index.html` over it, as it is: a new version of the same artifact (its `slug`, and its current version from `get_artifact` as `base_version`), never a new artifact. Its records, its videos, its capabilities and its sharing stay. Before that, make sure the plugin is not older than the one that published the page last: ask the user to update the plugin if they are not sure. When someone else owns it, say that its owner has to run `/cuke:dashboard`.

## 3. Any time: rebuild the data

Invoke `cuke:publish` for what the repository holds on the current branch:

- every file of `docs/performance/` the dashboard does not have;
- the latest report of `docs/quality/`, and the previous one if it is missing;
- every page of `docs/architecture/`.

Scenario results are not in the repository: `/cuke:status` sends them. Offer to run it when the dashboard has none for the current branch.

Then tidy: list the `work`, `scenarios` and `diagrams` documents whose branch exists neither locally nor on the remote after `git fetch --prune`. Show the list with the author of each, and delete them only once the user agrees: a branch can exist on another member's machine without having been pushed.

If the plugin's page is newer than the published one, and the user owns the artifact or is an Editor, offer to update it. The data stays.

## 4. Report

Give the link, what was sent, and what could not be. Do not commit unless asked.
