# Operations

## Deploying

Every merge to `main` runs three jobs in order:

1. **test** — `mix format --check-formatted`, compile with warnings as errors, and the test suite.
2. **deploy** — builds a release, installs it on the host, and restarts each instance in turn, running migrations on start.
3. **publish-mcp-registry** — republishes `server.json` to the official MCP Registry (below).

`deploy/deploy.sh` does the same by hand, and sets up a new host: it reads
`APP_PORTS` from `deploy/.env` and provisions one instance per port — the unit,
its generated `/etc/mcp-registry-<port>.env`, a health-check timer each, and an
nginx upstream built from the same list. Production is `APP_PORTS="4610 4611"`.
A `.env` that sets only the older `APP_PORT` keeps its single instance.

The deploy restarts one instance at a time and waits for it to answer on its own
port before touching the next, so [MCP Harbor](https://ai.mcpharbor.dev/) keeps
serving throughout. If an instance will not come up, the release symlink goes
back and every instance is restarted onto the previous release.

CI runs the copy of the receiver already installed at
`/usr/local/sbin/mcp-registry-receive`. Editing `deploy/receive-release.sh` does
not change what the next merge does — only a manual deploy replaces the
installed copy.

## Instances and the load balancer

nginx round-robins over two instances of the `mcp-registry@.service` template,
each named for the port it serves:

| Instance | Port | Role |
|---|---|---|
| `mcp-registry@4610` | 4610 | HTTP, and the sole owner of the official-registry scheduler |
| `mcp-registry@4611` | 4611 | HTTP only (`OFFICIAL_REGISTRY_SYNC=false`) |

- Per-instance overrides live in `/etc/mcp-registry-<port>.env`, **generated**
  from `APP_PORTS` by `remote-install.sh` — a manual deploy rewrites them, so do
  not hand-edit them. They are loaded *after* the shared `/etc/mcp-registry.env`. They have to be an `EnvironmentFile=`, not
  `Environment=` lines: `EnvironmentFile=` always wins over `Environment=`
  whatever order they appear in, so every instance would otherwise bind the
  same port.
- Only one instance may run the scheduler. It is a plain GenServer with no
  leader election, so two would both tick and sync. The first port in
  `APP_PORTS` gets `OFFICIAL_REGISTRY_SYNC=true`; the rest get `false`.
- `systemctl restart mcp-registry@4610` is invisible to visitors:
  `max_fails=3 fail_timeout=10s` drops a restarting instance from rotation.
- `mcp-registry-healthcheck@<port>.timer` polls each instance over HTTP every
  two minutes and restarts one that fails three times in a row — but never if
  its sibling is also unhealthy, so a bad release cannot be restart-looped.
- The old single-instance `mcp-registry.service` is **retired and disabled**. It
  must never run alongside the instances: it takes `PORT` from the shared env
  file, so it and that instance fight over the listener and the loser
  crash-loops.

## Publishing to the official registry

The last job publishes [MCP Harbor](https://ai.mcpharbor.dev/) as `io.github.lbesecker195/mcp-registry-search-directory`, authenticating with GitHub OIDC, so there is no secret to manage.

- It publishes only when the registry answers `404` for the current version. A `5xx` is retried and then skipped with a warning — a deploy never fails because the registry had a bad moment. To publish changed metadata, bump `version` in `server.json`.
- **Renaming:** add the old name to `RETIRED_SERVER_NAMES` in the workflow. It is marked deleted before the new name is published, because the registry allows one active server per endpoint URL and treats one server under several names as spam.

## Configuration

Set in the host's environment file.

| Variable | Purpose |
|---|---|
| `PHX_HOST`, `PORT`, `PHX_IP`, `PHX_SERVER` | where the site is served; each instance overrides `PORT` from its own env file |
| `APP_PORTS` (`deploy/.env` only) | the ports to run instances on, one each, whitespace-separated |
| `APEX_HOST` (`deploy/.env` only) | bare domain redirected to `PHX_HOST` with its `www`; blank leaves the apex alone |
| `ADSENSE_PUBLISHER_ID` (`deploy/.env` only) | written to `https://APEX_HOST/ads.txt`; blank writes no file |
| `DATABASE_URL`, `POOL_SIZE` | PostgreSQL |
| `SECRET_KEY_BASE` | session signing |
| `REGISTRY_PUBLISH_TOKEN` | lets API and MCP submissions publish immediately, and authorises review |
| `MCP_REGISTRY_LICENSE_KEY` | required for the app to start; ask the project owner for one |
| `OFFICIAL_REGISTRY_SYNC` | the 6-hourly mirror of the official registry |
| `PROBE_ENABLED`, `PROBE_BATCH_SIZE`, `PROBE_CONCURRENCY` | the prober |
| `DOCUMENTS_ENABLED` | the llms.txt / AGENTS.md fetcher |
| `DISCOVERY_PUSH`, `INDEXNOW_KEY` | announcing new and changed pages to search engines |
| `GEO_BLOCK_ENABLED`, `GEOIP_SOURCE`, `MAXMIND_LICENSE_KEY` | optional city-level geo block; off unless enabled |
| `SSA_ACCOUNT_ID`, `SSA_PROJECT` | usage analytics via [SeriouslySimpleAnalytics](https://seriouslysimpleanalytics.com/) |

Each scheduler can be switched off on its own with its `*_ENABLED` variable and a restart; no code change is needed.

### Analytics

One account ID drives both halves: the `wa.js` browser tag and the server-side
pings that count agents and crawlers, which never run JavaScript. The tag is
rendered by `Layouts.analytics_tag/1` in both of the site's `<head>`s — the root
layout and the standalone error page — so every page is covered, 404s included.

A blank `SSA_ACCOUNT_ID` counts as unset. That matters because a manual deploy
rewrites the host's env file wholesale: a value that is not carried over does
not merely revert, it silently switches analytics off everywhere while the site
keeps working normally.

## Domains and the apex redirect

[MCP Harbor](https://ai.mcpharbor.dev/) is served from `ai.mcpharbor.dev`. The
bare domain and its `www` redirect there from their own nginx site,
`/etc/nginx/sites-available/mcpharbor.dev`, rendered from `deploy/nginx-apex.conf`
and `APEX_HOST`.

**Why not a registrar URL redirect.** `.dev` is on the HSTS preload list, so
browsers and Google's crawlers rewrite `http://mcpharbor.dev` to HTTPS before the
request is sent. Registrar redirect services answer only on port 80, so the apex
times out instead of redirecting -- which is what broke AdSense verification.
They also drop the path, sending `/ads.txt` to `/`. Terminating TLS on our own
nginx is what makes the bare domain resolve at all, and `$request_uri` is what
keeps deep links to the [server directory](https://ai.mcpharbor.dev/servers)
intact.

**Setting it up on a host.**

1. Point the `@` and `www` records at the app server. This is a manual step at
   the registrar and the one part a deploy cannot do for you.
2. Once they have propagated, run `deploy/deploy.sh`. It installs the site, asks
   certbot for both names, and falls back to the apex alone when `www` is not
   pointed yet. If DNS has not propagated it warns and carries on rather than
   failing the run.
3. Between the DNS change and a successful certbot run, `https://mcpharbor.dev`
   refuses the TLS handshake rather than timing out, because `000-tls-guard`
   holds `default_server` on 443. That is the guard working as designed, not a
   new fault.

**ads.txt.** Served from `/var/www/<apex>/ads.txt`, written from
`ADSENSE_PUBLISHER_ID`. The root domain is where the IAB spec has crawlers look
for pages served from a subdomain, which is why it belongs on the apex rather
than on the app host. With no ID set the path 404s deliberately: AdSense reads a
placeholder and rejects the domain.

The app itself does not serve `/ads.txt`. The router's catch-all sends unknown
paths to the home page, and `static_paths` does not list it, so adding a file to
`priv/static` would not be enough.

## Memory

Each instance runs with `MemoryMax=3G` and `OOMPolicy=kill` — a hard ceiling
only, and **no `MemoryHigh`**. The host also has 20 GB of swap with
`vm.swappiness=10`.

The soft limit is deliberately gone. `MemoryHigh=2G` is what caused the
14-hour outage on 2026-12-08: the cgroup parked between the soft and hard
limits, so the kernel throttled it indefinitely, `MemoryMax` was never reached,
nothing exited, and `Restart=on-failure` therefore never fired. A stall is
invisible to a restart policy that only watches for exits. A hard ceiling, by
contrast, ends in a kill and a 5-second restart of that one instance while its
sibling keeps serving.

If pages slow down while the host has free memory, read the instance's cgroup
`memory.events`. A rising `high` count would mean a soft limit has been
reintroduced; `max` and `oom_kill` counts are the hard ceiling doing its job.

## Useful commands

On the host, against the running release:

```bash
bin/mcp_registry rpc "McpRegistry.OfficialRegistry.sync()"
bin/mcp_registry rpc "McpRegistry.Probe.Runner.run_batch(limit: 100)"
bin/mcp_registry rpc "McpRegistry.Documents.check_batch()"
```

`OfficialRegistry.sync(reapply: true)` pushes every upstream entry through the mapping again — needed once after the mapping starts reading a new `server.json` field. It writes only rows that actually change and announces nothing.

Locally, as Mix tasks: `mix registry.sync_official`, `mix probe.tools`, `mix mcp.approve <name>`, `mix discovery.announce`, `mix content.generate`.
