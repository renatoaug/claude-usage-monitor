# ADR-020: The pull request bots run from `workflow_run`, not `pull_request_target`

- **Status**: Accepted
- **Date**: 2026-12-18
- **Related**: [ADR-016](ADR-016-a-failing-gallery-offers-its-renders.md), [design/08-native.md](../design/08-native.md#tests), `.github/workflows/snapshots.yml`, `.github/workflows/assign_pr.yml`, #108

## Context

Two workflows act on pull requests with the repository's write token: one assigns a pull request to its author, and the snapshot workflow, besides answering a failed macOS check, committed the gallery's renders as soon as the box in the description was ticked or the `update-snapshots` label added. Both listened to `pull_request_target`. Since 2026-12-02 GitHub blocks `pull_request_target` on public repositories unless an Actions event policy allows it; a blocked run ends in `startup_failure` with no job and no notice, so both stopped without anyone seeing it until #108.

## Decision

Workflows that act on a pull request with write access run from `workflow_run` on the **On pull request** checks: the assignment when the checks are requested, the gallery when they complete. They run in this repository with its own token and find the pull request by its head commit, as a fork's run doesn't name it. Nothing listens to `pull_request_target`. Ticking the box or adding the label after the checks ran takes effect the next time they run: a push to the branch, or a maintainer re-running them.

## Alternatives considered

- **An Actions event policy that allows `pull_request_target` for these two files**: nothing to change in the code and the tick stays immediate, but it is a setting outside the repository that nobody sees, and the event is the one GitHub chose to block for good reasons.
- **`pull_request`**: runs the pull request's own workflow files with a read-only token on forks, so it can neither assign nor comment there.

## Consequences

- No setting is needed; the workflows say in their files how they run.
- A tick or a label added after the checks ran waits for their next run instead of acting at once; the bot's comment and the contributing guide say so.
- A first-time contributor's assignment waits, like their checks, for the owner's approval.
