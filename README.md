# Frontend Master

Design-first frontend plugin: requirements, visual preview, your approval, then code and testing.

## Commands

- `/frontend-master:build-website <idea>` - full workflow
- `/frontend-master:create-design <idea>` - preview only
- `/frontend-master:improve-website` - existing project

## Install

### Claude Code (terminal)

```bash
claude plugin marketplace add Keerthi17072000/claude-frontend-master
claude plugin install frontend-master@frontend-master-local
```

Restart the session, then type `/frontend-master:build-website`.

### Claude Desktop

The Code tab uses the same installed plugins, so run the two commands above.

### Try without installing

```bash
git clone https://github.com/Keerthi17072000/claude-frontend-master
claude --plugin-dir ./claude-frontend-master
```

## Optional: paprika3d for 3D testing

Third-party tool (Keeno Corp); review it before installing. Needs Google Chrome and Node 20.11+.

```bash
claude plugin marketplace add Keeno-Corp/paprika3d
claude plugin install paprika3d@paprika3d
```
