# What merges alone

## A PR may merge alone (`pr.auto: true`) only when all of these hold

It applies to every author, external contributors included, judged on the head you read.

- It is a **bug fix**: a `fix:` title or the `bug` label, and the diff really fixes a bug. A bug is
  behavior that contradicts what is expected or documented: a crash, a wrong sync, a broken command.
  A new option, a new default or a new visible behavior is a feature, whatever the title says.
- It is **not a dependency PR** and does not come from a bot (see 01-autonomy).
- **CodeRabbit has reviewed this head** and every comment it left is addressed and its thread
  resolved.
- **The diff is focused**: it fixes that bug and nothing else. No refactor, no unrelated cleanup.

Everything else never merges alone: features, behavior changes, dependency bumps, docs-only or
refactor PRs go to the owner on a card, with a recommendation.

The locks file adds what the server checks alone: CI, release and packaging paths never merge alone,
and a PR is at most 300 changed lines and 15 files, tests and docs excluded.

## Merge method

This repo merges by squash. The PR title becomes the commit, so it must follow Conventional Commits
(`fix(scope): ...`): release-please reads it.

## CodeRabbit

CodeRabbit is required. When its review is skipped or cancelled, comment `@coderabbitai review` on
the PR and wait. Never more than two requests per head; after that, the PR comes to the owner.

## Fork CI

Do not trust the CI rollup on a fork's PR: CodeRabbit passes while `build-and-test` waits for an
approval. Judge from the `build-and-test` run on the head.
