# Dokku 0.37.x verified command reference

Command inventory used across these skills, verified against a live Dokku **0.37.9** host (`dokku <group>:help`) and the [official v0.37.10 docs](https://dokku.com/docs~v0.37.10/). Read-only commands are marked **[ro]**; everything else changes state and should be confirmed before running.

## builder / builder-dockerfile
```
dokku builder:report [<app>] [<flag>]                 # [ro]
dokku builder:set <app> selected dockerfile           # force Dockerfile builder
dokku builder:set --global selected dockerfile        # host-wide default
dokku builder:set <app> selected                      # clear (re-enable auto-detect)
dokku builder:set <app> build-dir <subdir>            # monorepo build dir
dokku builder-dockerfile:report [<app>]               # [ro]
dokku builder-dockerfile:set <app> dockerfile-path .dokku/Dockerfile
```
Valid `selected` values: `dockerfile`, `herokuish`, `pack`, `lambda`, `null` (also `nixpacks`, `railpack` on this host via plugins).

## git (deploy methods)
```
dokku git:report <app>                                # [ro]
dokku git:set <app> deploy-branch main
dokku git:sync [--build|--build-if-changes] [--skip-deploy-branch] <app> <repo> [<ref>]
dokku git:from-image <app> <docker-image> [<user> <email>]
dokku git:from-archive <app> <archive-url> [<user> <email>]
dokku git:load-image <app> <docker-image>             # image via stdin
```
Standard remote deploy: `git push dokku <local>:master` (pushing the deploy-branch triggers a build).

## ps (processes)
```
dokku ps:report <app>                                 # [ro]
dokku ps:scale [--skip-deploy] <app> web=2 worker=1
dokku ps:rebuild [--all|<app>]
dokku ps:restart [--all|<app>] [<proc>]
dokku ps:stop / ps:start [--all|<app>]
```

## checks (zero-downtime)
```
dokku checks:report <app>                             # [ro]
dokku checks:enable  <app> [proc,proc]
dokku checks:disable <app> [proc,proc]                # ** causes downtime on deploy **
dokku checks:skip    <app> [proc,proc]
dokku checks:run     <app> [proc,proc]
dokku checks:set [--global|<app>] wait-to-retire 60
```
Tuning env vars: `DOKKU_DEFAULT_CHECKS_WAIT` (10), `DOKKU_CHECKS_WAIT` (5), `DOKKU_CHECKS_TIMEOUT` (30), `DOKKU_CHECKS_ATTEMPTS` (5), `wait-to-retire` (60).

## config (env / secrets)
```
dokku config:show   [--merged] (<app>|--global)       # [ro] prints values
dokku config:keys   [--merged] (<app>|--global)       # [ro] keys only (no values)
dokku config:get    [--quoted] (<app>|--global) KEY   # [ro]
dokku config:export [--format=FORMAT] [--merged] (<app>|--global)   # [ro]
dokku config:set   [--encoded] [--no-restart] (<app>|--global) K=V [K2=V2 ...]
dokku config:unset [--no-restart] (<app>|--global) K [K2 ...]
dokku config:import [--no-restart] [--replace] (<app>|--global) [FILE|-]
dokku config:clear  [--no-restart] (<app>|--global)
dokku config:bundle [--merged] (<app>|--global)       # tar of env
```

## ports
```
dokku ports:report <app>                              # [ro] shows "Port map" + "Port map detected"
dokku ports:list <app>                                # [ro]
dokku ports:set    <app> http:80:8080 [https:443:8080 ...]
dokku ports:add    <app> http:8081:8080
dokku ports:remove <app> 8081
dokku ports:clear  <app>
```
Format `scheme:host-port:container-port`. Buildpack default detected map is `http:80:5000`; Dockerfile apps detect from `EXPOSE`.

## domains / proxy
```
dokku domains:report [<app>|--global]                 # [ro]
dokku domains:set <app> app.example.com [...]
dokku domains:add / domains:remove / domains:clear <app> ...
dokku domains:enable / domains:disable <app>          # VHOST on/off
dokku domains:set-global / add-global / remove-global <domain> ...
dokku proxy:report <app>                              # [ro]
dokku proxy:set <app> <nginx|caddy|haproxy|traefik|openresty>
dokku proxy:enable / proxy:disable <app>
dokku proxy:build-config [--all|<app>]
```

## certs / letsencrypt
```
dokku certs:report <app>                              # [ro] issuer + expiry
dokku certs:add    <app> server.crt server.key        # or tarball on stdin
dokku certs:update <app> server.crt server.key
dokku certs:remove <app>
dokku certs:generate <app> <domain>                   # CSR + self-signed
# letsencrypt is the dokku/dokku-letsencrypt plugin (install separately):
dokku letsencrypt:set <app> email you@example.com
dokku letsencrypt:enable <app>
dokku letsencrypt:list                                # [ro] apps + expiry
dokku letsencrypt:active <app>                        # [ro]
dokku letsencrypt:auto-renew [<app>]
dokku letsencrypt:cron-job --add
dokku letsencrypt:revoke <app>
```

## resource
```
dokku resource:report <app>                           # [ro]
dokku resource:limit   [--process-type <pt>] [--cpu N --memory N --memory-swap N \
                        --network N --network-ingress N --network-egress N --nvidia-gpu N] <app>
dokku resource:reserve [--process-type <pt>] [...same flags...] <app>
dokku resource:limit   --cpu clear <app>              # clear one value
dokku resource:limit-clear   [--process-type <pt>] <app>
dokku resource:reserve-clear [--process-type <pt>] <app>
```
Units are **scheduler-specific** (docs). Takes effect on next deploy/rebuild.

## logs / events / trace
```
dokku logs <app> [-t] [-n N] [-p <proc>] [-q]         # [ro]
dokku logs:failed [--all|<app>]                       # [ro]
dokku logs:report <app>                               # [ro]
dokku logs:set [--global|<app>] <key> <value>
dokku logs:vector-start / vector-stop / vector-logs
dokku events [-t]                                     # [ro] recent events
dokku events:list                                     # [ro] audit trail
dokku events:on / events:off
dokku trace:on / trace:off                            # verbose debug (may print secrets)
```

## security-adjacent
```
dokku ssh-keys:list [--format text|json] [<name>]     # [ro]
dokku ssh-keys:add <name> [/path/to/key]
dokku ssh-keys:remove [--fingerprint FP|<name>]
dokku docker-options:report <app>                     # [ro]
dokku docker-options:add    <app> <build,deploy,run> "<docker-flag>"
dokku docker-options:remove <app> <phase(s)> "<docker-flag>"
dokku registry:login [--password-stdin] <app>|--global <server> <user> [<pass>]
dokku cleanup                                         # remove exited containers + dangling images
```

## storage (persistence / backup)
```
dokku storage:list <app> [--format text|json]         # [ro] host:container mounts
dokku storage:report <app>                            # [ro]
dokku storage:mount   <app> /var/lib/dokku/data/storage/<app>:/data
dokku storage:unmount <app> <host-dir:container-dir>
dokku storage:ensure-directory [--chown <opt>] <dir>
```
