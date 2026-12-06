<p align="center">
  <img src="assets/rginx-logo.png" width="112" height="112" alt="rginx logo: two routes merging into one, ending at a dot">
</p>

# rginx

**rginx** is a reverse proxy and static file server in the spirit of nginx,
written in Rust. One YAML file configures it. It comes with a built-in web
admin console, a web application firewall, access lists, an asset cache,
automatic Let's Encrypt certificates, and Prometheus / OpenTelemetry
observability.

This repository publishes the **prebuilt binaries**. The source code is
private. The current release is **v1.0.2**, a fix release of 1.0, the first
stable release line; release numbers follow semantic versioning.

![The traffic map in the admin console: live request origins drawn as arcs to the server, with blocked attacks in red](screenshots/traffic-map.gif)

*The traffic map: every request draws an arc from where it came from to the
server. Attacks that Protection blocked show in red.*

> **Naming:** releases up to v0.6.0 shipped as `rngix`. From v0.7.0 the
> binary, config and archives are named `rginx`; an existing `rngix.yaml`
> keeps working, and the systemd example below now uses rginx names.

- [Download](#download)
- [Quick start](#quick-start)
- [Features](#features)
- [Screenshots](#screenshots)
- [How to use](#how-to-use)
  - [Configuration basics](#configuration-basics)
  - [Static files, proxying and fixed responses](#static-files-proxying-and-fixed-responses)
  - [Upstreams and load balancing](#upstreams-and-load-balancing)
  - [Upstream protocols: HTTPS, h2c and gRPC](#upstream-protocols-https-h2c-and-grpc)
  - [WebSockets](#websockets)
  - [TLS, HTTP/2 and HTTP/3](#tls-http2-and-http3)
  - [Automatic certificates (Let's Encrypt)](#automatic-certificates-lets-encrypt)
  - [Per-location settings](#per-location-settings)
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
| Linux x86_64 | `rginx-linux-v1.0.2-x86_64.tar.gz` |
| Windows x86_64 | `rginx-windows-v1.0.2-x86_64.zip` |

Each archive holds the binary, a commented example config
(`rginx.example.yaml`) and the full reference manual (`README.md`). Every
archive has a `.sha256` file next to it. Check it before you run the binary:

```bash
# Linux
sha256sum -c rginx-linux-v1.0.2-x86_64.tar.gz.sha256
```

```powershell
# Windows: compare with the hash in the .sha256 file
(Get-FileHash .\rginx-windows-v1.0.2-x86_64.zip -Algorithm SHA256).Hash.ToLower()
```

## Quick start

**Linux**

```bash
tar xzf rginx-linux-v1.0.2-x86_64.tar.gz
cd rginx-linux-v1.0.2-x86_64
./rginx check-config -c rginx.example.yaml   # validate, like nginx -t
./rginx run -c rginx.example.yaml            # run in the foreground
```

**Windows (PowerShell)**

```powershell
Expand-Archive .\rginx-windows-v1.0.2-x86_64.zip -DestinationPath .
cd .\rginx-windows-v1.0.2-x86_64
.\rginx.exe check-config -c rginx.example.yaml
.\rginx.exe run -c rginx.example.yaml
```

Then, from another terminal:

```bash
curl http://127.0.0.1:8080/health    # -> ok
```

The example config listens on `127.0.0.1:8080` and has three locations:
- `= /health` returns a fixed `200 ok`.
- `/static/` serves files from `./public`.
- `/` proxies to two backends on ports 9001 and 9002. Until something listens
  on those ports, `/` returns `502`.

Copy it to `rginx.yaml`, edit it, and run `rginx run`. Without `-c`, the
binary looks for `rginx.yaml` in the current directory.

### CLI

| Command | What it does |
|---|---|
| `rginx run -c <config>` | Run the server in the foreground |
| `rginx check-config -c <config>` | Validate the config and exit without binding any ports |
| `rginx reload -c <config>` | Tell the running instance that uses that config file to reload it, without downtime |
| `rginx hash-password` | Read a password from stdin and print its argon2 hash, for the admin console or an access list user |
| `rginx geoip update -c <config>` | Download the GeoIP database once (for cron or first-time setup) |

## Features

**Serving and proxying**
- Virtual servers: several `listen` addresses, and `server_names` with exact
  and `*.suffix` wildcard matching (nginx precedence).
- Locations: exact (`= /path`) and longest-prefix match on the normalised
  path (`%XX` escapes, `//`, `.` and `..` resolved, as nginx does). Each
  location serves static files, proxies to an upstream, or returns a fixed
  response.
- Static files with MIME types, `Last-Modified` / `If-Modified-Since` (304),
  `index.html` and path-traversal protection.
- Streaming reverse proxy that sets `X-Forwarded-For`,
  `X-Forwarded-Proto` and `X-Forwarded-Host` (a trusted proxy's host and
  scheme are kept), with per-location connect and read timeouts.
- Upstream pools with **round-robin** (smooth weighted) or **least-connections**
  balancing, per-peer weights, passive health checks (`max_fails` /
  `fail_timeout`), and failover for GET/HEAD requests.
- Upstreams over **HTTP/1.1, HTTPS, h2c, gRPC and gRPC over TLS**.
  Certificates are verified by default, with an optional CA bundle, SNI
  name and client certificate (mTLS).
- **WebSocket** proxying, on by default, with an idle timeout.

**TLS and protocols**
- rustls TLS termination with SNI certificate selection.
- **HTTP/2** via ALPN (on by default) and opt-in **HTTP/3** over QUIC.
- **Automatic certificates** from Let's Encrypt (ACME HTTP-01): issued in the
  background, renewed 30 days before expiry, hot-swapped without a restart.
  Several ACME accounts, each server picks one.

**Security and traffic control** (per server or location, with inheritance)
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
  wasm) that proxied upstreams serve: on disk, with small hot entries in
  memory, following HTTP caching rules. Responses say `X-Cache: HIT`,
  `MISS`, `STALE`, `REVALIDATED` or `BYPASS`. The cache survives restarts.

**Operations**
- Zero-downtime `reload`: the config swaps atomically, listeners change
  without dropping connections, and a reload that fails rolls back.
- Access log in native or **W3C Extended** format, an error log, and an
  `X-Request-Id` on every response.
- **Prometheus** `/metrics` and **OpenTelemetry** (OTLP) export of traces,
  metrics and logs.

**Admin console** (optional, on its own port)
- A **sign-in page** with sessions, "Remember me" and sign out, and six
  colour **themes** (dark by default, one light).
- A live dashboard with uptime, connections, upstream health and request
  rates by status class, streamed in real time.
- A world **traffic map** of live request origins, as a flat map or a **3D
  globe**, with attacks in red or amber. It can download the GeoLite2
  database for you.
- A **Settings** page for zones, access lists, servers and locations, ACME
  accounts and GeoIP, and **Add proxy host** to set up a domain, backend and
  TLS in one dialog. Every change is shown as a diff and validated before it
  applies.
- **Upstreams**, **Certificates**, **Protection** and **Cache** pages, the
  last two with bans, live events, statistics and purge.
- A raw YAML **config editor** with validation, autocompletion, a backup and
  automatic rollback.
- An **update check** on the About page that tells you when a newer release
  is out (can be turned off).

## Screenshots

These come from v1.0.0 running with made-up sample traffic (documentation IP
addresses and a test GeoIP database, not real visitors).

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
<td><b>Upstreams</b>: pools, protocols, peers and live health<br>
<a href="screenshots/upstreams.png"><img src="screenshots/upstreams.png" alt="Upstreams page with pools over HTTP/1.1, HTTPS and gRPC, one peer down"></a></td>
<td><b>Add proxy host</b>: domain, backend, WebSockets, access and TLS in one dialog<br>
<a href="screenshots/add-proxy-host.png"><img src="screenshots/add-proxy-host.png" alt="Add proxy host dialog"></a></td>
</tr>
<tr>
<td><b>Settings</b>: servers and locations, reviewed as a diff before applying<br>
<a href="screenshots/settings.png"><img src="screenshots/settings.png" alt="Settings page listing servers"></a></td>
<td><b>Access lists</b>: IP rules and Basic-auth users<br>
<a href="screenshots/access-lists.png"><img src="screenshots/access-lists.png" alt="Settings, Access lists tab with an expanded list of rules and users"></a></td>
</tr>
<tr>
<td><b>Config editor</b>: raw YAML with Check and Apply &amp; reload<br>
<a href="screenshots/editor.png"><img src="screenshots/editor.png" alt="YAML config editor"></a></td>
<td><b>Certificates</b>: ACME certificates and their status<br>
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

servers:
  - listen: ["0.0.0.0:8080"]
    server_names: [example.com, "*.example.com"]
    access_log: { path: logs/access.log }
    locations:
      - path: /
        root: ./public
```

### Static files, proxying and fixed responses

Each location does exactly one of three things: serve files from `root`,
`proxy` to an upstream, or `return` a fixed response.

```yaml
locations:
  - path: "= /health"               # exact match (quote it: YAML)
    return: { status: 200, body: ok }

  - path: /assets/                  # longest-prefix match
    root: ./public

  - path: /
    proxy:
      pass: backend                 # an upstream pool name (below)
      connect_timeout: 5s
      read_timeout: 60s
```

### Upstreams and load balancing

```yaml
upstreams:
  backend:
    method: least_conn              # or round_robin (default)
    servers:
      - addr: 10.0.0.11:3000
        weight: 2
        max_fails: 3                # 3 failures within fail_timeout…
        fail_timeout: 10s           # …takes the peer out for 10 s
      - addr: 10.0.0.12:3000
```

### Upstream protocols: HTTPS, h2c and gRPC

Each pool sets the `protocol` rginx speaks to it: `http` (HTTP/1.1, the
default), `https` (TLS; HTTP/2 or HTTP/1.1 by ALPN), `h2c` (cleartext
HTTP/2), `grpc` or `grpcs` (gRPC over TLS). TLS upstreams are verified
against the system's trust store unless you say otherwise:

```yaml
upstreams:
  api:
    protocol: https
    tls:                            # optional; https and grpcs only
      ca: /etc/rginx/internal-ca.pem   # trust only this CA bundle
      server_name: api.internal        # SNI and certificate name
      cert: /etc/rginx/client.pem      # client certificate (mTLS)…
      key: /etc/rginx/client.key       # …and its key
      # verify: false               # accept any certificate (logged as a warning)
    servers:
      - addr: 10.0.0.5:443

  grpc_backend:
    protocol: grpc
    servers:
      - addr: 10.0.0.9:50051        # grpc peers need an explicit port
```

gRPC clients must reach rginx over HTTP/2, which means a TLS listener (plain
listeners speak HTTP/1.1). Errors rginx itself produces for a gRPC call are
sent as gRPC status codes.

### WebSockets

WebSockets work through every proxy location with no configuration. Turn
them off, or change the idle timeout, per server or location:

```yaml
defaults:
  websocket: true                   # default; false answers handshakes with 400
  websocket_idle_timeout: 1h        # close a tunnel after this long without traffic

servers:
  - listen: ["0.0.0.0:443"]
    server_names: [app.example.com]
    tls: { acme: true }
    locations:
      - path: /api/
        settings: { websocket: false }
        proxy: { pass: app }
      - path: /
        proxy: { pass: app }
```

WebSockets run over HTTP/1.1. Browsers on an HTTP/2 or HTTP/3 connection open
them on a separate HTTP/1.1 connection, so `wss://` works on TLS listeners.

### TLS, HTTP/2 and HTTP/3

```yaml
servers:
  - listen: ["0.0.0.0:443"]
    server_names: [example.com]
    tls:
      cert: /etc/rginx/example.com/fullchain.pem
      key: /etc/rginx/example.com/privkey.pem
    http2: true                     # default; false = HTTP/1.1 only
    http3: true                     # opt-in; uses UDP on the same port
```

### Automatic certificates (Let's Encrypt)

Set `tls: { acme: true }` on a server and add an `acme:` block. Let's Encrypt
must be able to reach **port 80** on your domain, so keep a plain-HTTP server
for the same names:

```yaml
acme:
  email: admin@example.com
  storage: ./acme                   # account key + certificates
  staging: false                    # true while testing (higher rate limits)

servers:
  - listen: ["0.0.0.0:80"]
    server_names: [example.com, www.example.com]
    locations:
      - path: /
        return: { status: 200, body: ok }

  - listen: ["0.0.0.0:443"]
    server_names: [example.com, www.example.com]
    tls: { acme: true }
    locations:
      - path: /
        proxy: { pass: backend }
```

Certificates are checked every 12 hours and renewed when fewer than 30 days
remain. HTTP-01 can't prove wildcards, so use exact names only. For several
ACME accounts, see the manual in the archive.

### Per-location settings

Gzip, body size, rate and concurrency limits, Protection, WebSockets, access
lists and the asset cache cascade from `defaults` to each server's `settings`
to each location's `settings`. The closest scope wins, field by field:

```yaml
defaults:
  gzip: { enabled: true, min_length: 1024, level: 6,
          types: [text/html, text/css, application/javascript, application/json] }
  max_body_size: 10m

servers:
  - listen: ["0.0.0.0:8080"]
    settings:
      max_body_size: 50m            # this server only
    locations:
      - path: /download/
        settings:
          gzip: { enabled: false }  # this location only
        root: ./files
```

### Rate limiting

```yaml
rate_limit_zones:
  per_ip:
    key: ip                         # or { header: X-API-Key }
    rate: 10r/s                     # or N r/m

# in a location (or server / defaults):
settings:
  rate_limit: { zone: per_ip, burst: 20 }   # status: 429 by default
```

### Concurrency limiting

```yaml
conn_limit_zones:
  per_ip_conn:
    key: ip

settings:
  limit_conn: { zone: per_ip_conn, limit: 4 }   # status: 503 by default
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

servers:
  - listen: ["0.0.0.0:443"]
    locations:
      - path: /internal/
        settings: { waf: false }    # opt a location (or a server) out
```

The console's **Protection** page edits the rules (its *Enable protection*
button writes a sensible default set), lists the banned IPs, lets you
**Unblock** one or **Ban IP** by hand (1 hour to 30 days, or until restart,
with a note), and streams the detections live. Bans are kept in memory: they
survive reloads and are cleared on restart.

### Access lists

Named lists restrict a server or location by client IP, by HTTP Basic login,
or both:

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

servers:
  - server_names: [admin.example.com]
    settings:
      access_list: office           # every location of this server…
    locations:
      - path: /public/
        settings: { access_list: none }   # …except this one
        proxy: { pass: app }
      - path: /
        proxy: { pass: app }
```

A denied IP gets `403`; a missing or wrong login gets `401`, so the browser
asks for one. After 10 wrong logins in a minute from one IP, that IP gets
`429` until the minute is over (`max_failures` changes this). Basic auth
sends the password with every request, so use it over TLS. **Settings →
Access lists** edits the lists and hashes new passwords for you.

### Asset cache

Add a `cache:` block and switch `cache_assets` on where you want static
assets from your upstreams cached:

```yaml
cache:
  path: ./cache                     # a dedicated directory
  max_size: 1GB                     # least recently used entries go first
  memory_size: 64MB                 # small hot entries are also kept in memory
  default_ttl: 1h                   # when the upstream sends no freshness

servers:
  - server_names: [app.example.com]
    settings:
      cache_assets: true            # default false; proxy locations only
    locations:
      - path: /
        proxy: { pass: app }
```

Only assets by file extension (css, js, images, fonts, media, wasm, ...) are
cached, following the upstream's `Cache-Control` and `Expires`; responses
with cookies, credentials or `private` are left alone. Every response on
those locations carries `X-Cache` (`HIT`, `MISS`, `STALE`, `REVALIDATED` or
`BYPASS`). The console's **Cache** page shows its size, hit ratio and top
hosts, and purges everything, one host, or a path prefix.

### Running behind another proxy or CDN

List the proxies you trust, and rginx takes the real client IP from
`X-Forwarded-For`. Rate limits, concurrency limits, Protection, access lists
and the map then use that IP. Untrusted peers can't spoof it.

```yaml
trusted_proxies: ["10.0.0.0/8", "203.0.113.7"]
```

When rginx itself proxies, the upstream gets `X-Forwarded-For`,
`X-Forwarded-Proto` and `X-Forwarded-Host` (the host the client asked for;
an inbound one is passed on only from a trusted proxy). `X-Forwarded-Proto`
is rginx's own scheme, unless a trusted proxy sent `http` or `https`: then
that one, so a TLS proxy in front of a plain rginx listener still reports
`https`.

### Logs

```yaml
servers:
  - listen: ["0.0.0.0:8080"]
    access_log: { path: logs/access.log, format: w3c }   # or native (default)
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
     # A non-loopback listen requires TLS:
     # tls: { cert: /path/admin.pem, key: /path/admin-key.pem }
   ```

3. Open `http://127.0.0.1:9090` and sign in on the sign-in page. A session
   lasts 12 hours without activity (at most 7 days); **Remember me** keeps
   you signed in for 30 days. **Sign out** is at the bottom of the
   sidebar; the theme picker is in the top bar.

Keep the console on loopback, or behind a VPN or firewall. Edits made in the
console are shown as a diff and validated first, written atomically with a
`.bak` copy, and rolled back automatically if the reload fails. The file on
disk is always your recovery path.

The console and a server can't share a TCP port: `check-config` refuses a
server `listen` on the console's port (e.g. both on `0.0.0.0:9090`).

### Admin console behind a reverse proxy

To open the console as `https://admin.example.com`, keep it on loopback
and proxy to it from a server of the same rginx:

```yaml
trusted_proxies: ["127.0.0.1", "::1"]

management:
  listen: "127.0.0.1:9091"
  username: admin
  password_hash: "$argon2id$..."

servers:
  - listen: ["0.0.0.0:443"]
    server_names: ["admin.example.com"]
    tls: { acme: true }               # or { cert: ..., key: ... }
    settings: { waf: false }          # see below
    locations:
      - path: /
        proxy: { pass: "http://127.0.0.1:9091" }
```

- The proxy rewrites `Host`, so the console checks the browser's `Origin`
  against `X-Forwarded-Host` / `X-Forwarded-Proto` instead, and believes
  them only from an address in `trusted_proxies`. Without that, sign-in
  fails with "cross-site request refused".
- Point `pass` at the `management.listen` address itself (an IP or
  `localhost`): only then does rginx let the console's session cookie
  through to it.
- Protection can flag some legitimate console saves (a form value that is a
  URL to a private address, such as an OTLP endpoint on `127.0.0.1`, or
  config text with `<script>` or `../../`). The console already requires
  sign-in, so `settings: { waf: false }` on its server is recommended.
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

Series include requests by status class, request and upstream latency
histograms, active connections, uptime and build info, plus Protection
detections and bans, access list decisions, upstream TLS errors, WebSocket
tunnels and the asset cache's results, size and purges.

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
