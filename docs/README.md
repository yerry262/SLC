# SLC docs

Design notes, decisions, requirements and requests for this repo.

| File | Purpose |
|---|---|
| [DESIGN.md](DESIGN.md) | Architecture overview, goals and non-goals, components, data flow |
| [requirements.md](requirements.md) | Functional and non-functional requirements as checkable bullets |
| [requests.md](requests.md) | Backlog of open requests and ideas |
| [features/_template.md](features/_template.md) | Template for a feature spec; copy to `features/<name>.md` |
| [decisions/](decisions/) | Decision records (ADRs), numbered `NNNN-slug.md` |

Decision records:

- [0001. Static JSON snapshots, no live backend](decisions/0001-static-json-snapshots-no-backend.md)
- [0002. Refresh data with a systemd timer on the node, not a self-hosted runner](decisions/0002-node-local-systemd-timer-refresh.md)
- [0003. Hash routing with no router dependency](decisions/0003-hash-routing-no-router-dependency.md)

To add a decision, copy the structure of an existing record (Status, Context, Decision, Consequences) and use the next number.
