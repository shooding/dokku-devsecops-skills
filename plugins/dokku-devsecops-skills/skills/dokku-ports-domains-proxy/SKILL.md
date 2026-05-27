---
name: dokku-ports-domains-proxy
description: >
  Manage and verify Dokku proxy port mappings, domains/vhosts, and the proxy
  implementation. Use when mapping host ports to container ports, debugging 502s or
  "wrong port" / connection-refused issues, adding or removing domains, enabling or
  disabling vhost support, or switching/rebuilding the proxy (nginx, caddy, haproxy,
  traefik, openresty). Targets Dokku 0.37.x.
---

# Dokku ports, domains & proxy

**Version:** Dokku 0.37.x. **Safety:** `ports:*` (except list/report), `domains:*`, and `proxy:*` (except report) change routing — confirm before running. Switching proxy type or `proxy:disable` can take an app offline. `ports:report`, `ports:list`, `domains:report`, `proxy:report` are read-only.

## Port mappings

Format is `scheme:host-port:container-port`.

```bash
dokku ports:report <app>      # read-only: shows "Port map" (configured) + "Port map detected"
dokku ports:list <app>
dokku ports:set    <app> http:80:8080 https:443:8080
dokku ports:add    <app> http:8081:8080
dokku ports:remove <app> 8081
dokku ports:clear  <app>
```

**Detected vs configured:** Dokku auto-detects a map at deploy time — `http:80:5000` for buildpack apps (the herokuish default), or the `EXPOSE`d port for Dockerfile apps. An explicit `Port map` (set via `ports:set`) overrides the detection. If `ports:report` shows the proxy pointing at the wrong container port, that is the usual cause of 502 / connection-refused — align the container-port half with the port your app actually listens on.

> With the favored **Dockerfile builder**, control the container port with `EXPOSE` in the Dockerfile so the detected map is correct without manual `ports:set`.

## Domains (vhosts)

```bash
dokku domains:report <app>                 # read-only
dokku domains:set <app> app.example.com    # replace the app's domain list
dokku domains:add <app> alt.example.com
dokku domains:remove <app> alt.example.com
dokku domains:clear <app>
dokku domains:enable <app>                 # turn vhost routing on
dokku domains:disable <app>                # off (access by IP/port only)
# host-wide:
dokku domains:set-global apps.example.com
dokku domains:add-global / remove-global / clear-global
```

## Proxy implementation

```bash
dokku proxy:report <app>                   # read-only: type + enabled state
dokku proxy:set <app> nginx                # nginx | caddy | haproxy | traefik | openresty
dokku proxy:enable <app>
dokku proxy:disable <app>                  # ** removes proxying — app no longer reachable via vhost **
dokku proxy:build-config --all             # regenerate proxy config (e.g. after manual edits)
```

`nginx` is the default proxy on a standard install. Changing proxy type is a host-level decision — confirm with the operator, and prefer doing it on staging first.

## Verify (read-only)

```bash
dokku ports:report <app>
dokku domains:report <app>
dokku proxy:report <app>
curl -I https://app.example.com            # from a client; expect 200/redirect
```
