# danmwallace.podman.traefik

Deploys [Traefik](https://traefik.io/) v3 as a rootful Podman Quadlet container unit on
Fedora Server, running `docker.io/library/traefik:{{ traefik_version }}` (default
`v3.7.19`). Traefik publishes port 443 on the host and redirects `:80 → :443` inside the
container; TLS certificates come from Let's Encrypt via the Cloudflare DNS-01 ACME
challenge and are stored in `{{ traefik_data_dir }}/letsencrypt/acme.json`.

The role creates a `proxy_network` Quadlet network unit at
`/etc/containers/systemd/proxy_network.network`. Other Podman services that need to be
proxied attach to this network (systemd names it `systemd-proxy_network`) and are
discovered through Traefik's Docker provider. Traefik does not mount the Podman socket:
the provider reads a filtered, read-only copy of the Docker-compatible API from
`traefik-socket-proxy`, a [Tecnativa docker-socket-proxy](https://github.com/Tecnativa/docker-socket-proxy)
container on the internal-only `traefik-socket` network (see
[Podman socket proxy](#podman-socket-proxy)).
Static configuration is rendered to `{{ traefik_data_dir }}/traefik.yml` and dynamic
configuration (middlewares, server transports, TLS options) to
`{{ traefik_data_dir }}/conf.d/dynamic_conf.yml`, which the file provider watches with
live reload.

## Requirements

- Ansible >= 2.16
- Fedora Server with Podman and the systemd Quadlet generator (`podman >= 5.3`, for `AddHost=`), with
  the rootful Podman socket available at `/run/podman/podman.sock`
- The `containers.podman >= 1.11.0`, `ansible.posix >= 1.5.0`, and
  `community.general >= 8.0.0` collections (declared as collection-level dependencies
  of `danmwallace.podman`)
- A Cloudflare account and a DNS API token with `Zone.DNS` write on the target zone

## Role Variables

| Variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `traefik_version` | str | no | `v3.7.19` | Traefik image tag pulled from `docker.io/library/traefik`. |
| `traefik_hostname` | str | yes | — | Hostname for the Traefik dashboard (e.g. `traefik.example.com`). Only routed when `traefik_dashboard_via_hostname` is `true`. |
| `traefik_dashboard_local_port` | bool | no | `true` | Serve the dashboard and read-only API on the host's `127.0.0.1:8081`. No login unless `traefik_dashboard_basic_auth_users` is set. `false` removes the port and its entrypoint. See [Dashboard](#dashboard). |
| `traefik_dashboard_via_hostname` | bool | no | `false` | Route `traefik_hostname` on 443 to the dashboard and read-only API (`api@internal`). See [Dashboard](#dashboard). |
| `traefik_dashboard_ip_allowlist` | list | no | `[]` | Client addresses or CIDRs allowed to open the dashboard on 443; others get `403`. Empty adds no allowlist. Does not apply to the local port. |
| `traefik_dashboard_basic_auth_users` | list | no | `[]` | htpasswd lines (`user:hash`) allowed to log in to the dashboard, on 443 and on the local port. Empty adds no login. **Supply from vault.** |
| `traefik_data_dir` | str | no | `/opt/podman/traefik` | Host directory for Traefik config files and Let's Encrypt data. |
| `traefik_cloudflare_email` | str | yes | — | Cloudflare account email for the ACME DNS challenge (`CF_API_EMAIL` and the ACME account email). |
| `traefik_cloudflare_api_token` | str | yes | — | Cloudflare DNS API token (`CF_DNS_API_TOKEN`, needs `Zone.DNS` write). **Supply from vault.** Rendered only into `{{ traefik_data_dir }}/traefik.env` (root, 0600). |
| `traefik_https_bind_address` | str | no | `0.0.0.0` | Host address port 443 is published on. `0.0.0.0` (all interfaces) is for a public ingress; set a specific host address to narrow exposure. |
| `traefik_http_redirect` | bool | no | `false` | Also publish port 80 on `traefik_https_bind_address`. The `web` entrypoint answers every request there with a permanent redirect to HTTPS, so `http://` links and browsers that try HTTP first reach the site. See [Published ports](#published-ports). |
| `traefik_extra_networks` | list | no | `[]` | Further Quadlet `.network` files Traefik joins, to reach a container kept off `proxy_network` (e.g. `hermes.network` for a fenced agent). Each must exist before Traefik's unit names it, or the Quadlet generator fails and Traefik doesn't start, so run the role that creates it first (and, to undo, remove it from this list before removing the network). Give such a network a higher route metric than `proxy_network` so Traefik's own traffic keeps leaving through `proxy_network`. |
| `traefik_socket_proxy_version` | str | no | `3.4@sha256:0467aabf…` | Image reference after `ghcr.io/tecnativa/docker-socket-proxy:` for the read-only socket proxy. A tag, or a tag plus its digest. The default pins the floating `3.4` tag to its multi-arch index digest, the same pin as `arcane_socket_proxy_version`; Renovate bumps the digest. |

## Dependencies

None declared in `meta/main.yml`. Downstream roles that expose services through Traefik
must attach their containers to the `proxy_network` network created by this role and
set `traefik.*` labels on their Quadlet units.

## Example Playbook

```yaml
- hosts: fedora_servers
  become: true
  roles:
    - role: danmwallace.podman.traefik
      vars:
        traefik_hostname: traefik.example.com
        traefik_cloudflare_email: ops@example.com
        traefik_cloudflare_api_token: "{{ vault_traefik_cloudflare_api_token }}"
```

## What the Role Does

1. Creates `{{ traefik_data_dir }}`, `{{ traefik_data_dir }}/letsencrypt`, and
   `{{ traefik_data_dir }}/conf.d` with mode `0755`.
2. Touches `{{ traefik_data_dir }}/letsencrypt/acme.json` with mode `0600`, preserving
   timestamps if the file already exists (so re-runs are idempotent).
3. Renders the static configuration from `traefik.yml.j2` to
   `{{ traefik_data_dir }}/traefik.yml` (mode `0600`). Notifies `Restart traefik` on
   change.
4. Renders `{{ traefik_data_dir }}/traefik.env` (root:root, mode `0600`) with
   `CF_DNS_API_TOKEN`. The task sets `no_log: true` and `diff: false`, so the token
   never reaches Ansible output. Notifies `Restart traefik` on change.
5. Writes `/etc/containers/systemd/proxy_network.network`, a minimal Quadlet network unit
   labelled `managed_by=ansible` (mode `0644`).
6. Writes `/etc/containers/systemd/traefik-socket.network`, an `Internal=true` Quadlet
   network unit shared only by Traefik and its socket proxy.
7. Renders `/etc/containers/systemd/traefik-socket-proxy.container` from
   `traefik-socket-proxy.container.j2` (mode `0644`): the proxy image pin, the
   Podman socket mount, `SecurityLabelDisable=true`, and the API allowlist.
8. Starts `proxy_network-network.service` so the network exists, and reads its gateway
   with `podman network inspect`.
9. Renders the dynamic configuration from `dynamic_conf.yml.j2` to
   `{{ traefik_data_dir }}/conf.d/dynamic_conf.yml` (mode `0600`). Notifies
   `Restart traefik` on change.
10. Renders `/etc/containers/systemd/traefik.container` from `traefik.container.j2`
    (mode `0644`): the image pin, published ports, config mounts, the `proxy_network`
    and `traefik-socket` networks, `Requires=`/`After=traefik-socket-proxy.service`,
    `AddHost=` entries for the host (see "Reaching services on the host"),
    `CF_API_EMAIL` plus `EnvironmentFile=` for the token, and, when
    `traefik_dashboard_via_hostname` is `true`, the dashboard router labels.
11. Enables and starts `traefik-socket-proxy.service` (with `daemon_reload: true`),
    then `traefik.service`.
12. Restarts each unit whose files changed, at most once per run and in dependency
    order: the proxy if its unit changed, then Traefik if its static config, dynamic
    config, environment file or unit changed. Because `traefik.container` has
    `Requires=traefik-socket-proxy.service`, a proxy restart restarts Traefik too, so
    Traefik's own restart is skipped then. A unit the start task just started is not
    restarted again.

The `Restart traefik` handler is kept for plays that notify it, but the role itself no
longer notifies it.

## Notes

### Cloudflare token

Up to 0.7.1 the token was an `Environment=` line in the world-readable
`traefik.container`, so `--diff` printed it and any local user could read it there and in
the generated `/run/systemd/generator/traefik.service` (#80 in
danmwallace/ansible-collection-docker). From 0.7.2 it lives only in `traefik.env`. The
first run after upgrading rewrites the unit and restarts Traefik once. That run's diff of
`traefik.container` still shows the old token as a removed line, so run it without
`--diff`, and rotate the token if it ever appeared in diff output.

### Published ports

| Host bind | Container port | Purpose |
| --- | --- | --- |
| `{{ traefik_https_bind_address }}:443` (default `0.0.0.0:443`) | 443 | `websecure` entrypoint (HTTPS) |
| `{{ traefik_https_bind_address }}:80` (only when `traefik_http_redirect` is `true`) | 80 | `web` entrypoint: permanent redirect to HTTPS |
| `127.0.0.1:8081` | 8081 | `traefik` entrypoint: dashboard and API, loopback only (dropped when `traefik_dashboard_local_port` is `false`) |

By default port 80 is not published on the host, so the `web` entrypoint's permanent
redirect to `websecure` only applies to traffic that reaches the container, and
`http://` requests are refused. Set `traefik_http_redirect: true` to publish it, unless
HTTP is already redirected upstream.

`traefik_https_bind_address` defaults to `0.0.0.0`, which publishes 443 on every
interface: the LAN address, Podman bridges, and any VPN or NIC added later. Keep that
only where all-interface exposure is intended (a public ingress). Otherwise set it to
a specific host address. Gotchas:

- The address must exist on the host when the unit starts, or the container fails to
  start. A DHCP address that changes breaks it.
- Nothing on the host reaches Traefik at `127.0.0.1:443` once 443 is bound to another
  address, so check local health checks and scripts that use `localhost:443`.
- An IPv6 address needs brackets, e.g. `"[2001:db8::10]"`, because the value goes
  straight into `PublishPort=<address>:443:443`.
- Changing it rewrites the Quadlet unit, so the handler reloads systemd and restarts
  Traefik, which briefly interrupts HTTPS for every routed service.

### Reaching services on the host

File-provider routes can use `http://host.containers.internal:<port>` for services that
run on the host itself. Traefik is on two networks, and Podman may resolve that name to
either gateway, but firewalld only trusts `proxy_network` (netavark leaves
`Internal=true` networks out of the trusted zone). The unit therefore sets
`AddHost=host.containers.internal:<proxy_network gateway>`, and the same for
`host.docker.internal`. Gotchas:

- The service must listen on an address the bridge can reach (e.g. `0.0.0.0`), not
  `127.0.0.1`.
- The gateway is read when the role runs. If `systemd-proxy_network` is ever removed and
  recreated with another subnet, re-run the role; until then those routes return 502.

### Dashboard

The dashboard and its API are read-only, but they list every router, backend URL and
middleware. By default they are served only on the host's own `127.0.0.1:8081`
(`traefik_dashboard_local_port`). From a workstation, open a tunnel and browse to
<http://127.0.0.1:8081/dashboard/>:

```bash
ssh -L 8081:127.0.0.1:8081 <host>
```

Up to 0.9.0 the port was published but nothing listened on it, and the dashboard was
routed on 443 without a login instead (#116). That route is now off by default. To turn it
on, protected by an allowlist, a login, or both (a client must then pass both):

```yaml
traefik_dashboard_via_hostname: true
traefik_dashboard_ip_allowlist:
  - 192.0.2.0/24
traefik_dashboard_basic_auth_users:
  - "{{ vault_traefik_dashboard_user }}"  # from: htpasswd -nB <user>
```

The role then routes `Host(traefik_hostname)` on `websecure` to `api@internal` and
attaches `dashboard-ip-allowlist@file` and `dashboard-basic-auth@file`, each only if its
list is set. The variables have the same names and defaults in `danmwallace.docker.traefik`.
Gotchas:

- **Other containers are refused on the local port.** Traefik has to listen on its
  container address for the port to be published, so an allowlist
  (`dashboard-local-allowlist`) admits only `proxy_network`'s gateway, the address
  Podman's rootful bridge gives the host's own requests. Containers on Traefik's networks
  get `403`. If `systemd-proxy_network` is recreated with another subnet, re-run the role;
  until then the host gets `403` too.
- **The local port only answers to `127.0.0.1` and `localhost`.** Any other `Host` gets
  `404`, which stops DNS rebinding from a browser. `traefik_dashboard_ip_allowlist` does
  not apply there.
- **No protection is enforced on 443.** With the route on and both lists empty, the dashboard is
  open to anyone who can reach 443, as it was before.
- **The allowlist sees the connecting address.** Behind another proxy or a tunnel that is
  the proxy's address, not the client's. Check the client address in Traefik's access log
  (`podman logs traefik`) before relying on it.

### Static configuration

The Docker provider uses `exposedByDefault: false` (services opt in with
`traefik.enable=true`) and `network: systemd-proxy_network`. The `cloudflare` ACME
resolver uses the DNS-01 challenge with `propagation.delayBeforeChecks: 0` and resolvers
`1.1.1.1:53` / `1.0.0.1:53`. Logging is `INFO`, access logging is enabled, and version
checks and anonymous usage reporting are disabled.

### Dynamic configuration

`dynamic_conf.yml.j2` ships a `secure-headers`
middleware (HSTS with preload, `X-Frame-Options: SAMEORIGIN`, `nosniff`,
`referrerPolicy: same-origin`, `X-Forwarded-Proto: https`), a `compression` middleware,
a `rate-limit` middleware (average 100, burst 50), and a default TLS options block
enforcing TLS 1.2+ with three explicit ECDHE cipher suites. It also defines a
`unifi-insecure-transport` server transport with `insecureSkipVerify: true`, intended
only for backends with self-signed certificates (the UniFi controller on 8443); do not
reference it from other services. The dashboard's local router and middlewares are added when they are set
(see [Dashboard](#dashboard)); the task sets `diff: false` because the file can then hold
password hashes.

### Podman socket proxy

Up to 0.7.3 the Traefik container mounted `/run/podman/podman.sock` itself and ran with
`SecurityLabelDisable=true` (#90). `:ro` on a bind-mounted UNIX socket does not limit
the API, so anything that could run code in Traefik, the component that faces
untrusted traffic, could create a privileged container and had root on the host.

Now only `traefik-socket-proxy` touches the socket:

```
     LAN / internet
           | :443
+----------v---------+                          +------------------------+
| traefik            |  traefik-socket network  | traefik-socket-proxy   |
| container_t        |--(Internal=true)-------->| spc_t, HAProxy ACL:    |
| no socket mount    |  tcp://...:2375          | GET containers, events,|
+----------+---------+                          | _ping, version only    |
           | proxy_network                      +-----------+------------+
           v                                                | bind mount
     backend containers                           /run/podman/podman.sock
```

- **Allowlist.** `CONTAINERS`, `EVENTS`, `PING` and `VERSION` are `1`; everything else,
  including `POST`, is `0`. With `POST=0` the proxy refuses every method but `GET` and
  `HEAD`, so nothing can create, start, exec into or delete containers through it.
  That is exactly what Traefik v3's Docker provider calls: `/_ping` (API negotiation),
  `/version`, `/events`, `/containers/json` and `/containers/{id}/json`. Container
  network details come from the inspect call, so `NETWORKS` is not needed. `SERVICES`
  and `TASKS` belong to the Swarm provider, which Podman does not support.
- **Network.** `traefik-socket` is `Internal=true` and port 2375 is not published, so
  only containers on that network (Traefik and the proxy) can reach the proxy. Do not
  attach other containers to it. Traefik reaches it by name, `tcp://traefik-socket-proxy:2375`.
- **SELinux.** Traefik runs confined again (`container_t`). The proxy keeps
  `SecurityLabelDisable=true` because SELinux denies `container_t` `connectto` on the
  socket, which is labelled `container_runtime_t`. This is the same trade-off
  `arcane-socket-proxy` makes: only the small HAProxy container is unconfined, and only
  Traefik can talk to it.

Gotchas:

- **Residual exposure.** The proxy filters by endpoint, not by field. A compromised
  Traefik can still read every container's metadata through `GET /containers/...`,
  including environment variables (values loaded with `EnvironmentFile=`, such as other
  roles' database passwords), and `GET` endpoints such as logs or `export` under
  `/containers`. That is far less than root on the host, but it is not nothing. Removing
  it means dropping the Docker provider for file-provider routes rendered by Ansible.
- **A proxy restart restarts Traefik.** `Requires=` propagates restarts, so a
  `traefik_socket_proxy_version` bump interrupts HTTPS briefly, as a Traefik restart
  does. The role then skips Traefik's own restart, so it never restarts twice in a run.
- **Two copies of the proxy pin.** `traefik_socket_proxy_version` and
  `arcane_socket_proxy_version` carry the same Renovate annotation, so their bumps land
  in the per-role PRs for `traefik` and `arcane`.
- **Debugging discovery.** If routers from container labels disappear, check
  `journalctl -u traefik-socket-proxy` (HAProxy logs each request with its status; a
  `403` means Traefik asked for an endpoint the allowlist refuses) and
  `podman logs traefik | grep -i provider`.

### Molecule

- `default` renders the files only. Tasks tagged `molecule-notest` (the start and
  restart tasks and the handler) are skipped there because Quadlet units are not
  generated in the test container. Its verify asserts that `traefik.container` has no
  socket mount and no `SecurityLabelDisable`, that the proxy unit enables exactly
  `CONTAINERS`, `EVENTS`, `PING` and `VERSION` with `POST=0` and publishes nothing, and
  that `traefik-socket.network` is internal.
- `upgrade` starts from the released 0.7.1 role and runs both units under rootful
  Podman inside the instance. Each round counts the `start` events per container,
  waits for Traefik to serve on 443 and to report its label-defined `traefik@docker`
  router (proof that discovery works through the proxy), and checks that the running
  Traefik has no socket mount and no `label=disable`. A final check runs requests from
  inside Traefik: listing containers through the proxy works, while `POST` create,
  `/info`, `/images` and `/networks` get `403`, and external DNS still resolves. Last, it
  requests the API with the login required (`401`, then `200` with the password), from a
  client off the allowlist (`403`), and with the route off (`404`). It also checks that
  `127.0.0.1:8081` serves the dashboard when enabled, asks for the login when users are
  set, rejects other host names and other containers (`403`), and that no other host
  address answers, with Traefik on an extra network as well.
- `check` runs the role with `--check` on a fresh host (rootful Podman, real systemd,
  nothing deployed) and asserts that it passes and leaves no files or units behind.
  `--check` never writes Quadlet files, so systemd has no unit to start. In check mode
  only, the start tasks report a missing unit as "would start" instead of failing.

## License

MIT
