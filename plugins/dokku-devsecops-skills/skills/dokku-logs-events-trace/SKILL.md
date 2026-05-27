---
name: dokku-logs-events-trace
description: >
  Inspect Dokku application logs, failed-deploy logs, the platform event/audit log,
  and optional Vector log shipping; toggle command tracing for debugging. Use when
  tailing an app's logs, debugging why a deploy failed, auditing which dokku commands
  ran on the host (events), centralizing logs to an external sink (Vector), or
  enabling verbose trace output. Targets Dokku 0.37.x.
---

# Dokku logs, events & trace

**Version:** Dokku 0.37.x. **Safety:** `logs`, `logs:failed`, `logs:report`, `events`, `events:list` are read-only. `logs:set`, `logs:vector-start/stop`, `events:on/off`, and `trace:on/off` change state — confirm first.

## Application logs (read-only)

```bash
dokku logs <app>                 # recent output
dokku logs <app> -t              # follow (tail)
dokku logs <app> -n 200          # last 200 lines
dokku logs <app> -p web          # only the 'web' process type
dokku logs:failed <app>          # logs from the last FAILED deploy
dokku logs:failed --all          # failed-deploy logs across all apps
dokku logs:report <app>          # log configuration
```

## Centralized log shipping (Vector)

Dokku can ship container logs through [Vector](https://vector.dev) to an external sink (S3, Elasticsearch, a SIEM, etc.) — useful for DevSecOps retention and alerting:

```bash
dokku logs:set <app> vector-sink '<sink-config>'   # configure the destination
dokku logs:vector-start                            # start the Vector container
dokku logs:vector-logs                             # inspect Vector's own logs
dokku logs:vector-stop
```

> The exact `vector-sink` value format depends on the Vector sink you choose — consult the Dokku logs docs and Vector sink reference for your destination before setting it *(verify; sink syntax is destination-specific)*.

## Platform event / audit log

The events log records dokku commands executed on the host — a lightweight audit trail:

```bash
dokku events            # recent events
dokku events -t         # follow
dokku events:list       # full list
dokku events:on         # enable logging (confirm)
dokku events:off        # disable (confirm — loses the audit trail)
```

*(recommendation, not documented behavior)* Keep `events` **on** in production and ship `events:list` output to your central log store so platform changes are auditable.

## Trace (debugging only)

```bash
dokku trace:on          # verbose command tracing — VERBOSE and may print secrets
dokku trace:off         # default; keep off in production
```

> Trace output can include sensitive values from command execution. Enable only transiently while debugging, then turn it off. Never leave trace on in production.
