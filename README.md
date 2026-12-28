# OvenPress NoBot

A lightweight, self-hosted reverse-proxy firewall and bot-mitigation gateway written in Go (based on [go-away](https://git.gammaspectra.live/git/go-away)).

**NoBot** sits between the Internet (or your upstream proxy/CDN) and your web backends (WordPress, apps, APIs, static sites). It inspects incoming requests with fast [CEL](https://cel.dev/) rules and applies surgical actions—passing legitimate users and verified crawlers while challenging, rate-controlling, or dropping scrapers and vulnerability probes.

---

## Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
  - [Build from Source](#build-from-source)
  - [Run from Command Line](#run-from-command-line)
  - [Run with Docker](#run-with-docker)
  - [Configuration File](#configuration-file)
  - [CLI Flags Reference](#cli-flags-reference)
- [Writing Policies & Rules](#writing-policies--rules)
  - [Policy Structure](#policy-structure)
  - [CEL Variables & Functions](#cel-variables--functions)
  - [Rule Actions](#rule-actions)
  - [Common Rule Examples](#common-rule-examples)
  - [Response-Time Protection](#response-time-protection)
- [Challenges & Templates](#challenges--templates)
  - [Available Challenges](#available-challenges)
  - [Challenge Templates](#challenge-templates)
- [How to Add Bots & Snippets](#how-to-add-bots--snippets)
  - [Included Bot Snippets](#included-bot-snippets)
  - [Creating a New Bot Snippet](#creating-a-new-bot-snippet)
  - [Enabling a Bot in Your Policy](#enabling-a-bot-in-your-policy)
- [Operations, Logging & Monitoring](#operations-logging--monitoring)
- [Credits & License](#credits--license)

---

## Features

- **Expressive CEL Rule Engine** — Match requests by path, method, host, query parameters, headers, User-Agent, CIDR/network lists, GeoIP country, and TLS fingerprints (`JA3N` / `JA4`).
- **Multi-Tier Challenges** — Combine invisible/non-JS checks (`cookie`, `preload-link`, `header-refresh`, `meta-refresh`, `resource-load`), JavaScript/WASM Proof-of-Work (`js-pow-sha256`), DNSBL lookups, and interactive SVG `captcha` challenges (great for login pages like `/wp-login.php`).
- **Customizable Challenge UI** — Ships with four built-in templates (`anubis`, `forgejo`, `minimal`, and silent `nodisplay`), plus custom logos, themes, footer links, and full string overrides.
- **Verified Bot Snippets** — Modular YAML snippets in `examples/snippets/` verify search engines, AI crawlers, uptime monitors, and WordPress services against their official IP ranges (via JSON `jq-path`, `regex`, static `prefixes`, or `ASN`).
- **GeoIP Country Matching** — Allow, challenge, or block traffic by 2-letter ISO country code or country name using `remoteAddress.country(...)`.
- **Response-Time Abuse Protection** — Tracks cumulative backend response time per IP over a sliding window and revokes challenge cookies when an IP hammers expensive endpoints.
- **Production-Ready Operations** — Structured JSON access logs, Prometheus metrics, `pprof` debug endpoint, zero-downtime `SIGHUP` policy reloads, `--check` config validation, built-in ACME/Let's Encrypt TLS, and PROXY protocol support.

---

## Quick Start

### Build from Source

Requires Go 1.24+.

```bash
git clone <your-repo-url>
cd ovenpress_nobot
go build -o nobot ./cmd/nobot
```

On Windows:

```powershell
go build -o nobot.exe ./cmd/nobot
```

### Run from Command Line

First, validate your policy and snippets without starting the server:

```bash
./nobot --check \
  --backend example.com=http://127.0.0.1:8000 \
  --policy examples/generic_wp.yml \
  --policy-snippets examples/snippets/
```

Then start NoBot:

```bash
./nobot \
  --bind :8080 \
  --backend example.com=http://127.0.0.1:8000 \
  --policy examples/generic_wp.yml \
  --policy-snippets examples/snippets/ \
  --challenge-template nodisplay \
  --client-ip-header CF-Connecting-Ip \
  --backend-ip-header X-Real-IP \
  --access-log /var/log/nobot/access.log
```

> **Tip:** Generate a persistent JWT signing key seed so user challenge cookies survive restarts:
> ```bash
> ./nobot --jwt-private-key-seed generate
> ```
> Pass the output via `GOAWAY_JWT_PRIVATE_KEY_SEED` or `--jwt-private-key-seed`.

### Run with Docker

```bash
docker build -t ovenpress-nobot .

docker run -d --name nobot \
  -p 8080:8080 \
  -v $(pwd)/examples/generic_wp.yml:/policy.yml:ro \
  -e GOAWAY_BACKEND="example.com=http://backend:80" \
  -e GOAWAY_POLICY="/policy.yml" \
  -e GOAWAY_CHALLENGE_TEMPLATE="nodisplay" \
  -e GOAWAY_CLIENT_IP_HEADER="X-Forwarded-For" \
  ovenpress-nobot
```

The container automatically loads the bundled snippets from `/snippets`. You can mount additional snippets and point `GOAWAY_POLICY_SNIPPETS` to them.

### Configuration File

Instead of passing many CLI flags, use `--config config.yml` (see [`examples/config.yml`](examples/config.yml) for a full template):

```yaml
bind:
  address: ":8080"
  network: "tcp"

client-ip-header: "CF-Connecting-Ip"
backend-ip-header: "X-Real-IP"
access-log: "/var/log/nobot/access.log"

challenge-template: "minimal" # anubis, forgejo, minimal, nodisplay
challenge-template-overrides:
  Logo: "/my-logo.png"

backends:
  "example.com":
    url: "http://127.0.0.1:8000"
  "*.example.com":
    url: "http://127.0.0.1:8000"

strings:
  title_challenge: "Verifying your browser..."
```

CLI flags override values set in `config.yml`.

### CLI Flags Reference

| Flag | Default | Description |
| :--- | :--- | :--- |
| `--bind` | `:8080` | Listen address (`:8080`, `127.0.0.1:8080`, or Unix socket path) |
| `--bind-network` | `tcp` | Listener network (`tcp`, `unix`) |
| `--bind-proxy` | `false` | Expect PROXY protocol header from upstream load balancer |
| `--backend` | — | Backend mapping `host=http://upstream:port` (repeatable; supports `*` and `*.domain`) |
| `--config` | — | Path to YAML configuration file (`examples/config.yml`) |
| `--policy` | — | Path to YAML policy file (e.g. `examples/generic_wp.yml`) |
| `--policy-snippets` | — | Directory of reusable YAML snippet files (repeatable) |
| `--challenge-template` | `anubis` | Challenge UI template: `anubis`, `forgejo`, `minimal`, `nodisplay` |
| `--challenge-template-logo` | — | Override template logo URL |
| `--challenge-template-theme` | — | Override template theme (e.g. `forgejo-auto`, `forgejo-dark`, `forgejo-light`) |
| `--path` | `/.well-known/.nobot` | Base URL path where challenge endpoints & assets are served |
| `--client-ip-header` | — | Incoming header containing real client IP (`CF-Connecting-Ip`, `X-Forwarded-For`, `X-Real-Ip`) |
| `--backend-ip-header` | *(same as client)* | Header forwarded to backend with resolved client IP |
| `--access-log` | — | Path to structured JSON access log file |
| `--metrics-bind` | — | Bind address for Prometheus `/metrics` (e.g. `127.0.0.1:9090`) |
| `--debug-bind` | — | Bind address for Go `pprof` (e.g. `127.0.0.1:6060`) |
| `--acme-autocert` | — | Enable automatic HTTPS via ACME (e.g. `letsencrypt`) |
| `--jwt-private-key-seed` | *(random)* | Persistent Ed25519 key seed (or `generate` to print a new one) |
| `--cache` | `<tmp>/go_away_cache` | Cache directory for fetched network lists and ACME certs |
| `--slog-level` | `WARN` | Log level (`DEBUG`, `INFO`, `WARN`, `ERROR`) |
| `--check` | `false` | Validate config & policy, then exit |

---

## Writing Policies & Rules

### Policy Structure

A policy YAML file has five optional top-level sections:

```yaml
networks:                  # Named IP/CIDR/ASN lists (also merged from snippets)
  whitelist:
    - prefixes:
        - "203.0.113.10"
        - "198.51.100.0/24"

challenges:                # Challenge definitions (also merged from snippets)

conditions:                # Reusable CEL expressions, referenced via ($name)
  is-static-asset:
    - 'path.matches("^/(wp-content|wp-includes)/.+\\.(css|js|png|jpg|webp|svg|woff2?)$")'

response_time_protection:  # Optional cumulative backend latency protection
  window: 60s
  limit: 15s
  skip_condition: 'remoteAddress.network("whitelist")'

rules:                     # Evaluated top-to-bottom; first matching terminal action wins
  - name: whitelist-ips
    conditions:
      - 'remoteAddress.network("whitelist")'
    action: pass

  - name: catch-all
    conditions: ['true']
    action: challenge
    settings:
      challenges: [js-pow-sha256]
```

> **Note:** Multiple entries inside a rule's `conditions:` list are combined with **OR** (`||`). Use `&&` inside a single expression when you need **AND**.

### CEL Variables & Functions

Every rule and condition expression has access to:

| Variable / Function | Type | Description |
| :--- | :--- | :--- |
| `path` | `string` | Request URL path (e.g. `"/wp-login.php"`) |
| `host` | `string` | HTTP `Host` header |
| `method` | `string` | HTTP method (`"GET"`, `"POST"`, etc.) |
| `userAgent` | `string` | `User-Agent` header |
| `query` | `map[string]string` | Query string parameters (e.g. `size(query) == 0`, `"s" in query`) |
| `headers` | `map[string]string` | Request headers (e.g. `"Sec-Fetch-Mode" in headers`) |
| `remoteAddress` | `net.IP` | Resolved client IP address |
| `remoteAddress.network(nameOrCIDR)` | `bool` | Checks if client IP belongs to a named network or inline CIDR (`"10.0.0.0/8"`) |
| `remoteAddress.country(codeOrName)` | `bool` | Checks client IP against a 2-letter ISO code or English country name (`"US"`, `"IN"`, `"India"`) |
| `remoteAddress.country([...])` | `bool` | Checks client IP against a list of countries (e.g. `["IN", "IL"]`) |
| `fp.ja3n` / `fp.ja4` | `string` | TLS fingerprints (available when TLS terminates directly on NoBot) |

### Rule Actions

| Action | Behavior |
| :--- | :--- |
| `pass` | Immediately forward the request to the backend |
| `challenge` | Issue configured challenge(s); once passed, forward to the backend |
| `check` | Issue configured challenge(s); once passed, continue evaluating subsequent rules |
| `deny` | Reject the request with a styled error page |
| `block` | Reject the request with an HTTP error status code |
| `code` | Return a specific HTTP status code configured in `settings` |
| `drop` | Immediately close/drop the connection with no HTTP response |
| `proxy` | Proxy to a backend with optional path rewriting |
| `context` | Modify request context options (e.g. `proxy-meta-tags`) and continue |
| `none` | Group child rules (`children:`) without taking an action itself |

### Common Rule Examples

**1. Whitelist trusted IPs:**
```yaml
- name: whitelist-ips
  conditions:
    - 'remoteAddress.network("whitelist")'
  action: pass
```

**2. Allow specific countries (GeoIP):**
```yaml
- name: allow-countries
  conditions:
    - 'remoteAddress.country(["IN", "IL"])'
  action: pass
```

**3. Drop common vulnerability probes silently:**
```yaml
- name: block-probes
  conditions:
    - 'path.matches("(?i)(/\\.env|/\\.git|wp-config\\.php|\\.sql$|phpunit|/\\.aws)")'
  action: drop
```

**4. Protect WordPress login with an interactive CAPTCHA:**
```yaml
- name: wp-login
  conditions:
    - 'path.startsWith("/wp-login.php")'
  action: challenge
  settings:
    challenges: [captcha]
```

**5. Block XML-RPC except for Jetpack:**
```yaml
- name: block-xmlrpc
  conditions:
    - 'path == "/xmlrpc.php" && !remoteAddress.network("jetpack")'
  action: deny
```

See [`examples/generic_wp.yml`](examples/generic_wp.yml) for a complete, ready-to-use WordPress policy.

### Response-Time Protection

To stop scrapers that pass a challenge and then hammer slow PHP/database pages, add `response_time_protection` to your policy:

```yaml
response_time_protection:
  window: 60s
  limit: 15s
  skip_condition: 'remoteAddress.network("whitelist") || ($is-static-asset)'
```

If a single IP accumulates more than `15s` of total backend response time within `60s`, NoBot automatically revokes its challenge cookie and forces re-verification.

---

## Challenges & Templates

### Available Challenges

All standard challenges are pre-defined in `examples/snippets/`:

| Challenge | Snippet | Type | Best For |
| :--- | :--- | :--- | :--- |
| `js-pow-sha256` | `challenge-js-pow-sha256.yml` | JS / WASM Proof-of-Work | General catch-all bot protection (configurable `difficulty`, default `10`) |
| `captcha` | `challenge-captcha.yml` | Interactive SVG CAPTCHA | High-value endpoints like `/wp-login.php`, signup, or checkout forms |
| `cookie` | `challenges-non-js.yml` | Silent HTTP redirect | Lightweight non-JS check |
| `header-refresh` | `challenges-non-js.yml` | HTTP `Refresh` header | Non-JS browsers without visible interstitial |
| `meta-refresh` | `challenges-non-js.yml` | HTML `<meta>` refresh | Basic non-JS browser verification |
| `preload-link` | `challenges-non-js.yml` | HTTP/2 Early Hints `Link` | Transparent check for modern browsers |
| `js-refresh` | `challenge-js-refresh.yml` | Instant JS redirect | Fast JS check without PoW CPU cost |
| `resource-load` | `challenges-non-js.yml` | Random asset load | Verifying full HTML/asset fetching |
| `dnsbl` | `challenge-dnsbl.yml` | DNS blocklist lookup | Checking IPs against spam/abuse DNSBLs |

You can list multiple challenges on a rule (e.g. `challenges: [cookie, js-pow-sha256]`)—if the visitor has already passed any of them, the request goes straight through.

### Challenge Templates

Select a template with `--challenge-template <name>` or `challenge-template:` in `config.yml`:

| Template | Description |
| :--- | :--- |
| `anubis` | Full styled page with logo, status text, "Why am I seeing this?" explanation, and request ID |
| `forgejo` | Styled to blend in with Forgejo/Gitea instances (supports `Theme`: `forgejo-auto`, `forgejo-light`, `forgejo-dark`) |
| `minimal` | Clean white page with only a simple status line (`Loading...`) and CAPTCHA form when needed |
| `nodisplay` | Completely blank screen during JS/PoW calculation (hides `#status` and `#title`), while still showing CAPTCHAs, errors, and `<noscript>` warnings |

---

## How to Add Bots & Snippets

When you pass `--policy-snippets examples/snippets/`, NoBot loads every YAML file in that directory and merges its `networks`, `conditions`, and `challenges` into your policy, making YAML anchors (`*is-bot-...`) and condition templates (`($is-bot-...)`) available automatically.

### Included Bot Snippets

| File | Anchor / Condition | Verification Method |
| :--- | :--- | :--- |
| `bot-googlebot.yml` | `*is-bot-googlebot` | User-Agent + Google `common-crawlers.json` |
| `bot-google-special.yml` | `*is-bot-google-special` | `AdsBot-Google` + Google `special-crawlers.json` |
| `bot-bingbot.yml` | `*is-bot-bingbot` | User-Agent + Bing `bingbot.json` |
| `bot-duckduckbot.yml` | `*is-bot-duckduckbot` | User-Agent + DuckDuckGo IP list |
| `bot-kagibot.yml` | `*is-bot-kagibot` | User-Agent + Kagi IP list |
| `bot-qwantbot.yml` | `*is-bot-qwantbot` | User-Agent + Qwant ASN |
| `bot-yandexbot.yml` | `*is-bot-yandexbot` | User-Agent + Yandex ASN |
| `bot-openai.yml` | `*is-bot-openai` *(plus `-gptbot`, `-searchbot`, `-chatgpt-user`)* | User-Agent + OpenAI `gptbot.json`, `searchbot.json`, `chatgpt-user.json` |
| `bot-jetpack.yml` | `*is-bot-jetpack` | IP-only via Jetpack `ips-v4.json` |
| `bot-managewp.yml` | `*is-bot-managewp` | IP-only via ManageWP live page + static fallback |
| `bot-uptimerobot.yml` | `*is-bot-uptimerobot` | User-Agent + UptimeRobot IPv4/IPv6 list |
| `bot-betterstack.yml` | `*is-bot-betterstack` | BetterStack IP list |

### Creating a New Bot Snippet

Create a new file in `examples/snippets/`, e.g. `examples/snippets/bot-mybot.yml`. You can populate a network in four ways:

#### Option 1: Remote JSON Feed (`url` + `jq-path`)
```yaml
networks:
  mybot:
    - url: https://example.com/bot-ips.json
      jq-path: '(.prefixes[] | select(has("ipv4Prefix")) | .ipv4Prefix), (.prefixes[] | select(has("ipv6Prefix")) | .ipv6Prefix)'

conditions:
  is-bot-mybot:
    - &is-bot-mybot 'userAgent.contains("MyBot") && remoteAddress.network("mybot")'
```

#### Option 2: Plain Text or HTML Page (`url` + `regex`)
The regex must contain a named capture group `(?P<prefix>...)`:
```yaml
networks:
  mybot:
    - url: https://example.com/ips.txt
      regex: "(?P<prefix>[0-9]+\\.[0-9]+\\.[0-9]+\\.[0-9]+(/[0-9]+)?)"

conditions:
  is-bot-mybot:
    - &is-bot-mybot 'remoteAddress.network("mybot")'
```

#### Option 3: Static IPs / CIDRs (`prefixes`)
```yaml
networks:
  mybot:
    - prefixes:
        - "203.0.113.5"
        - "198.51.100.0/24"

conditions:
  is-bot-mybot:
    - &is-bot-mybot 'remoteAddress.network("mybot")'
```

#### Option 4: Autonomous System Number (`asn`)
```yaml
networks:
  mybot:
    - asn: 15169

conditions:
  is-bot-mybot:
    - &is-bot-mybot 'userAgent.contains("MyBot") && remoteAddress.network("mybot")'
```

*(You can combine multiple sources under one network—for example, a live `url` plus a static `prefixes` fallback, as done in `bot-managewp.yml`.)*

### Enabling a Bot in Your Policy

Add the anchor to a `pass` rule (to allow) or `deny`/`drop` rule (to block) in your policy file:

```yaml
  - name: desired-crawlers
    conditions:
      - *is-bot-googlebot
      - *is-bot-bingbot
      - *is-bot-openai
      - *is-bot-mybot
    action: pass
```

Or use the condition template syntax `($is-bot-mybot)` inside a compound CEL expression:

```yaml
  - name: block-training-bots
    conditions:
      - '($is-bot-openai-gptbot)'
    action: deny
```

---

## Operations, Logging & Monitoring

### Zero-Downtime Policy Reload
Send `SIGHUP` to reload your policy and snippets without dropping connections:
```bash
kill -HUP $(pidof nobot)
```
Always test edits first with `./nobot --check ...`.

### Access Logs
Enable `--access-log /var/log/nobot/access.log` (or `access-log:` in `config.yml`) to record one JSON object per request:

```json
{"time":"2026-12-28T08:00:00Z","remote_ip":"203.0.113.42","host":"example.com","method":"GET","path":"/","query":"","status":200,"bytes_sent":14203,"duration_ms":18.42,"user_agent":"Mozilla/5.0 ...","rule":"homesite","action":"PASS"}
```

### Prometheus Metrics & Debug
- `--metrics-bind 127.0.0.1:9090` exposes Prometheus metrics at `http://127.0.0.1:9090/metrics` (rule hits, challenge pass/fail counts, actions).
- `--debug-bind 127.0.0.1:6060` exposes Go `pprof` profiles at `/debug/pprof/`.

### Running Behind Cloudflare / Nginx / Caddy
Always set `--client-ip-header` to the header your upstream proxy sets (e.g. `CF-Connecting-Ip`, `X-Real-IP`, or `X-Forwarded-For`) so IP whitelists, bot verification, and GeoIP rules see the real visitor IP instead of the proxy IP.

---

## Credits & License

OvenPress NoBot is built on [go-away](https://git.gammaspectra.live/git/go-away). See [LICENSE](LICENSE) for license details.
