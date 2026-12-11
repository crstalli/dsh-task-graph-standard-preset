# @local/dsh-project-standard-preset

DSH agent-preset bundle: **Project (Standard)** — full-snapshot standard preset plus the TASKS.md task-graph persona (Ready frontier, validator-enforced checkpoints, bounded retries).

Mirrored from `presets/task-graph-standard/` in [crstalli/dsh-skills](https://github.com/crstalli/dsh-skills); that repo is the source of truth. Rebuild and push here on every change.

Install into a DSH profile (live, no restart):

```
plugin_manager.install_bundle "github:crstalli/dsh-task-graph-standard-preset#v1.1.0"
```

The companion `task-graph` skill must be installed at `$DSH_HOME/skills/task-graph` (see dsh-skills README) for the persona's validator path to resolve.
