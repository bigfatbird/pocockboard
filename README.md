# PocockBoard

A local-first kanban board and issue tracker for projects that don't have a remote issue tracker set up.

## Why

Plenty of projects start without Jira, GitHub Issues, or any other hosted project software. PocockBoard is intended to fill that gap with a local installable frontend for capturing, triaging, and moving tickets on a kanban board, so AI-assisted development workflows (such as the Matt Pocock skills) can have a set of issues to work against.

## Planned features

The frontend is not implemented yet. The intended features are:

- **Kanban first** — tickets live on a board and can be moved between columns as work progresses.
- **Editable tickets** — create, edit, and update tickets directly in the frontend.
- **Local-first** — runs on your machine, no remote service or account required.

## Roadmap

These features are planned but not yet implemented:

- **Versioning** — versioned data so board history is never lost.
- **Local database** — persistent storage so tickets survive restarts.
- **Export** — move tickets to established issue trackers (GitHub Issues, Jira, etc.) when the project grows into one.

## Status

Early stage. Expect breaking changes.
