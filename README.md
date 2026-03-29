# Stable

WezTerm wrapper for managing terminal-based AI agents.

## What is Stable?

Stable makes it easy to spawn, monitor, and manage multiple AI agents running in WezTerm terminal panes. Think of it as a stable of workers — each agent gets its own stall.

## Goals

- Spawn named agent terminals (`stable spawn reviewer`)
- List and monitor running agents (`stable list`)
- Attach to any agent's terminal (`stable attach builder`)
- Clean lifecycle management — start, monitor, restart, retire
- Designed to pair with [Loom](https://github.com/TechnicallyShaun/loom) (skills) and [Chronicle](https://github.com/TechnicallyShaun/chronicle) (event log)

## Status

🚧 Early design phase — see [Issues](https://github.com/TechnicallyShaun/stable/issues) for planned work.

## Part of the Toolkit

| Tool | Purpose |
|------|---------|
| [Loom](https://github.com/TechnicallyShaun/loom) | Weave and distribute AI skills |
| **Stable** | House and manage terminal agents |
| [Chronicle](https://github.com/TechnicallyShaun/chronicle) | Record what they all did |
