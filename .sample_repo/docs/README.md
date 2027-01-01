# Documentation

Keep durable documentation near the code it explains when that improves
ownership. Use this directory for cross-project material:

| Area | Contents |
| --- | --- |
| `architecture/` | Current system boundaries, ownership, data flow, and decisions |
| `development/` | Local setup, build, test, style, and debugging commands |
| `guides/` | End-to-end feature, integration, and extension workflows |
| `runbooks/` | Operational response, rollout, rollback, and recovery procedures |
| `design/` | Proposals with an explicit status, owner, and decision needed |

Create these subdirectories when there is content for them; do not create empty
scaffolding.

Documentation should have an owner, audience, and accurate status. Link to one
canonical explanation instead of copying it into several guides. Update
behavioral and operational docs in the same change as the code they describe.
Archive or delete superseded material rather than leaving contradictory
instructions.
