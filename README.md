<p align="center">
  <img src="assets/rginx-logo.png" width="112" height="112" alt="rginx logo: two routes merging into one, ending at a dot">
</p>

# rginx

**rginx** is a reverse proxy in the spirit of nginx, written in Rust and
organised like a proxy manager: you configure **sites**, each one some domain
names, the backend targets they forward to, and everything that applies to
that traffic (certificate, firewall, access list, cache, limits). One YAML
file configures it. It comes with a built-in web admin console, a web
application firewall, access lists, an asset cache, PEM and PFX certificates
or automatic Let's Encrypt ones, and Prometheus / OpenTelemetry
observability.

This repository publishes the **prebuilt binaries**. The source code is
private. The current release is **v2.0.1**; release numbers follow semantic
versioning. 2.0 replaced the 1.x `servers` / `upstreams` / `locations` config
with sites: a 1.x config is refused until you convert it with
`rginx migrate` (see [Upgrading from 1.x](#upgrading-from-1x)).

![The traffic map in the admin console: live request origins drawn as arcs to the server, with blocked attacks in red](screenshots/traffic-map.gif)

*The traffic map: every request draws an arc from where it came from to the
server. Attacks that Protection blocked show in red.*

> **Naming:** releases up to v0.6.0 shipped as `rngix`. From v0.7.0 the
> binary, config and archives are named `rginx`; an existing `rngix.yaml`
> keeps working, and the systemd example below now uses rginx names.

- [Download](#download)
- [Quick start](#quick-start)
- [Upgrading from 1.x](#upgrading-from-1x)
- [Features](#features)
- [Screenshots](#screenshots)
- [How to use](#how-to-use)
  - [Configuration basics](#configuration-basics)
  - [Sites and load balancing](#sites-and-load-balancing)
  - [Paths](#paths)
  - [Listeners, HTTP/2 and HTTP/3](#listeners-http2-and-http3)
  - [Certificates: PEM and PFX](#certificates-pem-and-pfx)
  - [HTTPS redirect](#https-redirect)
  - [Automatic certificates (Let's Encrypt)](#automatic-certificates-lets-encrypt)
  - [Target protocols: HTTPS, h2c and gRPC](#target-protocols-https-h2c-and-grpc)
  - [WebSockets](#websockets)
  - [Defaults and inheritance](#defaults-and-inheritance)
  - [Rate limiting](#rate-limiting)
  - [Concurrency limiting](#concurrency-limiting)
  - [Protection (WAF)](#protection-waf)
  - [Access lists](#access-lists)
  - [Asset cache](#asset-cache)
  - [Running behind another proxy or CDN](#running-behind-another-proxy-or-cdn)
  - [Logs](#logs)
  - [Admin console](#admin-console)
  - [Admin console behind a reverse proxy](#admin-console-behind-a-reverse-proxy)
  - [Traffic map](#traffic-map)
  - [Update check](#update-check)
  - [Prometheus metrics](#prometheus-metrics)
  - [OpenTelemetry](#opentelemetry)
  - [Reloading without downtime](#reloading-without-downtime)
  - [Running as a service (Linux)](#running-as-a-service-linux)

## Download

Get the latest build from the
[Releases page](https://github.com/rginx-io/releases/releases/latest):

| Platform | File |
|---|---|
| Linux x86_64 | `rginx-linux-v2.0.1-x86_64.tar.gz` |
| Windows x86_64 | `rginx-windows-v2.0.1-x86_64.zip` |

Each archive holds the binary, a commented example config
(`rginx.example.yaml`) and the full reference manual (`README.md`). Every
archive has a `.sha256` file next to it. Check it before you run the binary:

```bash
# Linux
sha256sum -c rginx-linux-v2.0.1-x86_64.tar.gz.sha256
```

```powershell
# Windows: compare with the hash in the .sha256 file
(Get-FileHash .\rginx-windows-v2.0.1-x86_64.zip -Algorithm SHA256).Hash.ToLower()
```

## Quick start

**Linux**

```bash
tar xzf rginx-linux-v2.0.1-x86_64.tar.gz
cd rginx-linux-v2.0.1-x86_64
./rginx check-config -c rginx.example.yaml   # validate, like nginx -t
./rginx run -c rginx.example.yaml            # run in the foreground
```

**Windows (PowerShell)**

```powershell
Expand-Archive .\rginx-windows-v2.0.1-x86_64.zip -DestinationPath .
cd .\rginx-windows-v2.0.1-x86_64
.\rginx.exe check-config -c rginx.example.yaml
.\rginx.exe run -c rginx.example.yaml
```

Then, from another terminal:

```bash
curl http://127.0.0.1:8080/    # -> 502 until a backend runs on port 9001 or 9002
```

The example config listens on `127.0.0.1:8080` and defines one site, `app`.
It is the default site, so it answers every host name, and it proxies to two
targets on ports 9001 and 9002, with a tighter rate limit and read timeout on
`/api`. Until something listens on those ports, requests return `502`.

Copy it to `rginx.yaml`, edit it, and run `rginx run`. Without `-c`, the
binary looks for `rginx.yaml` in the current directory.

### CLI

| Command | What it does |
|---|---|
| `rginx run -c <config>` | Run the server in the foreground |
| `rginx check-config -c <config>` | Validate the config and exit without binding any ports |
| `rginx reload -c <config>` | Tell the running instance that uses that config file to reload it, without downtime |
| `rginx migrate -c <old> [-o <new>] [--force]` | Convert a 1.x config to the 2.0 format (see [Upgrading from 1.x](#upgrading-from-1x)) |
| `rginx hash-password` | Read a password from stdin and print its argon2 hash, for the admin console or an access list user |
| `rginx geoip update -c <config>` | Download the GeoIP database once (for cron or first-time setup) |

## Upgrading from 1.x

rginx 2.0 changes the config file. The 1.x model, with `servers`, `upstreams`
and the `locations` that tied them together, is replaced by sites. 2.0
refuses a 1.x file (in `run`, `check-config`, `reload` and the console) with:

```text
this is a rginx 1.x config (servers/upstreams); convert it with: rginx migrate -c <file>
```

Convert it with `rginx migrate`, check the result, then replace the old file
and restart:

```bash
./rginx migrate -c rginx.yaml -o rginx.2.yaml   # writes the 2.0 file, prints a report
./rginx check-config -c rginx.2.yaml
```

Without `-o` the new YAML goes to stdout. The report always goes to stderr
and lists every conversion. `migrate` never overwrites its input, refuses
an existing output file unless you pass `--force`, and validates the result
before it writes anything. Run it from the directory rginx runs in, because
certificate paths are relative to it.

**What it converts:**
- Listen addresses become one `listen:` block. A 1.x config with no servers
  (only the admin console) gets no `listen:` block, so 2.0's defaults apply
  (port 80, and 443 once a site has a certificate); the report says so.
- Each server with a proxy location becomes a site.
- Its `/` upstream becomes the site's targets, and its other proxy locations
  become paths.
- TLS cert/key pairs become named certificates, and `tls: { acme: ... }`
  becomes `certificate: acme`.
- A plain-HTTP server that only redirected to HTTPS becomes
  `force_https: true`.
- Settings move to their new names: `waf` becomes `protection`, `websocket`
  becomes `websockets`, and `cache_assets` becomes `cache`. The rate,
  connection and body-size limits move under `limits`.
- Zones, access lists, Protection rules, the cache, ACME, GeoIP, telemetry,
  `trusted_proxies` and the console carry over unchanged.

**What it drops:**
- 2.0 only proxies, so static-file (`root`) and fixed-response (`return`)
  locations are dropped, and so are servers that had nothing else.
- YAML comments are not carried over.

**Unknown host names now get a 404.** 1.x answered a host name no server
claimed with the first server of the listener. 2.0 answers it with `404`
unless one site has `default: true`, so set that on the site that should
catch everything else.

A 1.x config:

```yaml
upstreams:
  app:
    servers:
      - { addr: "10.0.0.5:8080" }
      - { addr: "10.0.0.6:8080" }

servers:
  - listen: ["0.0.0.0:80"]
    server_names: [app.example.com]
    locations:
      - path: /
        return: { status: 301, body: "https://app.example.com" }

  - listen: ["0.0.0.0:443"]
    server_names: [app.example.com]
    tls: { cert: certs/site.crt, key: certs/site.key }
    settings: { websocket: false }
    locations:
      - path: /static/
        root: ./public
      - path: /
        proxy: { pass: app, read_timeout: 30s }
```

becomes, as written by `rginx migrate`:

```yaml
# rginx 2.0 config, converted from a 1.x config by `rginx migrate`.
# Comments of the 1.x file are not carried over.
listen:
  http:
  - 0.0.0.0:80
  https:
  - 0.0.0.0:443
  http2: true
  http3: false
certificates:
  site:
    cert: certs/site.crt
    key: certs/site.key
sites:
  app_example_com:
    domains:
    - app.example.com
    targets:
    - addr: 10.0.0.5:8080
    - addr: 10.0.0.6:8080
    certificate: site
    force_https: true
    timeouts:
      read: 30s
    websockets: false
```

The report notes that the port-80 server became `force_https: true` (2.0
redirects with `308`). It also notes that `/static/` was dropped and is now
proxied like the rest of the site.

The console's **Upstreams** page and its Settings tab for servers are
replaced by the **Sites** page and **Settings → Listeners**. Metric labels
that named an upstream pool now name the site.

## Features

**Sites and proxying**
- **Sites**: each site answers its `domains` (exact names and `*.suffix`
  wildcards; an exact match wins, then the longest wildcard) on every
  listener. One site can be the `default: true` site for host names no site
  claims; anything else gets a `404`.
- **Paths**: a site's `paths:` override its settings, or send part of the
  site to other targets. A path is an exact path (`= /path`) or a prefix,
  and the longest one wins. Paths match the normalised request path (`%XX`
  escapes, `//`, `.` and `..` resolved, as nginx does), and requests are
  forwarded with their original path.
- Streaming reverse proxy that sets `X-Forwarded-For`,
  `X-Forwarded-Proto` and `X-Forwarded-Host` (a trusted proxy's host and
  scheme are kept), with connect and read timeouts per site or path. rginx
  only proxies; it serves no static files.
- Load balancing across a site's targets, **round-robin** (smooth weighted)
  or **least-connections**, with per-target weights, passive health checks
  (`max_fails` / `fail_timeout`; a site's only target is never taken out),
  and failover for GET/HEAD requests.
- Targets over **HTTP/1.1, HTTPS, h2c, gRPC and gRPC over TLS**.
  Certificates are verified by default, with an optional CA bundle, SNI
  name and client certificate (mTLS).
- **WebSocket** proxying, on by default, with an idle timeout.

**TLS and protocols**
- One `listen:` block for the HTTP and HTTPS addresses: port 80 by default,
  plus port 443 as soon as a site has a certificate.
- **Named certificates**, shared by sites and the admin console: PEM pairs or
  **PFX / PKCS#12** files (password from a file, an environment variable or
  inline; modern AES and legacy 3DES / RC2 files). Every one is loaded and
  checked when the config loads, so a wrong password or a key that does not
  match is reported before anything changes.
- rustls TLS termination with SNI certificate selection.
- **HTTP/2** via ALPN (on by default) and opt-in **HTTP/3** over QUIC.
- **HTTPS redirect**: a site with a certificate redirects plain HTTP to
  HTTPS (`308`) by default.
- **Automatic certificates** from Let's Encrypt, validated over port 443
  (TLS-ALPN-01) or port 80 (HTTP-01), so they work even when your provider
  blocks inbound port 80: issued in the background, renewed 30 days before
  expiry, hot-swapped without a restart. Several ACME accounts, and each site
  picks one. A failed attempt logs Let's Encrypt's own reason.
- **Original Host header** (`preserve_host`) for apps that build links from
  the Host they receive; on by default for sites added in the console.

**Security and traffic control** (per site or path, with inheritance from
`defaults`)
- **Protection (WAF)**: 14 attack detectors, including SQL injection, XSS,
  command and code injection, SSRF, SSTI and file upload. Each one is off,
  detects only, blocks, or blocks and bans the client IP for a while.
  Manual IP bans from the console.
- **Access lists**: client-IP allow / deny rules and HTTP Basic users, alone
  or combined, with a limit on failed logins.
- Gzip compression.
- Request body size limit (413).
- Rate limiting: a token bucket per client IP or per header, returning 429
  with `Retry-After`.
- Concurrency limiting: in-flight requests per client IP or header, returning
  503. It also protects against slow clients.
- Real client IP behind CDNs and load balancers, through `trusted_proxies`
  (safe against spoofed headers).

**Asset cache**
- One shared cache for the static assets (css, js, images, fonts, media,
  wasm) that a site's targets serve: on disk, with small hot entries in
  memory, following HTTP caching rules. Responses say `X-Cache: HIT`,
  `MISS`, `STALE`, `REVALIDATED` or `BYPASS`. The cache survives restarts.

**Operations**
- Zero-downtime `reload`: the config swaps atomically, listeners change
  without dropping connections, and a reload that fails rolls back.
- `rginx migrate` converts a 1.x config to 2.0 and reports every change.
- Access log in native or **W3C Extended** format, an error log, and an
  `X-Request-Id` on every response.
- **Prometheus** `/metrics` and **OpenTelemetry** (OTLP) export of traces,
  metrics and logs.

**Admin console** (optional, on its own port)
- A **sign-in page** with sessions, "Remember me" and sign out, and six
  colour **themes** (dark by default, one light).
- A live dashboard with uptime, connections, target health and request
  rates by status class, streamed in real time.
- A world **traffic map** of live request origins, as a flat map or a **3D
  globe**, with attacks in red or amber. It can download the GeoLite2
  database for you.
- A **Sites** page: one card per site with its domains, certificate,
  settings, paths and live target health, and one dialog to add or edit a
  site (details, paths, SSL, Protection and limits), plus the defaults every
  site inherits.
- A **Certificates** page: add PEM or PFX certificates, **Check** one on the
  server before saving, pick the console's certificate, and follow the ACME
  certificates with **Renew now**.
- A **Settings** page for zones, access lists, **listeners**, ACME accounts
  and GeoIP.
- Every change is shown as a diff and validated before it applies. An apply
  rewrites `rginx.yaml` in a normalised layout, so YAML comments are lost;
  the review says how many, and the previous file is kept as
  `rginx.yaml.bak`.
- **Protection** and **Cache** pages with bans, live events, statistics and
  purge.
- A raw YAML **config editor** with validation, autocompletion, a backup and
  automatic rollback.
- An **update check** on the About page that tells you when a newer release
  is out (can be turned off).

## Screenshots

These come from v1.0.0 running with made-up sample traffic (documentation IP
addresses and a test GeoIP database, not real visitors). In 2.0 the
Upstreams page, the Add proxy host dialog and the Settings tab for servers
are replaced by the Sites page and Settings → Listeners, and the
Certificates page also manages named PEM and PFX certificates; their
screenshots below still show 1.x.

<table>
<tr>
<td width="50%"><b>Dashboard</b>: health, uptime and live request rates<br>
<img src="screenshots/dashboard.gif" alt="Dashboard with live sparklines of 2xx, 4xx and 5xx responses per second"></td>
<td width="50%"><b>Sign-in page</b><br>
<img src="screenshots/login.gif" alt="Sign-in page next to an animated globe"></td>
</tr>
<tr>
<td><b>3D globe</b>: the traffic map wrapped onto a sphere<br>
<a href="screenshots/globe-3d.png"><img src="screenshots/globe-3d.png" alt="Traffic map in 3D globe view with arcs flying to the server's home location"></a></td>
<td><b>Cache</b>: size, hit ratio, requests by result, top hosts and purge<br>
<a href="screenshots/cache.png"><img src="screenshots/cache.png" alt="Cache page with size, hit ratio, a chart of requests per minute by X-Cache result and the top hosts"></a></td>
</tr>
<tr>
<td><b>Protection</b>: banned IPs, including a manual ban with a note<br>
<a href="screenshots/protection.png"><img src="screenshots/protection.png" alt="Protection page listing banned IP addresses, one banned manually"></a></td>
<td><b>Protection events</b>: what was blocked, from where, and why<br>
<a href="screenshots/protection-events.png"><img src="screenshots/protection-events.png" alt="Table of blocked requests with country, attack type and matched pattern"></a></td>
</tr>
<tr>
<td><b>Upstreams (1.x)</b>: target pools, protocols and live health, now on the Sites page<br>
<a href="screenshots/upstreams.png"><img src="screenshots/upstreams.png" alt="Upstreams page with pools over HTTP/1.1, HTTPS and gRPC, one peer down"></a></td>
<td><b>Add proxy host (1.x)</b>: now the Sites page's <i>Add site</i> dialog<br>
<a href="screenshots/add-proxy-host.png"><img src="screenshots/add-proxy-host.png" alt="Add proxy host dialog"></a></td>
</tr>
<tr>
<td><b>Settings (1.x)</b>: every edit is reviewed as a diff before it applies; the servers tab is now <i>Listeners</i><br>
<a href="screenshots/settings.png"><img src="screenshots/settings.png" alt="Settings page listing servers"></a></td>
<td><b>Access lists</b>: IP rules and Basic-auth users<br>
<a href="screenshots/access-lists.png"><img src="screenshots/access-lists.png" alt="Settings, Access lists tab with an expanded list of rules and users"></a></td>
</tr>
<tr>
<td><b>Config editor</b>: raw YAML with Check and Apply &amp; reload<br>
<a href="screenshots/editor.png"><img src="screenshots/editor.png" alt="YAML config editor"></a></td>
<td><b>Certificates (1.x)</b>: ACME certificates and their status; 2.0 adds named PEM and PFX certificates<br>
<a href="screenshots/certificates.png"><img src="screenshots/certificates.png" alt="Certificates page with issued certificates"></a></td>
</tr>
<tr>
<td><b>Light theme</b><br>
<a href="screenshots/dashboard-light.png"><img src="screenshots/dashboard-light.png" alt="Dashboard in the light theme"></a></td>
<td><b>Traffic map</b>: live origins and the busiest places of the last minute<br>
<a href="screenshots/map.png"><img src="screenshots/map.png" alt="Flat traffic map with arcs from request origins and a list of top origins per minute"></a></td>
</tr>
</table>

## How to use

### Configuration basics

Everything lives in one YAML file. Run `rginx check-config -c <file>` after
every change; it catches mistakes without touching the running server.

```yaml
error_log: { level: info }        # add `path: logs/error.log` to log to a file

sites:
  app:
    domains: [example.com, "*.example.com"]   # quote a wildcard: * is YAML syntax
    access_log: { path: logs/access.log }
    targets:
      - addr: 127.0.0.1:3000
```

Without a `listen:` block rginx listens on `0.0.0.0:80`, and on `0.0.0.0:443`
too once a site has a certificate. A request for a host name no site claims
gets `404`, unless one site has `default: true`.

### Sites and load balancing

A site is some domain names, the `targets` they forward to, and the settings
for that traffic:

```yaml
sites:
  shop:                             # name: letters, digits, - and _
    domains: [shop.example.com, www.shop.example.com]
    method: least_conn              # or round_robin (default)
    targets:
      - addr: 10.0.0.11:3000
        weight: 2                   # default 1
        max_fails: 3                # 3 failures within fail_timeout…
        fail_timeout: 10s           # …take the target out for 10 s
      - addr: 10.0.0.12:3000
    timeouts: { connect: 5s, read: 60s }   # the defaults

  fallback:
    default: true                   # answers host names no site claims
    targets:
      - addr: 10.0.0.13:3000
```

An exact domain wins over a wildcard, and the longest wildcard wins over a
shorter one (`*.example.com` matches `a.example.com` and `a.b.example.com`,
not `example.com`). Two sites can't claim the same domain, and only one
site can be the default. A site's only target is never taken out of
rotation, and `max_fails: 0` turns the health check off for a target.

#### Preserving the Host header

By default rginx sends the target its own address as `Host` (like nginx) and
the client's host in `X-Forwarded-Host`. An app that builds absolute links or
redirects from the `Host` it receives (and ignores `X-Forwarded-Host`) then
sends visitors to its internal address. `preserve_host: true` sends the
client's `Host` instead (`:authority` for HTTP/2 and gRPC targets); TLS to the
target still uses `target_tls.server_name` or the target address:

```yaml
sites:
  app:
    domains: [app.example.com]
    preserve_host: true             # default false; also in defaults: and paths:
    targets: [{ addr: 10.0.0.20:5000 }]
```

Sites added from the admin console start with "Send the original Host
header" on (`preserve_host: true`); switch it off in the site's Details tab.
rginx also sends `X-Forwarded-Proto`, so let your app trust rginx for it (for
example ASP.NET Core's forwarded-headers middleware, Express's
`trust proxy`), or its links say `http://` behind HTTPS.

### Paths

A site's `paths:` override its settings, and optionally its targets, for
part of its URL space:

```yaml
rate_limit_zones:
  per_ip: { key: ip, rate: 10r/s }

sites:
  app:
    domains: [app.example.com]
    targets: [{ addr: 10.0.0.5:8080 }]
    paths:
      - path: /api/                     # a prefix
        timeouts: { read: 120s }
        limits: { rate: { zone: per_ip, burst: 5 } }
      - path: "= /healthz"              # an exact path (quote it: YAML)
        protection: false
      - path: /rpc/
        protocol: grpc                  # this path's own backend
        targets:
          - addr: 10.0.0.9:50051
```

An exact path wins; otherwise the longest prefix does. Prefixes are plain
string prefixes, as in nginx (`/api` also matches `/apiary`; write `/api/`
for the directory). The request is forwarded with its original path: no
prefix is stripped.

### Listeners, HTTP/2 and HTTP/3

One `listen:` block says where rginx accepts traffic, and every site answers
on every listener:

```yaml
listen:
  http: ["0.0.0.0:80"]      # plain HTTP; [] = none
  https: ["0.0.0.0:443"]    # TLS; needs a site with a certificate
  http2: true               # default; false = HTTP/1.1 only on https
  http3: true               # opt-in; HTTP/3 over QUIC on the https ports (UDP)

certificates:
  main: { cert: certs/site.crt, key: certs/site.key }

sites:
  app:
    domains: [app.example.com]
    certificate: main
    targets: [{ addr: 127.0.0.1:3000 }]
```

Plain-HTTP listeners speak HTTP/1.1. On the https listeners the certificate
is picked by SNI, from the site whose domains match.

Leave `listen:` out for the defaults: port 80, plus 443 as soon as a site has
a certificate. `check-config` refuses a config whose sites can't receive
traffic: no listeners at all, a site with a certificate but no https
listener, or an ACME site whose challenge has no listener to answer on.

### Certificates: PEM and PFX

Certificates are declared once, by name, and used by sites
(`certificate: <name>`) and by the admin console. Each one is a PEM pair or a
PFX / PKCS#12 file:

```yaml
certificates:
  main:                                   # PEM
    cert: certs/site.crt                  # the leaf first, then the intermediates
    key: certs/site.key
  wildcard:                               # PFX / PKCS#12
    pfx: certs/wildcard.example.com.pfx
    password_file: certs/wildcard.pass    # the password is the file's first line
    # password_env: WILDCARD_PFX_PASSWORD # ...or an environment variable
    # password: "..."                     # ...or inline (prefer the other two)

sites:
  shop:
    domains: [shop.example.com]
    certificate: main
    targets: [{ addr: 10.0.0.5:8080 }]
  wiki:
    domains: ["*.example.com"]
    certificate: wildcard
    targets: [{ addr: 10.0.0.6:8080 }]
```

A PFX without a password needs no password source. Modern files (AES, as
current Windows and OpenSSL 3 export them) and legacy ones (3DES / RC2) are
both read. Paths are relative to the working directory of the rginx process.
Every certificate is loaded when the config is checked or loaded, so
`check-config` already reports an unreadable file, a wrong PFX password, a
key that doesn't match the certificate or a PEM file whose first certificate
isn't the leaf. A renewed certificate file takes effect on the next reload.

### HTTPS redirect

A site with a certificate redirects plain-HTTP requests to HTTPS with a
`308` (which keeps the method and body). Set `force_https: false` to keep
serving it over plain HTTP too:

```yaml
certificates:
  main: { cert: certs/site.crt, key: certs/site.key }

sites:
  app:
    domains: [app.example.com]
    certificate: main
    force_https: false              # default true with a certificate
    targets: [{ addr: 127.0.0.1:3000 }]
```

The ACME challenge is never redirected. A request that a trusted proxy marks
`X-Forwarded-Proto: https` counts as HTTPS, so rginx behind a TLS-terminating
proxy or CDN doesn't loop.

### Automatic certificates (Let's Encrypt)

Set `certificate: acme` on a site and add an `acme:` block. Let's Encrypt
proves you control the domain by connecting to it from the internet, on
**port 443** (TLS-ALPN-01) or **port 80** (HTTP-01). Behind a router, forward
TCP 443 (and 80, if you use it) to rginx:

```yaml
acme:
  email: admin@example.com
  storage: ./acme                   # account key + certificates
  staging: false                    # true while testing (higher rate limits)
  challenge: auto                   # default: 443 first, then 80; or tls-alpn-01 / http-01

sites:
  www:
    domains: [example.com, www.example.com]   # one certificate for both
    certificate: acme
    targets: [{ addr: 127.0.0.1:3000 }]
```

Certificates are checked every 12 hours and renewed when fewer than 30 days
remain. With `auto`, rginx tries port 443 when it has an https listener and
falls back to port 80; `tls-alpn-01` alone is the choice when your provider
blocks inbound port 80, and an account can set its own `challenge:`. When an
attempt fails, the log and the Certificates page show Let's Encrypt's reason
(for example a timeout connecting to your public address). Neither challenge
can prove wildcards, so a site with a `*.` domain needs a named certificate
instead. With several ACME accounts, a site picks one with
`certificate: { acme: <account> }`; see the manual in the archive.

### Target protocols: HTTPS, h2c and gRPC

Each site (or path with its own targets) sets the `protocol` rginx speaks to
its targets: `http` (HTTP/1.1, the default), `https` (TLS; HTTP/2 or
HTTP/1.1 by ALPN), `h2c` (cleartext HTTP/2), `grpc` or `grpcs` (gRPC over
TLS). TLS targets are verified against the system's trust store unless you
say otherwise:

```yaml
sites:
  api:
    domains: [api.example.com]
    protocol: https
    target_tls:                       # optional; https and grpcs only
      ca: /etc/rginx/internal-ca.pem     # trust only this CA bundle
      server_name: api.internal          # SNI and certificate name
      cert: /etc/rginx/client.pem        # client certificate (mTLS)…
      key: /etc/rginx/client.key         # …and its key
      # verify: false                 # accept any certificate (logged as a warning)
    targets:
      - addr: 10.0.0.5:443

  grpc:
    domains: [grpc.example.com]
    protocol: grpc
    targets:
      - addr: 10.0.0.9:50051          # grpc targets need an explicit port
```

gRPC clients must reach rginx over HTTP/2, which means an https listener
(plain listeners speak HTTP/1.1). Errors rginx itself produces for a gRPC
call are sent as gRPC status codes.

### WebSockets

WebSockets work through every site with no configuration. Turn them off, or
change the idle timeout, in `defaults`, on a site or on a path:

```yaml
certificates:
  main: { cert: certs/site.crt, key: certs/site.key }

defaults:
  websockets: true                  # default; false answers handshakes with 400
  websocket_idle_timeout: 1h        # close a tunnel after this long without traffic

sites:
  app:
    domains: [app.example.com]
    certificate: main
    targets: [{ addr: 127.0.0.1:3000 }]
    paths:
      - path: /api/
        websockets: false           # this path opts out
```

WebSockets run over HTTP/1.1. Browsers on an HTTP/2 or HTTP/3 connection open
them on a separate HTTP/1.1 connection, so `wss://` works on https listeners.

### Defaults and inheritance

Protection, access lists, the asset cache, WebSockets, the limits, gzip and
timeouts cascade from `defaults` to each site to each of its paths. The
closest scope wins, field by field:

```yaml
defaults:
  gzip: { enabled: true, min_length: 1024, level: 6,
          types: [text/html, text/css, application/javascript, application/json] }
  limits: { max_body_size: 10m }
  access_log: { path: logs/access.log }   # every site that sets none

sites:
  files:
    domains: [files.example.com]
    targets: [{ addr: 127.0.0.1:3000 }]
    limits:
      max_body_size: 50m            # this site only
    paths:
      - path: /download/
        gzip: { enabled: false }    # this path only
```

`access_log` is set in `defaults` or on a site, and `force_https` on a site
only.

### Rate limiting

```yaml
rate_limit_zones:
  per_ip:
    key: ip                         # or { header: X-API-Key }
    rate: 10r/s                     # or N r/m

sites:
  app:
    domains: [app.example.com]
    targets: [{ addr: 127.0.0.1:3000 }]
    limits:
      rate: { zone: per_ip, burst: 20 }      # status: 429 by default
    paths:
      - path: /login
        limits: { rate: { burst: 5 } }       # same zone, a smaller burst
      - path: /static/
        limits: { rate: { enabled: false } } # no rate limit here
```

### Concurrency limiting

```yaml
conn_limit_zones:
  per_ip_conn:
    key: ip

sites:
  files:
    domains: [files.example.com]
    targets: [{ addr: 127.0.0.1:3000 }]
    limits:
      connections: { zone: per_ip_conn, limit: 4 }   # status: 503 by default
```

### Protection (WAF)

A top-level `waf:` block turns on request inspection. Each rule is `off`,
`allow` (detect and log), `block` (answer 403) or `block_ip` (403, and ban
the client IP for `ban_duration`):

```yaml
waf:
  ban_duration: 1h
  body_limit: 64KB                  # request-body bytes inspected
  rules:
    sql_injection: block
    xss: block
    cmd_injection: block_ip
    file_include: block
    ssrf: block
    csrf: allow                     # csrf can't be block_ip
    # … 14 rules in all; omitted rules are off

sites:
  app:
    domains: [app.example.com]
    targets: [{ addr: 127.0.0.1:3000 }]
    paths:
      - path: /internal/
        protection: false           # opt a path (or a whole site) out
```

The console's **Protection** page edits the rules (its *Enable protection*
button writes a sensible default set), lists the banned IPs, lets you
**Unblock** one or **Ban IP** by hand (1 hour to 30 days, or until restart,
with a note), and streams the detections live. Bans are kept in memory: they
survive reloads and are cleared on restart.

### Access lists

Named lists restrict a site or path by client IP, by HTTP Basic login, or
both:

```yaml
access_lists:
  office:
    satisfy: all                    # all (default): IP and login; any: either
    rules:                          # first match wins
      - allow: 192.0.2.0/24
      - allow: 2001:db8::/32
    default: deny
    users:
      alice: $argon2id$v=19$...     # from `rginx hash-password`

certificates:
  main: { cert: certs/site.crt, key: certs/site.key }

sites:
  intranet:
    domains: [intranet.example.com]
    certificate: main
    access_list: office             # the whole site…
    targets: [{ addr: 127.0.0.1:3000 }]
    paths:
      - path: /public/
        access_list: none           # …except this path
```

A denied IP gets `403`; a missing or wrong login gets `401`, so the browser
asks for one. After 10 wrong logins in a minute from one IP, that IP gets
`429` until the minute is over (`max_failures` changes this). Basic auth
sends the password with every request, so use it over TLS. **Settings →
Access lists** edits the lists and hashes new passwords for you.

### Asset cache

Add a `cache:` block and set `cache: true` on the sites (or paths) whose
static assets you want cached:

```yaml
cache:
  path: ./cache                     # a dedicated directory
  max_size: 1GB                     # least recently used entries go first
  memory_size: 64MB                 # small hot entries are also kept in memory
  default_ttl: 1h                   # when the target sends no freshness

sites:
  app:
    domains: [app.example.com]
    cache: true                     # default false
    targets: [{ addr: 127.0.0.1:3000 }]
    paths:
      - path: /api/
        cache: false                # never for this path
```

Only assets by file extension (css, js, images, fonts, media, wasm, ...) are
cached, following the target's `Cache-Control` and `Expires`; responses
with cookies, credentials or `private` are left alone. Every response on
those sites and paths carries `X-Cache` (`HIT`, `MISS`, `STALE`,
`REVALIDATED` or `BYPASS`). `cache: true` without a `cache:` block is
refused by `check-config`. The console's **Cache** page shows its size, hit ratio and top
hosts, and purges everything, one host, or a path prefix.

### Running behind another proxy or CDN

List the proxies you trust, and rginx takes the real client IP from
`X-Forwarded-For`. Rate limits, concurrency limits, Protection, access lists
and the map then use that IP. Untrusted peers can't spoof it.

```yaml
trusted_proxies: ["10.0.0.0/8", "203.0.113.7"]
```

When rginx itself proxies, the target gets `X-Forwarded-For`,
`X-Forwarded-Proto` and `X-Forwarded-Host` (the host the client asked for;
an inbound one is passed on only from a trusted proxy). `X-Forwarded-Proto`
is rginx's own scheme, unless a trusted proxy sent `http` or `https`: then
that one, so a TLS proxy in front of a plain rginx listener still reports
`https`.

### Logs

```yaml
defaults:
  access_log: { path: logs/access.log }          # every site that sets none

sites:
  app:
    domains: [app.example.com]
    access_log: { path: logs/app.log, format: w3c }   # or native (default)
    targets: [{ addr: 127.0.0.1:3000 }]
```

Every response carries an `X-Request-Id`, which is also written to the
access log. In W3C format, records also include the OpenTelemetry trace and
span IDs.

### Admin console

The console is off by default. It runs on its own listener, never on your
public ports.

1. Create a password hash:

   ```bash
   printf 'your-password' | ./rginx hash-password
   ```

2. Add a `management:` block:

   ```yaml
   management:
     listen: "127.0.0.1:9090"         # loopback needs no TLS
     username: admin
     password_hash: "$argon2id$..."   # output of step 1
     # A non-loopback listen requires TLS, with a name from certificates:
     # tls: { certificate: main }
   ```

3. Open `http://127.0.0.1:9090` and sign in on the sign-in page. A session
   lasts 12 hours without activity (at most 7 days); **Remember me** keeps
   you signed in for 30 days. **Sign out** is at the bottom of the
   sidebar; the theme picker is in the top bar.

Keep the console on loopback, or behind a VPN or firewall. Edits made in the
console are shown as a diff and validated first, written atomically with a
`.bak` copy, and rolled back automatically if the reload fails. Edits on the
Sites, Certificates and Settings pages rewrite the whole file from its parsed
form, so YAML comments are lost (the review says how many lines). The file on
disk is always your recovery path.

- **Sites** shows one card per site (domains, certificate, settings, paths
  and live target health). **Add site** / **Edit** open one dialog with the
  details and targets, the paths, the certificate and HTTPS redirect, and
  Protection, access list, cache and limits. **Edit defaults** sets what
  every site inherits.
- **Certificates** adds and edits named PEM or PFX certificates (the files
  must already be on the server; the console doesn't upload them),
  **Check**s one before saving, picks the console's own certificate, and
  lists the ACME certificates with **Renew now**.
- **Settings** has tabs for rate and connection zones, access lists,
  **Listeners** (the `listen:` block), ACME accounts and GeoIP.

The console and the listeners can't share a TCP port: `check-config` refuses
a `listen.http` or `listen.https` address on the console's port (e.g. both
on `0.0.0.0:9090`).

### Admin console behind a reverse proxy

To open the console as `https://admin.example.com`, keep it on loopback
and proxy to it from a site of the same rginx:

```yaml
trusted_proxies: ["127.0.0.1", "::1"]

management:
  listen: "127.0.0.1:9091"
  username: admin
  password_hash: "$argon2id$..."

certificates:
  admin: { cert: certs/admin-cert.pem, key: certs/admin-key.pem }

sites:
  console:
    domains: [admin.example.com]
    certificate: admin                # or acme
    protection: false                 # see below
    targets:
      - addr: 127.0.0.1:9091
```

- The proxy rewrites `Host`, so the console checks the browser's `Origin`
  against `X-Forwarded-Host` / `X-Forwarded-Proto` instead, and believes
  them only from an address in `trusted_proxies`. Without that, sign-in
  fails with "cross-site request refused".
- Point the site's target at the `management.listen` address itself (an IP
  or `localhost`): only then does rginx let the console's session cookie
  through to it.
- Protection can flag some legitimate console saves (a form value that is a
  URL to a private address, such as an OTLP endpoint on `127.0.0.1`, or
  config text with `<script>` or `../../`). The console already requires
  sign-in, so `protection: false` on its site is recommended.
- Behind nginx instead, add nginx's address to `trusted_proxies` and either
  keep the host (`proxy_set_header Host $host;`) or forward it
  (`proxy_set_header X-Forwarded-Host $host;` and
  `proxy_set_header X-Forwarded-Proto $scheme;`). Turn `proxy_buffering`
  off for the live updates.
- A chain works too: nginx terminating TLS in front of a plain rginx
  listener that proxies to the console. With nginx's address in
  `trusted_proxies`, rginx keeps nginx's `X-Forwarded-Host` and
  `X-Forwarded-Proto: https`, so sign-in works.

### Traffic map

The map needs a MaxMind **GeoLite2-City** database. Its licence doesn't allow
bundling it, but rginx can download and refresh it for you with your own
free [MaxMind account](https://www.maxmind.com/en/geolite2/signup):

```yaml
geoip:
  database: /var/lib/rginx/GeoLite2-City.mmdb
  home: { lat: 48.85, lon: 2.35 }   # where this server is: arcs fly here
  download:                         # optional: fetch and refresh the database
    account_id: 123456
    license_key: ${MAXMIND_LICENSE_KEY}
    every: 3d
```

Without `download`, point `database` at a file you downloaded yourself.
**Settings → GeoIP** edits the same block and has a **Download now** button.
Client IPs are resolved on the server; the map stream is only served to
signed-in admins.

![The 2D traffic map with live traffic: arcs fly in from cities around the world while the top origins counters tick](screenshots/traffic-map.gif)

Every request draws an arc from where it came from to your `home`; attacks
show in red (blocked) or amber (detected only). Below the map, **Top
origins** ranks the busiest places of the last minute.

The **2D map / 3D globe** switch shows the same traffic on a globe. It spins
while it's quiet and turns to your `home` location when requests arrive. You
can drag it, or use the arrow keys.

![The 3D globe spinning while traffic is quiet, then turning to centre on the home location as arcs fly in](screenshots/globe-3d.gif)

### Update check

The About page shows your version and whether a newer release exists. To
find out, the server asks GitHub's API for the latest release of this
repository (`rginx-io/releases`): one request, cached for 10 minutes, that
carries nothing but rginx's version in its `User-Agent` (no host name,
address or config). Turn it off with:

```yaml
management:
  update_check: false
```

### Prometheus metrics

`GET /metrics` on the admin listener, with the admin credentials:

```yaml
scrape_configs:
  - job_name: rginx
    metrics_path: /metrics
    basic_auth: { username: admin, password: your-password }
    static_configs:
      - targets: ["127.0.0.1:9090"]
```

Series include requests by status class, request and target latency
histograms, active connections, uptime and build info, plus Protection
detections and bans, access list decisions, TLS errors to targets, WebSocket
tunnels and the asset cache's results, size and purges. Series about a
target pool are labelled with the site's name (`<site> <path>` for a path
with its own targets).

### OpenTelemetry

```yaml
telemetry:
  enabled: true
  endpoint: "http://localhost:4318"   # OTLP collector
  protocol: "http/protobuf"           # or grpc (port 4317)
  traces:  { enabled: true, sampler: parentbased_traceidratio, ratio: 1.0 }
  metrics: { enabled: true, interval: 10s }
  logs:    { enabled: true }
```

Telemetry is read once at startup. The standard `OTEL_*` environment
variables override it.

### Reloading without downtime

```bash
./rginx reload -c rginx.yaml
```

The running instance validates the new file, swaps it in atomically, opens
or closes listeners as needed, and keeps in-flight requests running. An
invalid file leaves the old config in place.

### Running as a service (Linux)

```ini
# /etc/systemd/system/rginx.service
[Unit]
Description=rginx reverse proxy
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/rginx run -c /etc/rginx/rginx.yaml
ExecReload=/usr/local/bin/rginx reload -c /etc/rginx/rginx.yaml
WorkingDirectory=/etc/rginx
User=rginx
AmbientCapabilities=CAP_NET_BIND_SERVICE   # bind 80/443 without root
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rginx
sudo systemctl reload rginx                # after editing the config
```
