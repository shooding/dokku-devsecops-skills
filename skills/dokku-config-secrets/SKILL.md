---
name: dokku-config-secrets
description: >
  Safely manage Dokku application and global config vars and secrets. Use when
  setting or unsetting environment variables, importing/exporting config, avoiding
  unnecessary app restarts with --no-restart, handling values containing special
  characters or newlines with --encoded, auditing which keys are set without leaking
  their values (config:keys), or migrating environment between apps. Targets Dokku 0.37.x.
---

# Dokku config & secret management

**Version:** Dokku 0.37.x. **Safety:** `config:set`/`config:unset`/`config:clear` **restart the app by default**. Treat all values as secrets — never paste `config:show` output into shared logs, tickets, or chats. Read-only inspection: `config:keys`, `config:get`, `config:show`, `config:export`.

## Inspect without leaking

```bash
dokku config:keys <app>             # KEY names only — safe to share for audits
dokku config:keys --merged <app>    # include inherited --global keys
dokku config:show <app>             # prints VALUES — sensitive, do not share
dokku config:get --quoted <app> KEY # single value, quoted
```

For a DevSecOps audit of which apps define a sensitive key, loop `config:keys` over `apps:list` — it never reveals values.

## Set / unset

```bash
dokku config:set <app> KEY1=value1 KEY2=value2
dokku config:set --no-restart <app> KEY=value     # defer the restart (batch changes)
dokku config:unset <app> KEY1 KEY2
dokku config:set --global GLOBAL_KEY=value         # host-wide default for all apps
```

Restarting applies the new env immediately; `--no-restart` lets you stage several edits and then deploy/restart once.

## Values with special characters / newlines

Use `--encoded` and base64-encode the value so spaces, quotes, `=`, and newlines survive intact:

```bash
dokku config:set --encoded <app> PRIVATE_KEY="$(base64 < key.pem)"
```

## Import / export / bundle (migration & backup)

```bash
dokku config:export <app>                  # print env (formats via --format)
dokku config:export --format=json <app>
dokku config:bundle <app> > <app>-env.tar  # tarball of the environment
dokku config:import <app> < env.file       # load from file or stdin
dokku config:import --replace <app> < env.file   # replace instead of merge
```

Handle exported env files as secrets: store encrypted, never commit to git.

## Build vs runtime (Dockerfile builder)

Config vars are injected at **runtime only** — they are **not** available during `docker build`. For build-time inputs use build args (and remember they may be baked into image layers, so do not pass real secrets this way):

```bash
dokku docker-options:add <app> build '--build-arg NODE_ENV=production'
```
*(recommendation, not documented behavior: keep real secrets out of build args and image layers; inject them at runtime via `config:set`.)*

## Verify (read-only)

```bash
dokku config:keys <app>     # expected keys present
dokku ps:report <app>       # Running: true after a restart
```
