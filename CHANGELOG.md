# Changelog

All notable changes to this collection will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this collection adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.11.0] - 2026-12-30

### Added

- `traefik`: `traefik_http_redirect` (default `false`) also publishes port 80 on `traefik_https_bind_address`. The `web` entrypoint already redirected HTTP to HTTPS, but port 80 was never published, so `http://` links, and browsers that try HTTP first, got a refused connection. Turning it on changes the unit and restarts Traefik once. The default scenario checks the port is published when it's on and absent by default.

## [0.10.0] - 2026-12-30

Upgrading takes the Traefik dashboard off 443, serves it on the host's `127.0.0.1:8081` instead, and restarts Traefik once, which briefly interrupts HTTPS for every routed service. Set `traefik_dashboard_via_hostname: true` to keep it on 443.

### Security

- `traefik`: **the dashboard is no longer routed by default** (#116). The role always routed `traefik_hostname` on 443 to `api@internal` with no login, so anyone who could reach the host could read every router, backend URL and middleware. The new `traefik_dashboard_via_hostname` (default `false`) turns the route on, and `traefik_dashboard_ip_allowlist` (addresses or CIDRs) and `traefik_dashboard_basic_auth_users` (htpasswd lines) protect it with Traefik's `ipAllowList` and `basicAuth`. `danmwallace.docker.traefik` uses the same names. The `dynamic_conf.yml` task no longer shows a diff, since the file can hold password hashes.

### Added

- CI: a `molecule` job runs the roles' molecule scenarios on every push to `main` and every PR, as in the docker, linux and hermes collections. A PR runs only the scenarios of the roles it touches (and of roles that call one of them); changes to `galaxy.yml`, `.config/molecule/`, the workflow or `.github/scripts/molecule_matrix.py` run them all.
- Renovate tracks the instance images in molecule `create.yml` files, all in one PR.

### Changed

- Molecule: the Fedora scenarios run on Fedora 45 instead of 42, which is end-of-life (#110).

### Fixed

- `traefik`: the dashboard answers on the host's `127.0.0.1:8081`. The port was published, but no entrypoint listened on it. A `traefik` entrypoint on `:8081` and a `dashboard-local` router, which answers only to `127.0.0.1` and `localhost`, now serve it, with the login if `traefik_dashboard_basic_auth_users` is set. The new `traefik_dashboard_local_port` (default `true`, as in `danmwallace.docker.traefik`) turns it off. An allowlist admits only the host, through `proxy_network`'s gateway, so other containers get 403.
- Molecule: the `arcane`, `dashy`, `grimmory`, `it_tools`, `librechat`, `n8n` and `semaphore` verify playbooks no longer assert literal image tags. They read the pins from the role's `defaults/main.yml`, or from the unit template for the postgres images. All but `it_tools` and `semaphore` were already failing against tags Renovate had moved. The `arcane` `upgrade` scenario reads its starting socket-proxy pin from the defaults for the same reason.

## [0.9.0] - 2026-12-23

### Added

- `traefik`: `traefik_extra_networks` (default `[]`) lists further Quadlet `.network` files Traefik joins, so it can reach a container kept off `proxy_network`, such as a fenced Hermes agent on `hermes.network`. The default scenario checks an extra network renders as a `Network=` line and that the default renders only Traefik's own two.

## [0.8.3] - 2026-12-23

### Fixed

- `semaphore`: the admin user is created. The role runs `semaphore server --no-config`, which skips the image's `server-wrapper`, the only thing that created the admin from `SEMAPHORE_ADMIN*`, so every deployment had no users and nobody could log in. After the services start, the role reads `semaphore user list` (retrying while a fresh server migrates its database) and runs `semaphore user add --admin` only when `semaphore_admin` is missing; adding an existing login makes Semaphore panic. The password is not on the command line: an `sh -c` script inside the container expands `SEMAPHORE_ADMIN_PASSWORD` from `semaphore.env`. The admin is created once and never updated, so changing `semaphore_admin_password` later does not change an existing admin's password. A first `--check` run still passes: the user list is read in check mode too, and fails quietly when the container doesn't exist yet. Check mode can't preview the add itself: like any `command` task it shows as skipped, not changed. Molecule now runs a `check` step before `converge`. New variable `semaphore_exec` (default `[podman, exec, semaphore]`), for Molecule's stub.

## [0.8.2] - 2026-12-21

Upgrading from 0.8.1 restarts `traefik-socket-proxy` and Traefik once, which briefly interrupts HTTPS for every routed service. `dashy`, `n8n` and `librechat`'s Meilisearch restart where their default version is in use.

### Fixed

- `traefik`: routes to services on the host through `host.containers.internal` no longer return 502 after the move to the socket proxy in 0.8.0. Traefik is on two networks since then, and Podman may resolve that name to the gateway of the `Internal=true` `traefik-socket` network, which firewalld does not trust, so host firewall rules blocked the route (#101). `traefik.container` now sets `AddHost=` for `host.containers.internal` and `host.docker.internal` to `proxy_network`'s gateway, which the role reads with `podman network inspect`. The first run after upgrading rewrites the unit and restarts Traefik once. If `systemd-proxy_network` is ever recreated with another subnet, re-run the role.

### Changed

- `traefik`: default `v3.8.2` → `v3.8.3`, and a newer digest of the `3.4` socket proxy image (#98).
- `n8n`: default `2.50.14` → `2.50.16` (#97).
- `dashy`: default `4.10.4` → `4.10.8` (#96).
- `librechat`: Meilisearch `v1.60.1` → `v1.60.2` (#95).

## [0.8.1] - 2026-12-20

No rendered file changes, so upgrading from 0.8.0 restarts nothing.

### Fixed

- A first `--check` run no longer fails at "Enable and start <unit>.service" with "Could not find the requested service <unit>.service: host". This hit `traefik` on hosts upgrading to 0.8.0, where `traefik-socket-proxy.service` is new, and every role on a fresh host. `--check` never writes the Quadlet file, so `daemon_reload` generates no unit for systemd to find. In check mode only, each Quadlet start task now reports a missing unit as `changed` ("would start"). The restart tasks that follow then skip it, so the prediction matches a real run. Outside check mode the error still fails the task. Roles: `arcane`, `dashy`, `grimmory`, `it_tools`, `librechat`, `n8n`, `semaphore`, `traefik`, `uptime_kuma`.
  - The tolerance keys off `ansible_check_mode`, which only `--check` on the command line sets; a task- or play-level `check_mode: true` does not.
  - `traefik` gains a `check` molecule scenario that runs the role with `--check` on a fresh host with rootful Podman and real systemd, then asserts that nothing was written or started.

## [0.8.0] - 2026-12-20

0.7.3 was never tagged or published to Galaxy, so 0.8.0 is the first published release that includes the 0.7.3 changes below. Upgrading from 0.7.2 restarts each service whose unit or env file changes, once; the entries below say which.

### Security

- `traefik`: Traefik no longer mounts the rootful Podman socket and no longer sets `SecurityLabelDisable=true` (#90). `:ro` on a bind-mounted UNIX socket does not limit the API, so a compromise of Traefik, the internet/LAN-facing ingress, meant root on the host. The Docker provider now reads the API from a new `traefik-socket-proxy` Quadlet unit (`ghcr.io/tecnativa/docker-socket-proxy`, pinned by the new `traefik_socket_proxy_version`, same pin as `arcane_socket_proxy_version`) at `tcp://traefik-socket-proxy:2375`, over a new `Internal=true` `traefik-socket` network with no published port. The proxy allows only `CONTAINERS`, `EVENTS`, `PING` and `VERSION`, with `POST=0`, which is what Traefik v3's Docker provider calls. Only the proxy mounts the socket and runs unconfined (`spc_t`), as `arcane-socket-proxy` does; Traefik runs as `container_t` again. `traefik.container` has `Requires=`/`After=traefik-socket-proxy.service`.
  - The role now starts and restarts its units itself, in dependency order and at most once each per run, as `arcane` does (#77). It no longer notifies the `Restart traefik` handler, which stays for plays that notify it.
  - The first run after upgrading writes `traefik-socket.network` and `traefik-socket-proxy.container`, starts the proxy, and restarts Traefik once, which briefly interrupts HTTPS. Later runs change nothing.
  - Residual exposure: a compromised Traefik can still read container metadata through `GET /containers/...`, including environment variables from `EnvironmentFile=`. See the role README.

### Changed

- `arcane`: the SELinux comment in `arcane-socket-proxy.container` no longer says the `traefik` unit runs `spc_t`. That stopped being true with #90; it now points at `traefik-socket-proxy`. The comment is part of the rendered unit, so the first run restarts `arcane-socket-proxy` and, through `Requires=`, Arcane once. The role README is corrected the same way.
- Image pins bumped by Renovate since 0.7.3: `arcane` v3.3.1 (socket proxy `3.4@sha256:0467aabf…`), `dashy` 4.10.4, `grimmory` v3.5.1 (MariaDB 11.8.10), `librechat` Meilisearch v1.60.1 and RAG API v0.9.2, `n8n` 2.50.14, `traefik` v3.8.2, `uptime_kuma` 2.5.13.

## [0.7.3] - 2026-12-06

Not tagged or published to Galaxy; these changes ship in 0.8.0.

### Security

- `grimmory`, `librechat`, `n8n`, `semaphore`: passwords and keys move out of `Environment=` lines in the Quadlet units into root-owned `0600` env files in each role's data dir, loaded with `EnvironmentFile=` (#74). Quadlet copies `Environment=` values into the generated `/run/systemd/generator/*.service`, so these secrets were readable by any local user there and in the `0644` units under `/etc/containers/systemd/`. The env file tasks set `no_log: true` and `diff: false`. The unit tasks keep `diff: false`, so the upgrade run's `--diff` does not print the old values as removed lines. Non-secret settings stay in `Environment=`.
  - `grimmory`: `grimmory-db.env` (`MARIADB_PASSWORD`, `MARIADB_ROOT_PASSWORD`) and `grimmory.env` (`DATABASE_URL`, which embeds the password, and `DATABASE_PASSWORD`).
  - `librechat`: `librechat-vectordb.env` (`POSTGRES_PASSWORD`), `librechat-meilisearch.env` (`MEILI_MASTER_KEY`) and `librechat-rag-api.env` (`POSTGRES_PASSWORD`, `MEILI_MASTER_KEY`, and `RAG_AZURE_OPENAI_API_KEY` or `OPENAI_API_KEY`). The API's existing `librechat.env` is unchanged.
  - `n8n`: `n8n-postgres.env` (`POSTGRES_PASSWORD`) and `n8n.env` (`N8N_ENCRYPTION_KEY`, `DB_POSTGRESDB_PASSWORD`).
  - `semaphore`: `semaphore-postgres.env` (`POSTGRES_PASSWORD`) and `semaphore.env` (`SEMAPHORE_DB_PASS`, `SEMAPHORE_ADMIN_PASSWORD`, `SEMAPHORE_ACCESS_KEY_ENCRYPTION`, `SEMAPHORE_COOKIE_HASH`, `SEMAPHORE_COOKIE_ENCRYPTION`).

  The first run after upgrading writes the env files and rewrites the units, so it restarts the affected services: `librechat`'s four and `n8n`'s two once each. `grimmory` and `semaphore` restart the database once and the app twice, because the app unit has `Requires=` on the database, so systemd restarts it with the database and then its own handler restarts it again. Later runs change nothing. Any local user on these hosts could read the old values, so consider rotating them. The database images read their password variables only when they initialise an empty data directory, so rotating a database password also means changing it inside the database. Do not rotate `n8n_encryption_key` or `semaphore_access_key_encryption` this way: they encrypt stored credentials.

## [0.7.2] - 2026-11-30

### Security

- `traefik`: the Cloudflare DNS token (`CF_DNS_API_TOKEN`) moves out of `traefik.container` into `{{ traefik_data_dir }}/traefik.env` (root:root, 0600), loaded with `EnvironmentFile=` (danmwallace/ansible-collection-docker#80). The old `Environment=` line put it in a 0644 unit file, in the generated `/run/systemd/generator/traefik.service`, and in every `--diff` run that changed the unit. The env file task sets `no_log: true` and `diff: false` and notifies `Restart traefik`. The first run after upgrading rewrites the unit and restarts Traefik once; its diff still shows the old token as a removed line, so run it without `--diff`. **Rotate the Cloudflare token** if it appeared in diff output.
- `grimmory`, `librechat`, `n8n`, `semaphore`: every Quadlet unit template that renders a password, key or token sets `diff: false`, so `--diff` no longer prints those values (danmwallace/ansible-collection-docker#80). The rendered units are unchanged. They still carry the secrets in `Environment=` lines of 0644 files; moving them to env files, as `arcane` and now `traefik` do, is a follow-up.

### Added

- `traefik`: an `upgrade` molecule scenario that runs `traefik.service` under rootful Podman, starting from the 0.7.1 role from Galaxy. Each round counts the container's `start` events and checks that Traefik serves on 443 and runs with the expected image and token: moving the token to `traefik.env` (1 start), a version bump (1), an unchanged re-run (0) and a token rotation (1). The default scenario asserts the unit holds no token and `traefik.env` is root-owned 0600.

## [0.7.1] - 2026-11-26

### Fixed

- `arcane`: a version bump or config change restarts each unit at most once, in dependency order (danmwallace/ansible-collection-docker#77). The three handlers ran Postgres, then Arcane, then the socket proxy. Because `arcane.container` has `Requires=arcane-socket-proxy.service`, the proxy restart restarted Arcane a second time. Postgres also restarted under the running Arcane, and the next start then waited 45–110s for the stale actor-host registration to expire. The handlers are gone. The role now restarts Postgres, waits for `pg_isready` over TCP, then restarts the socket proxy, then Arcane. Arcane's own restart is skipped when the proxy restart has already restarted it, and no unit is restarted right after its start task started it. The rendered units are unchanged.

### Added

- `arcane`: an `upgrade` molecule scenario that runs the three Quadlet units under rootful Podman. It bumps the Arcane version, re-runs unchanged, changes the socket-proxy image, then rewrites every unit. Each round asserts the number of `start` events per container, the start order, and that `/api/health` reports `UP` within 60 seconds.

## [0.7.0] - 2026-11-26

### Changed (breaking)

- `arcane`: move to Arcane 3.x, default `v3.1.1` (#61). 2.x installs must run `v2.17.3` once (collection 0.6.x with `arcane_version: v2.17.3`) before upgrading, and back up first; see the role README.
  - The image is now `ghcr.io/getarcaneapp/manager` (3.x dropped the `arcane` alias), and the Renovate annotation follows it.
  - The Arcane variables carry the `ARCANE_` prefix; 3.x refuses to start with the 2.x names.
  - The role refuses an `arcane_version` older than `v3.0.0`, and an `arcane_encryption_key` shorter than 32 characters (unless `hex:`/`base64:`), which 3.x refuses too.
  - `arcane_jwt_secret` is optional and ignored (`JWT_SECRET` is no longer rendered), and the `POSTGRES_*` variables are no longer passed to the Arcane container. Matches `danmwallace.docker.arcane`.

### Added

- `arcane`: persist `/app/data` (#66). `arcane_app_data_dir` (default `{{ arcane_data_dir }}/data`, `0700`, owned by the new `arcane_puid`/`arcane_pgid`, default `1000`, which also set `PUID`/`PGID`) is bind-mounted at `/app/data:z`, so compose `projects/` and `templates/` survive a restart. Until now `/app/data` was the image's anonymous volume, which Quadlet's `--rm` deleted on every stop. The first run of this version restarts Arcane onto the empty directory; to keep what is there, copy it out first (see the role README).
- `traefik`: `traefik_https_bind_address` (default `0.0.0.0`) sets the host address port 443 is published on (#43). The default keeps the current all-interfaces behaviour. Set a specific host address to narrow exposure. Matches the variable of the same name in `danmwallace.docker.traefik`.

### Security

- `arcane`: the encryption key and the Postgres password move from `Environment=` lines into `arcane.env` and `arcane-postgres.env` under `arcane_data_dir`, `0600 root:root`, read with `EnvironmentFile=` (#66). Quadlet copies `Environment=` values into the generated `/run/systemd/generator/*.service`, which any local user could read.
- `traefik`: `v3.7.13` → `v3.7.19`, picking up the v3.7.14–v3.7.18 fixes for the SNI check bypass and the unauthenticated Compress-middleware memory DoS (#49). Matches `danmwallace.docker.traefik`.

### Changed

- `arcane`: socket-proxy moves from `v0.5.0` to the `3.4` tag pinned by its multi-arch index digest (`arcane_socket_proxy_version: "3.4@sha256:027f9fa5…"`). Upstream publishes no versioned tags after `v0.5.0`; `3.4` is the same proxy config on a newer HAProxy 3.4 base, with the same environment variables and port. Matches `danmwallace.docker.arcane`.
- `librechat`: `librechat_debug_logging` now defaults to `false` (was `true`), so `DEBUG_LOGGING` is off unless an inventory turns it on (#52).
  - Debug logging writes verbose request data (prompts, model responses, request headers that can include tokens) to the container log.
  - A host that relied on the old default must now set `librechat_debug_logging: true` itself.
- `traefik`: replace the ACME `dnsChallenge.delayBeforeCheck`, deprecated since Traefik v3.3, with `dnsChallenge.propagation.delayBeforeChecks`. The value is the same (`0`).
- `n8n`: a comment by `n8n_version` saying a bump changes n8n's MCP tool list, which frmwrk's MCP entry classifies.
- `arcane`: `v2.10.2` → `v2.17.3`, the newest 2.x release (#40). v3.x renames the image and env vars and is handled separately. From v2.17.2 Arcane logs a startup warning that the `ghcr.io/getarcaneapp/arcane` image name is deprecated; this is expected.
- `dashy`: `4.6.0` → `4.9.0` (#44); no config schema changes.
- `grimmory`: `v3.3.3` → `v3.5.0` (#45); the env vars upstream reads (`DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD`, `USER_ID`, `GROUP_ID`) are unchanged.
- `librechat`: API `v0.8.7` → `v0.8.9`, now from `ghcr.io/librechat-ai/librechat` because upstream moved organisations and `ghcr.io/danny-avila/librechat` stopped at `v0.8.8-rc4` (#47); Meilisearch `v1.53.2` → `v1.57.0` (#46); pgvector `0.8.6-pg17` → `0.8.7-pg17` (#48). README notes that a blank `MONGO_AUTO_INDEX`/`MONGO_AUTO_CREATE` means "enabled" from v0.8.8.
- `n8n`: `2.38.4` → `2.48.6` (#42); picks up GHSA-9p7v and GHSA-q8rc. Regenerate the frmwrk MCP tool lists after deploying.
- `semaphore`: `v2.19.12` → `v2.20.23` (#50). Docker Hub publishes no 2.19 tag after v2.19.17, so v2.20.23 is the only image with the GHSA-ffp6 and GHSA-q9cq fixes. It runs DB migrations; dump the Postgres DB first.
- `uptime_kuma`: `2.5.3` → `2.5.12` (#41, #51); patch releases only.

## [0.6.5] - 2026-11-15

### Removed

- `librechat`: the `UID`/`GID` lines in `librechat.env`, and their `librechat_uid`/`librechat_gid` defaults (`0`).
  - Only Docker Compose's `user:` reads those variables. The Quadlet has no `User=`, so LibreChat always ran as the image's `node` user, as shown on ai01 with `podman top`.
  - `UID=0` did nothing except look like a root container (ansible-homelab-cfg #50).
  - Setting the old variables is harmless; nothing reads them.

## [0.6.4] - 2026-09-14

### Fixed

- `semaphore`: the Postgres container now bind-mounts `semaphore_data_dir/postgres` onto
  `PGDATA` (`/var/lib/postgresql/data`) instead of its parent `/var/lib/postgresql`. With the
  parent mounted, the image's `VOLUME /var/lib/postgresql/data` became an anonymous volume, so
  the database never reached the host directory and was deleted whenever Quadlet's `--rm`
  removed the container. 0.6.2 then made this fatal: its `0700` on the host directory denied
  the `postgres` user traversal to its data, and on util01 Postgres crashed at the next
  checkpoint (`could not open file ".../global/pg_control": Permission denied`) and its
  anonymous volume was deleted.

  **Upgrading a running deployment:** the data lives in the container's anonymous volume, so
  take a `pg_dumpall` first. Then stop both units, remove the empty `data/` mountpoint left
  inside `semaphore_data_dir/postgres` (initdb needs an empty `PGDATA`), apply the role, and
  load the dump before Semaphore starts using the database.

## [0.6.3] - 2026-09-12

### Changed

- `grimmory`: the MariaDB data directory's ownership is no longer managed by default.
  0.6.2 forced it to `grimmory_db_uid` (999), which only stays idempotent while the
  mariadb image keeps that uid. `grimmory_db_uid` is now optional with no default; unset,
  the mariadb entrypoint owns `db/` as it already does on every start. Hosts deployed with
  0.6.2 need no action.

## [0.6.2] - 2026-09-12

### Fixed

- `arcane`, `n8n`, `semaphore`, `librechat`: Postgres data directories (`postgres/`, and
  `vectordb/` for LibreChat) are now created `0700`. The official `postgres` image entrypoint
  runs `chmod 00700 "$PGDATA"` on every start, so the role's `0755` and the container undid
  each other and every play run reported a change. Parent and sibling directories stay `0755`;
  these tasks never set `owner`, so the uid 999 `initdb` assigns is left alone
- `grimmory`: the MariaDB data directory (`db/`) is owned by the new `grimmory_db_uid`
  (default `999`, the image's `mysql` user) instead of `root`. The mariadb entrypoint chowns
  the data directory to `mysql` on every start, so the role flipped it back on every run
- `semaphore`: the unit rendered `SEMAPHORE_PLAYBOOK_PATH`, which Semaphore never reads. The
  real key is `SEMAPHORE_TMP_PATH` (`tmp_path` in `util/config.go`, default `/tmp/semaphore`)
- `grimmory`: the unit passed `DB_USER`, `DB_PASSWORD`, `APP_USER_ID`, `APP_GROUP_ID` — those
  are the host-side `.env` names from upstream's compose example. The container reads
  `DATABASE_USERNAME`, `DATABASE_PASSWORD` (`backend/src/main/resources/application.yaml`)
  and `USER_ID`, `GROUP_ID` (`packaging/docker/entrypoint.sh`) at v3.3.3; the wrong names are
  gone and the right ones rendered. Credentials only worked before because `DATABASE_URL`
  embeds them (unchanged); `grimmory_app_uid`/`grimmory_app_gid` now actually reach the
  container instead of silently falling back to 1000

### Added

- `grimmory`: `grimmory_db_uid` (default `999`)
- `semaphore`: `semaphore_tmp_path` (default `/tmp/semaphore`), rendered as
  `SEMAPHORE_TMP_PATH`
- Molecule: `arcane`, `n8n`, `semaphore` assert the Postgres directory mode; `grimmory` asserts
  the `db/` owner and the container env names; `semaphore` asserts the tmp-path env name

### Deprecated

- `semaphore`: `semaphore_playbook_path` — still honoured when set (it wins over
  `semaphore_tmp_path`), but it is no longer in `defaults/main.yml`; switch to
  `semaphore_tmp_path`

## [0.6.1] - 2026-09-09

### Fixed

- `arcane`: the socket proxy could not reach the Podman socket — SELinux denies `container_t`
  `connectto` on the `container_runtime_t` socket, so every Arcane API call got a 503. The
  proxy unit now sets `SecurityLabelDisable=true`, the same setting the `traefik` unit
  already relies on; Arcane itself stays confined and the HAProxy allowlist is unchanged
- `librechat`: the RAG API unit received no embeddings configuration, so with any provider
  other than OpenAI-with-env-key it crash-looped on "Missing credentials". The unit now
  renders `EMBEDDINGS_PROVIDER`, `EMBEDDINGS_MODEL`, `RAG_USE_FULL_CONTEXT`, the
  `RAG_AZURE_OPENAI_*` trio when the provider is `azure`, and `OPENAI_API_KEY` when it is
  `openai` — all from the existing `librechat_*` variables

## [0.6.0] - 2026-09-08

### Security

- `arcane`: replace the raw read-write Podman socket mount with a
  `tecnativa/docker-socket-proxy` sidecar (`arcane-socket-proxy`) on an internal
  `arcane-socket` Quadlet network. Arcane now reaches the API via
  `DOCKER_HOST=tcp://arcane-socket-proxy:2375`; the socket is mounted `ro,z` into the proxy
  only, with build/auth/secrets/swarm/exec endpoints denied (#28, supersedes #24)

### Added

- `arcane`: `arcane_socket_proxy_version` (default `v0.5.0`)
- `librechat`: `librechat_meilisearch_upgrade_db` (default `true`) renders
  `MEILI_UPGRADE_DB=true` so Meilisearch minor bumps upgrade the index in place
  (requires data written by v1.12 or newer)
- CI: `argument_specs drift check` job (`.github/scripts/check_argument_specs.py`) fails
  when a `meta/argument_specs.yml` default differs from `defaults/main.yml`
- `dashy`: declare `dashy_arcane_ai01_hostname`, `dashy_uptime_kuma_hostname`,
  `dashy_hermes_dash_ai01_hostname`, `dashy_hermes_dash_aimaster_hostname` in
  `argument_specs` (the template already required them)

### Changed

- `arcane`: `v2.3.1` → `v2.10.2`; Postgres `17.10-alpine` → `17.11-alpine`
- `dashy`: `4.3.12` → `4.6.0` (4.5+ requires unique section names; template verified)
- `grimmory`: `v3.2.4` → `v3.3.3`; MariaDB `11.8.8` → `11.8.9`
- `librechat`: Meilisearch `v1.48.3` → `v1.53.2`
- `n8n`: `2.28.5` → `2.38.4`; Postgres sidecar pinned `17-alpine` → `17.11-alpine`
- `semaphore`: `v2.18.14` → `v2.19.12`; Postgres `17.10-alpine` → `17.11-alpine`
- `traefik`: `v3.7.6` → `v3.7.13`
- `uptime_kuma`: `1.23.16` → `2.5.3` (**major**: one-way in-place SQLite migration on first
  start; back up the data dir first — see the role README)
- `argument_specs` defaults resynced with `defaults/main.yml` in `grimmory`, `librechat`,
  `traefik` (they still advertised `latest`, `v1.7.3`, `ankane/pgvector:latest`, `v3.6.2`)
- READMEs regenerated for `arcane`, `dashy`, `grimmory`, `librechat`, `n8n`, `semaphore`,
  `traefik`, `uptime_kuma`, with upgrade notes for Postgres majors, Meilisearch and
  Uptime Kuma 2.x

### Fixed

- `grimmory`: MariaDB health check used `mysqladmin`, which 11.x images no longer ship, so the
  container was permanently `unhealthy`; now `healthcheck.sh --connect --innodb_initialized`
- Molecule scenarios for `dashy`, `librechat`, `semaphore` supply the secrets the 0.5.0
  preflight asserts require; stale `:latest` assertions replaced with the pinned tags

## [0.5.0] - 2026-09-03

### Changed

- `uptime_kuma`: pin image from floating `:1` to `1.23.16` (#11)
- `n8n`: move Postgres sidecar from `15.18` to `17-alpine` (#18)
- `librechat`: pgvector `0.8.4-pg17` → `0.8.6-pg17` (#26); RAG API `v0.8.0` → `v0.9.0` (#25)
- `arcane`, `semaphore`: correct `argument_specs` image defaults from `latest` to the pinned
  tags (`v2.3.1`, `v2.18.14`) and mark secret options `no_log: true` (#16, #19)

### Added

- `arcane`, `n8n`, `semaphore`: preflight `assert` that required secrets are non-empty, so an
  unset vault variable fails fast instead of deploying with an empty credential (#20, #21, #23)
- `semaphore`: `semaphore_cookie_hash` and `semaphore_cookie_encryption` variables rendered as
  `SEMAPHORE_COOKIE_HASH` / `SEMAPHORE_COOKIE_ENCRYPTION` (#23)

### Security

- `grimmory`: MariaDB `HealthCmd` no longer embeds the root password on the command line (#27)
- `arcane`: document the raw Podman socket mount as a known risk pending a socket-proxy
  sidecar (#24; superseded by the 0.6.0 socket proxy)

## [0.4.4] - 2026-07-10

### Fixed

- `dashy`: add `statusCheckUrl` pointing to `/auth/password-login` for Hermes Dashboard (ai01)
  and Hermes Dashboard (ai-master) — hermes redirects unauthenticated root requests to an OAuth
  path that returns 500 with BasicAuth; the password-login endpoint returns 200

## [0.4.3] - 2026-07-02

### Fixed

- `grimmory`: mount books volume to `/books` (correct container path) instead of `/app/books`
- `grimmory`: use local persistent directory (`{{ grimmory_data_dir }}/books`) for book storage so uploads survive container restarts
- `grimmory`: set `owner/group` to `grimmory_app_uid` on `books`, `data`, and `bookdrop` directories so the container user can write to them

## [0.4.2] - 2026-07-02

### Changed

- `traefik`: update default image tag from `v3.6.2` to `v3.7.6`
- `arcane`: pin image from `latest` to `v2.3.1`; pin Postgres from `17-alpine` to `17.10-alpine`
- `semaphore`: pin image from `latest` to `v2.18.14`; pin Postgres from `17-alpine` to `17.10-alpine`
- `dashy`: update image from `3.1.0` to `4.3.12` (major version — verify dashboard after deploy);
  add `dashy_version` variable; declare `dashy_version` and `dashy_image` in `argument_specs`
- `it_tools`: add `it_tools_version` variable; pin image from `latest` to `2024.10.22-7ca5933`;
  declare `it_tools_version` in `argument_specs`
- `grimmory`: pin image from `latest` to `v3.2.4`; pin MariaDB from `11` to `11.8.8`
- `n8n`: add `n8n_version` variable; pin image from `latest` to `2.28.5`; pin Postgres from `15`
  to `15.18`; declare `n8n_version` in `argument_specs`
- `librechat`: update API image to `v0.8.7`, Meilisearch to `v1.48.3` (index migration note
  added), RAG API to `v0.8.0`, pgvector to `0.8.4-pg17`

## [0.4.1] - 2026-07-01

### Fixed

- `uptime_kuma`: add `:z` SELinux relabeling to the data volume mount so the
  container's entrypoint can `chown` the directory on Fedora hosts with SELinux
  enforcing.
- `uptime_kuma`: pre-create data directory with owner UID 1000 (`node` user) so
  the container starts cleanly on first deploy without a manual `chcon`.

## [0.4.0] - 2026-07-01

### Added

- `uptime_kuma` role — deploys Uptime Kuma self-hosted monitoring dashboard as a rootful Podman
  Quadlet unit; mounts a persistent data volume; routes traffic via Traefik container labels on
  `proxy_network.network`.
  
## [0.3.1] - 2026-06-24

### Fixed

- `grimmory`: install `nfs-utils` before attempting the NFS mount (fixes
  "mount program didn't pass remote address" on hosts without nfs-utils).
- `grimmory`: embed `user` and `password` as JDBC URL query parameters in
  `DATABASE_URL` so Spring Boot picks up the application credentials rather
  than defaulting to `root`.

## [0.3.0] - 2026-06-24

### Added

- `grimmory` role — deploys Grimmory eBook library and MariaDB 11 as rootful Podman
  Quadlet units; mounts an NFS share for the books volume; routes traffic via Traefik
  container labels on `proxy_network.network`.

## [0.2.0] - 2026-06-21

### Added

- `dashy` role — deploys Dashy homelab dashboard as a Podman Quadlet unit with a
  fully rendered `dashy-config.yml` template; supports configurable sections,
  status checks, and `statusCheckUrl` overrides per item.
- `librechat`: `librechat_hermes_personal_model` and `librechat_hermes_infra_model`
  variables for the model name reported to LibreChat (defaults to `hermes-agent`).
- `librechat`: Hermes custom endpoint support with `librechat_hermes_personal_enabled`
  and `librechat_hermes_infra_enabled` toggles, URLs, and API key variables.

### Changed

- `traefik`: file provider switched from a single `dynamic_conf.yml` to a
  `conf.d/` directory (`watch: true`), allowing other roles to drop their own
  route files without touching the traefik role.

## [0.1.0] - 2026-06-14

### Added

- Initial release of `danmwallace.podman`.
- `common` role — Fedora base configuration for Podman hosts (packages, firewalld, SELinux,
  users, qemu-guest-agent, cockpit, Quadlet directory).
- `traefik` role — Traefik reverse proxy deployed as a Podman Quadlet unit.
- `arcane` role — Arcane service deployed as Podman Quadlet units.
- `it_tools` role — it-tools deployed as a Podman Quadlet unit.
- `librechat` role — LibreChat and its dependency stack (Meilisearch, vectordb, RAG API)
  as Podman Quadlet units.
- `n8n` role — n8n and its Postgres database as Podman Quadlet units.
- `semaphore` role — Semaphore UI and its Postgres database as Podman Quadlet units.
- Molecule scenarios for every role (`default` Ubuntu smoke-test + `fedora` primary for `common`).
