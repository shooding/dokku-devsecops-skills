# Dokku DevSecOps Skills

A project-independent set of [Claude Code](https://docs.claude.com/en/docs/claude-code) skills for operating [Dokku](https://dokku.com) PaaS servers safely. Built for **DevSecOps** workflows: deployment, configuration management, fleet auditing, networking/TLS, resource control, observability, security hardening, and backup/restore.

- **Target version:** Dokku **0.37.x** (commands verified against a live 0.37.9 host and the [official v0.37.10 docs](https://dokku.com/docs~v0.37.10/)).
- **Favored builder:** the **Dockerfile builder** (`dokku builder:set <app> selected dockerfile`) — deterministic, reproducible, and CI/registry-friendly.
- **Safety posture:** every skill is **read-only by default**. Any state-changing command (deploy, `:set`, `:unset`, `:enable/:disable`, proxy/cert changes, restarts) must be **confirmed with the operator first**, and destructive operations are called out explicitly.

> These skills wrap documented Dokku commands. Command names and flags are version-sensitive — always re-check `dokku <group>:help` on your own host before running mutations. Where a skill includes opinionated guidance that goes beyond the official docs, it is labelled **(recommendation, not documented behavior)**.

## Skills

| Skill | Purpose |
|-------|---------|
| `dokku-deploy-dockerfile` | Deploy / redeploy / roll back apps using the Dockerfile builder (git push, `git:sync`, `git:from-image`, deploy-branch, scaling). |
| `dokku-zero-downtime-checks` | Configure and verify zero-downtime deploys via `app.json` healthchecks and the `checks` plugin. |
| `dokku-config-secrets` | Manage app/global config vars and secrets safely (`--no-restart`, `--encoded`, key-only audits). |
| `dokku-app-audit` | Read-only health, config, and drift audit of one app or the whole fleet. |
| `dokku-ports-domains-proxy` | Manage proxy port maps, domains/vhosts, and the proxy implementation; debug wrong-port / 502 issues. |
| `dokku-tls-letsencrypt` | Custom TLS certs (`certs`) and automated Let's Encrypt (`letsencrypt` plugin) with expiry checks. |
| `dokku-resource-limits` | CPU/memory/network limits and reservations per app/process-type. |
| `dokku-logs-events-trace` | App logs, failed-deploy logs, the platform event/audit log, and Vector log shipping. |
| `dokku-security-hardening` | DevSecOps audit & hardening: SSH deploy keys, container `docker-options`, port exposure, TLS/secret hygiene, image cleanup. |
| `dokku-backup-restore` | Composed backup/restore of config, persistent storage, and datastore services (no single `dokku backup` command). |

## Install

**As individual skills (simplest):**

```bash
cp -r plugins/dokku-devsecops-skills/skills/* ~/.claude/skills/
```

**As a Claude Code plugin marketplace** (this repo ships a `.claude-plugin/marketplace.json`):

```
/plugin marketplace add <your-github-username>/dokku-devsecops-skills
/plugin install dokku-devsecops-skills@dokku-devsecops-skills
```

The first command registers this repo as a marketplace; the second installs the plugin (`<plugin-name>@<marketplace-name>`). Both names are `dokku-devsecops-skills` for this single-plugin repo.

## Conventions used by every skill

- Commands assume you reach the host over SSH (e.g. an `ssh <alias> "dokku …"` wrapper or a local `dokku` shell). Substitute your own host/alias and `<app>` name.
- `<app>` is a placeholder for the application name; `--global` targets host-wide settings.
- "Verify" steps use only `*:report`, `*:list`, `logs`, and similar read-only commands.

## License

MIT — see [LICENSE](LICENSE).
