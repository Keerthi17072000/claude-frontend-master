# Frontend Master

Design-first frontend plugin: requirements, visual preview, your approval, then code and testing.

## Commands

- `/frontend-master:build-website <idea>` - full workflow
- `/frontend-master:create-design <idea>` - preview only
- `/frontend-master:improve-website` - existing project

## Install (terminal, also used by Claude Desktop's local Code sessions)

```bash
claude plugin marketplace add ~/claude-frontend-master
claude plugin install frontend-master@frontend-master-local
```

Try without installing: `claude --plugin-dir ~/claude-frontend-master`

## Optional: paprika3d for 3D testing

Third-party tool (Keeno Corp); review it before installing. Needs Google Chrome and Node 20.11+.

```bash
claude plugin marketplace add Keeno-Corp/paprika3d
claude plugin install paprika3d@paprika3d
```
