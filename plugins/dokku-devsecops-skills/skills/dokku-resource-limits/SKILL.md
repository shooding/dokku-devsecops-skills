---
name: dokku-resource-limits
description: >
  Set and audit CPU, memory, and network resource limits and reservations for Dokku
  apps and individual process types. Use when constraining a container's memory or
  CPU, reserving guaranteed capacity, preventing one app from starving others
  (noisy-neighbor), bounding blast radius for security, or reviewing the current
  resource policy. Targets Dokku 0.37.x.
---

# Dokku resource limits & reservations

**Version:** Dokku 0.37.x. **Safety:** `resource:limit`/`reserve` and their `-clear` variants change scheduling and take effect on the **next deploy/rebuild** — confirm before running. `resource:report` is read-only.

- **limit** = the maximum a container may use (hard cap).
- **reserve** = capacity guaranteed/requested for the container.

## Inspect (read-only)

```bash
dokku resource:report <app>
```

## Set limits / reservations

```bash
dokku resource:limit   --cpu 100 --memory 512 <app>
dokku resource:reserve --memory 256 <app>
dokku resource:limit   --process-type worker --memory 256 <app>
```

Available flags (RESOURCE_OPTS):

| Flag | Constrains |
|------|-----------|
| `--cpu` | CPU allocation |
| `--memory` | memory allocation |
| `--memory-swap` | memory + swap allocation |
| `--network` | network bandwidth |
| `--network-ingress` | inbound bandwidth |
| `--network-egress` | outbound bandwidth |
| `--nvidia-gpu` | GPU access |

Scope to a process type with `--process-type <type>` (defaults to all).

> **Units are scheduler-specific** (per the docs: *"the meaning of values and their units are specific to the scheduler in use"*). On the default `docker-local` scheduler, `--memory 512` is megabytes; confirm the interpretation for your scheduler before relying on exact values *(recommendation — verify on your host)*.

## Clear

```bash
dokku resource:limit --cpu clear <app>        # clear a single value
dokku resource:limit-clear <app>              # clear all limits
dokku resource:reserve-clear <app>            # clear all reservations
dokku resource:limit-clear --process-type worker <app>
```

## Apply

Limits affect the `run`/`deploy` phases (not `build`) and apply on the next deploy or rebuild:

```bash
dokku ps:rebuild <app>     # confirm with operator first
```

## DevSecOps note

*(recommendation, not documented behavior)* Always set at least a **memory limit** on every internet-facing app so a runaway or exploited process cannot exhaust host memory and take down neighboring apps.

## Verify (read-only)

```bash
dokku resource:report <app>
```
