<p align="center">
  <img src="assets/rginx-logo.png" width="112" height="112" alt="rginx logo: two routes merging into one, ending at a dot">
</p>

# rginx

**rginx** is a reverse proxy and static file server in the spirit of nginx,
written in Rust. One YAML file configures it. It comes with a built-in web
admin console, automatic Let's Encrypt certificates, and Prometheus /
OpenTelemetry observability.

This repository publishes the **prebuilt binaries**. The source code is
private.

![The traffic map in the admin console: live request origins drawn as arcs to the server, with blocked attacks in red](screenshots/traffic-map.gif)

*The traffic map: every request draws an arc from where it came from. In the
next release, attacks blocked by the new firewall show in red.*

> **Naming:** the project was renamed from *rngix* to *rginx*. Releases up to
> and including **v0.6.0** still ship a binary called `rngix` and an example
> config called `rngix.example.yaml`, so the commands below use `rngix`. Later
> releases use `rginx`, and an existing `rngix.yaml` keeps working.

- [Download](#download)
- [Quick start](#quick-start)
- [Features](#features)
- [Screenshots](#screenshots)
- [How to use](#how-to-use)
  - [Configuration basics](#configuration-basics)
  - [Static files, proxying and fixed responses](#static-files-proxying-and-fixed-responses)
  - [Upstreams and load balancing](#upstreams-and-load-balancing)
  - [TLS, HTTP/2 and HTTP/3](#tls-http2-and-http3)
  - [Automatic certificates (Let's Encrypt)](#automatic-certificates-lets-encrypt)
  - [Per-location settings](#per-location-settings)
  - [Rate limiting](#rate-limiting)
  - [Concurrency limiting](#concurrency-limiting)
  - [Running behind another proxy or CDN](#running-behind-another-proxy-or-cdn)
  - [Logs](#logs)
  - [Admin console](#admin-console)
  - [Traffic map](#traffic-map)
  - [Prometheus metrics](#prometheus-metrics)
  - [OpenTelemetry](#opentelemetry)
  - [Reloading without downtime](#reloading-without-downtime)
  - [Running as a service (Linux)](#running-as-a-service-linux)
- [Coming in the next release](#coming-in-the-next-release)

## Download

Get the latest build from the
[Releases page](https://github.com/rginx-io/releases/releases/latest):

| Platform | File |
|---|---|
| Linux x86_64 | `…-linux-<version>-x86_64.tar.gz` |
| Windows x86_64 | `…-windows-<version>-x86_64.zip` |

Each archive holds the binary, a commented example config and the full
reference manual (`README.md`). Every archive has a `.sha256` file next to
it. Check it before you run the binary:

```bash
# Linux
sha256sum -c rngix-linux-v0.6.0-x86_64.tar.gz.sha256
```

```powershell
# Windows: compare with the hash in the .sha256 file
(Get-FileHash .\rngix-windows-v0.6.0-x86_64.zip -Algorithm SHA256).Hash.ToLower()
```

## Quick start

**Linux**

```bash
tar xzf rngix-linux-v0.6.0-x86_64.tar.gz
cd rngix-linux-v0.6.0-x86_64
./rngix check-config -c rngix.example.yaml   # validate, like nginx -t
./rngix run -c rngix.example.yaml            # run in the foreground
```

**Windows (PowerShell)**

```powershell
Expand-Archive .\rngix-windows-v0.6.0-x86_64.zip -DestinationPath .
cd .\rngix-windows-v0.6.0-x86_64
.\rngix.exe check-config -c rngix.example.yaml
.\rngix.exe run -c rngix.example.yaml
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

Copy it to `rngix.yaml`, edit it, and run `rngix run`. Without `-c`, the
binary looks for `rngix.yaml` in the current directory.

### CLI

| Command | What it does |
|---|---|
| `rngix run -c <config>` | Run the server in the foreground |
| `rngix check-config -c <config>` | Validate the config and exit without binding any ports |
| `rngix reload -c <config>` | Tell the running instance that uses that config file to reload it, without downtime |
| `rngix hash-password` | Read a password from stdin and print its argon2 hash for the admin console |

## Features

**Serving and proxying**
- Virtual servers: several `listen` addresses, and `server_names` with exact
  and `*.suffix` wildcard matching (nginx precedence).
- Locations: exact (`= /path`) and longest-prefix match. Each location
  serves static files, proxies to an upstream, or returns a fixed response.
- Static files with MIME types, `Last-Modified` / `If-Modified-Since` (304),
  `index.html` and path-traversal protection.
- Streaming reverse proxy that forwards `X-Forwarded-For`,
  `X-Forwarded-Proto` and `Host`, with per-location connect and read
  timeouts.
- Upstream pools with **round-robin** (smooth weighted) or **least-connections**
  balancing, per-peer weights, passive health checks (`max_fails` /
  `fail_timeout`), and failover for GET/HEAD requests.

**TLS and protocols**
- rustls TLS termination with SNI certificate selection.
- **HTTP/2** via ALPN (on by default) and opt-in **HTTP/3** over QUIC.
- **Automatic certificates** from Let's Encrypt (ACME HTTP-01): issued in the
  background, renewed 30 days before expiry, hot-swapped without a restart.

**Traffic control** (per server or location, with inheritance)
- Gzip compression.
- Request body size limit (413).
- Rate limiting: a token bucket per client IP or per header, returning 429
  with `Retry-After`.
- Concurrency limiting: in-flight requests per client IP or header, returning
  503. It also protects against slow clients.
- Real client IP behind CDNs and load balancers, through `trusted_proxies`
  (safe against spoofed headers).

**Operations**
- Zero-downtime `reload`: the config swaps atomically, listeners change
  without dropping connections, and a reload that fails rolls back.
- Access log in native or **W3C Extended** format, an error log, and an
  `X-Request-Id` on every response.
- **Prometheus** `/metrics` and **OpenTelemetry** (OTLP) export of traces,
  metrics and logs.

**Admin console** (optional, on its own port)
- A live dashboard with uptime, upstream health and request rates by status
  class, streamed in real time.
- A world **traffic map** of live request origins (needs a GeoLite2 database
  that you supply).
- A raw YAML **config editor** with validation, autocompletion, a backup and
  automatic rollback.
- Forms for **upstreams** and **certificates** (ACME account, status,
  "Renew now", add an ACME server).

## Screenshots

These come from the current development build running with sample traffic.
Some pages (sign-in, Settings, Protection, themes) arrive in the
[next release](#coming-in-the-next-release).

<table>
<tr>
<td width="50%"><b>Dashboard</b>: health, uptime and live request rates<br>
<img src="screenshots/dashboard.gif" alt="Dashboard with live sparklines of 2xx, 4xx and 5xx responses per second"></td>
<td width="50%"><b>Sign-in page</b><br>
<img src="screenshots/login.gif" alt="Sign-in page next to an animated globe"></td>
</tr>
<tr>
<td><b>Upstreams</b>: pools, peers and live health<br>
<a href="screenshots/upstreams.png"><img src="screenshots/upstreams.png" alt="Upstreams page with two pools, one peer down"></a></td>
<td><b>Add proxy host</b>: domain, backend and TLS in one dialog<br>
<a href="screenshots/add-proxy-host.png"><img src="screenshots/add-proxy-host.png" alt="Add proxy host dialog"></a></td>
</tr>
<tr>
<td><b>Protection</b>: each attack detector set to allow, block or ban<br>
<a href="screenshots/protection.png"><img src="screenshots/protection.png" alt="Protection page with per-attack toggles"></a></td>
<td><b>Protection events</b>: what was blocked, from where, and why<br>
<a href="screenshots/protection-events.png"><img src="screenshots/protection-events.png" alt="Table of blocked requests with country, attack type and matched pattern"></a></td>
</tr>
<tr>
<td><b>Settings</b>: servers, zones and ACME accounts, reviewed as a diff before applying<br>
<a href="screenshots/settings.png"><img src="screenshots/settings.png" alt="Settings page listing three servers"></a></td>
<td><b>Config editor</b>: raw YAML with Check and Apply &amp; reload<br>
<a href="screenshots/editor.png"><img src="screenshots/editor.png" alt="YAML config editor"></a></td>
</tr>
<tr>
<td><b>Certificates</b><br>
<a href="screenshots/certificates.png"><img src="screenshots/certificates.png" alt="Certificates page"></a></td>
<td><b>Light theme</b><br>
<a href="screenshots/dashboard-light.png"><img src="screenshots/dashboard-light.png" alt="Dashboard in the light theme"></a></td>
</tr>
</table>

## How to use

### Configuration basics

Everything lives in one YAML file. Run `rngix check-config -c <file>` after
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

### TLS, HTTP/2 and HTTP/3

```yaml
servers:
  - listen: ["0.0.0.0:443"]
    server_names: [example.com]
    tls:
      cert: /etc/rngix/example.com/fullchain.pem
      key: /etc/rngix/example.com/privkey.pem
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
remain. HTTP-01 can't prove wildcards, so use exact names only.

### Per-location settings

Gzip, body size, rate limits and concurrency limits cascade from `defaults`
to each server's `settings` to each location's `settings`. The closest scope
wins, field by field:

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

### Running behind another proxy or CDN

List the proxies you trust, and rngix takes the real client IP from
`X-Forwarded-For`. Rate limits, concurrency limits and the map then use that
IP. Untrusted peers can't spoof it.

```yaml
trusted_proxies: ["10.0.0.0/8", "203.0.113.7"]
```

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
   printf 'your-password' | ./rngix hash-password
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

3. Open `http://127.0.0.1:9090` and sign in. v0.6.0 uses HTTP Basic auth; the
   next release adds a sign-in page.

Keep the console on loopback, or behind a VPN or firewall. Edits made in the
console are validated first, written atomically with a `.bak` copy, and
rolled back automatically if the reload fails. The file on disk is always
your recovery path.

### Traffic map

Download the free MaxMind **GeoLite2-City** database (registration
required; its license doesn't allow bundling it), then:

```yaml
geoip:
  database: /path/to/GeoLite2-City.mmdb
```

Client IPs are resolved on the server. Only coordinates and labels reach
the browser.

![Traffic map with arcs from the busiest origins and a list of top origins per minute](screenshots/map.png)

Below the map, **Top origins** ranks the busiest cities over the last
minute. From the next release, `geoip.home: { lat, lon }` places your server
on the map; v0.6.0 rejects that key.

### Prometheus metrics

`GET /metrics` on the admin listener, with the admin credentials:

```yaml
scrape_configs:
  - job_name: rngix
    metrics_path: /metrics
    basic_auth: { username: admin, password: your-password }
    static_configs:
      - targets: ["127.0.0.1:9090"]
```

Series include requests by status class, request and upstream latency
histograms, active connections, uptime and build info.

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
./rngix reload -c rngix.yaml
```

The running instance validates the new file, swaps it in atomically, opens
or closes listeners as needed, and keeps in-flight requests running. An
invalid file leaves the old config in place.

### Running as a service (Linux)

```ini
# /etc/systemd/system/rngix.service
[Unit]
Description=rngix reverse proxy
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/rngix run -c /etc/rngix/rngix.yaml
ExecReload=/usr/local/bin/rngix reload -c /etc/rngix/rngix.yaml
WorkingDirectory=/etc/rngix
User=rngix
AmbientCapabilities=CAP_NET_BIND_SERVICE   # bind 80/443 without root
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rngix
sudo systemctl reload rngix                # after editing the config
```

## Coming in the next release

These are finished and waiting for the next release:

- **Sign-in page** for the admin console: sessions, "Remember me", sign out.
- **Settings page** to edit servers, locations, zones and ACME accounts with
  a review-before-apply diff. **Add proxy host** sets up a domain, backend and
  TLS in one dialog.
- **Protection (WAF)**: 14 attack detectors, including SQL injection, XSS,
  command and code injection, SSRF, SSTI and file upload. Each can detect,
  block, or ban the client IP. A Protection page lists events and bans, and
  attacks show on the traffic map.
- **Themes** for the admin console.

In development:

- Upstreams over **HTTPS**, **HTTP/2**, h2c and **gRPC**, with certificate
  verification, custom CAs and client certificates.
- **WebSocket** proxying.
- **Access lists**: IP allow/deny rules and Basic-auth users per site.
- **Asset cache** for static files from upstreams, with purge from the console.
- An **update check** on the console's About page.
