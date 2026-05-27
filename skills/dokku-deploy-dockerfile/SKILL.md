---
name: dokku-deploy-dockerfile
description: >
  Deploy, redeploy, or roll back a Dokku application using the Dockerfile builder.
  Use whenever deploying to a Dokku host, forcing the dockerfile builder, pushing
  code via git, syncing from a remote repo (git:sync), deploying a CI-built Docker
  image (git:from-image), setting the deploy branch, scaling processes (ps:scale),
  or rebuilding/restarting an app. Favors `builder:set <app> selected dockerfile`
  for deterministic, reproducible deploys. Targets Dokku 0.37.x.
---

# Dokku deployment with the Dockerfile builder

**Version:** Dokku 0.37.x. **Safety:** deploys and `:set` commands change running state — confirm the target app/host with the operator before running. Verify steps are read-only.

## Why the Dockerfile builder

Force it explicitly so deploys are reproducible and match the image your CI produces (the container port comes from `EXPOSE`, not a buildpack default):

```bash
dokku builder:set <app> selected dockerfile      # per app
dokku builder:set --global selected dockerfile    # host-wide default
```

Custom Dockerfile location (e.g. monorepo):

```bash
dokku builder-dockerfile:set <app> dockerfile-path .dokku/Dockerfile
dokku builder:set <app> build-dir services/api     # build context subdir
```

Confirm what is actually selected before deploying:

```bash
dokku builder:report <app>            # read-only; "Builder selected: dockerfile"
```

## Deploy methods (pick one)

**1. git push (developer machine → Dokku):**
```bash
git remote add dokku dokku@<host>:<app>
dokku git:set <app> deploy-branch main     # run on the host once
git push dokku main:master                  # pushing the deploy branch builds + deploys
```

**2. git:sync (Dokku pulls from a remote repo — good for CI/automation):**
```bash
dokku git:sync --build <app> https://github.com/org/repo.git main
# --build-if-changes  only rebuilds when the ref changed
# --skip-deploy-branch ignores the configured deploy-branch
```

**3. git:from-image (deploy a pre-built image from your registry — CI-friendly):**
```bash
dokku git:from-image <app> registry.example.com/org/app:<tag>
```

**4. git:from-archive (deploy a tarball/zip of the source):**
```bash
dokku git:from-archive <app> https://example.com/app-src.tar.gz
```

## Build-time configuration

Config vars are **runtime-only** for the Dockerfile builder. Pass build inputs as build args:

```bash
dokku docker-options:add <app> build '--build-arg NODE_ENV=production'
```
```dockerfile
ARG NODE_ENV=production
ENV NODE_ENV=${NODE_ENV}
```

Override the container start command without editing the Dockerfile:
```bash
dokku config:set <app> DOKKU_DOCKERFILE_START_CMD="node server.js"
```

## Scaling & process management

```bash
dokku ps:report <app>                    # read-only state
dokku ps:scale <app> web=2 worker=1      # scale process types (from Procfile)
dokku ps:rebuild <app>                   # rebuild from current source
dokku ps:restart <app>                   # restart without rebuild
```

## Rollback

Dokku has **no single rollback command**. Roll back by redeploying a previous artifact (recommendation, not documented behavior):

- **Image deploys:** re-run `dokku git:from-image <app> <previous-tag>` — this is the cleanest, which is another reason to favor image-based Dockerfile deploys.
- **git deploys:** push the previous commit, e.g. `git push dokku <old-sha>:master --force`.

## Verify after every deploy (read-only)

```bash
dokku ps:report <app>          # Running: true
dokku checks:run <app>         # healthchecks pass (see dokku-zero-downtime-checks)
dokku ports:report <app>       # proxy maps to the EXPOSE'd container port
dokku logs <app> -n 100        # no startup errors
```
