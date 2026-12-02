# What the agents do alone, and what comes to the owner

The owner is @EtienneLescot. Every card goes to the owner.

## Alone

- Fix a bug, and merge a bug-fix PR once its gates are green (see 02-merging).
- Approve a fork's CI after reading the diff (see 03-github).
- Ask CodeRabbit for a review, ask for a rebase, a fix or missing information.
- Close a duplicate, or an item that was replaced.

## To the owner, always with a card

- A feature, issue or PR, and any change of behavior that is not a bug fix.
- Every dependency PR, from Dependabot or anyone else, whatever its title says. Dependabot titles
  its PRs `fix(deps): ...`: that prefix does not make them bug fixes.
- A PR from a bot other than `dependabot[bot]`. Flag it as suspect on the card when it imitates a
  trusted bot, as `superbot-helper` imitates Dependabot. Never approve its CI.
- A change of the CLI's commands or flags, the MCP server's tools, the VS Code extension's
  commands or settings, or the format of the files it syncs.
- A refusal: declining a PR, closing a feature request, or answering a product question.

## Issues

- **A bug that can be reproduced and is documented enough**: the agents own it, and a worker fixes it.
- **A bug without enough information**: it waits on its reporter (`owner: "third"`). Post one
  factual question.
- **A feature or product request**: to the owner, with a card.
- **A duplicate**: set `links.duplicateOf`, post a factual comment and close it.

## Waiting on a third party: three days at most

An item that waits on someone (a reporter, an author, CodeRabbit, a merge, a release) comes back three
days later (`revisitAt`). Read the thread first. Without an answer, a bug fix moves on without them;
anything else comes to the owner on a card.

## Nothing stays with the agents without work

An item the agents own comes back after one day at most (`revisitAt`).

## Urgency

- `now`: a suspect bot, a security report, a broken release.
- `digest`: everything else.

## Priority

- **P0**: a crash, lost or overwritten workflows, or a sync that corrupts data, in a released version.
- **P1**: a core flow degraded (pull, push, sync, MCP tools), or a regression.
- **P2**: any other bug, and maintenance.
- **P3**: cosmetic, and nice to have.

## Areas

`cli`, `sync`, `mcp`, `vscode`, `skills`, `transformer`, `workflow-core`, `plugins`, `docs`,
`release`, `tooling`.
