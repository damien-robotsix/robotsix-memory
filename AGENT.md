# Agent conventions

This repository follows the conventions in
[robotsix-standards](https://github.com/damien-robotsix/robotsix-standards).

robotsix-memory is a **deployable component** — the fleet memory API
wrapper. It runs as the `memory` container: a thin FastAPI service
owning the fleet-facing `/remember`, `/recall`, `/reflect` and
`/chat-skill` contract, backed by the pinned `memory-hindsight` engine
container.

Repository-specific rules for agents working in this repository.

## CI workflows

- Before adding a `dependency-review` gate to a repository, confirm that
  Dependency graph is enabled under Settings → Code security; otherwise the
  check fails on every pull request with "Dependency review is not supported
  on this repository".
