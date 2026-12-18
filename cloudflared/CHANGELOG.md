<!-- https://developers.home-assistant.io/docs/add-ons/presentation#keeping-a-changelog -->

## 2026.12.1

Routine update, no action needed.

- Bump cloudflared to 2026.12.2, which includes:
  - Dependency hardening: built with Go 1.27.5 and `golang.org/x/net` 0.64.0, fixing six Go standard-library advisories (GO-2026-7037, GO-2026-7038, GO-2026-7039, GO-2026-7049, GO-2026-7051, GO-2026-7052). Typical Home Assistant setups are not affected in any practical way: the add-on does not route through an HTTPS proxy, its hostnames come from your Cloudflare dashboard, and the remaining findings could at most slow cloudflared down with crafted requests
  - New startup step (TUN-11524, TUN-11525): before connecting, cloudflared may now fetch its connection settings from Cloudflare. Cloudflare enables this gradually per account, so your startup log may show extra bootstrap lines after a restart; no configuration change is needed
  - cloudflared now uses Cloudflare's own fork of its QUIC library (TUN-11518), the default transport for the tunnel
  - Connections to Cloudflare's network now require TLS 1.3 (TUN-11733); Cloudflare already supports it, and the connection from cloudflared to Home Assistant is unchanged

## 2026.12.0

Routine update, no action needed.

- Bump cloudflared to 2026.12.0, which includes:
  - Dependency hardening: `gobwas/ws` bumped to 1.5.0, fixing an out-of-memory crash triggered by oversized WebSocket frames (GO-2026-6940). Typical Home Assistant setups are not affected: the vulnerable code only handles public hostnames that point to non-HTTP services (`tcp://`, `ssh://`, `rdp://`). Your regular `http://` hostname for Home Assistant, WebSockets included, does not use it
  - Clear error when the tunnel has reached its connection limit (TUN-11063): cloudflared now logs `RateLimitExceeded: tunnel connection limit exceeded` and stops retrying instead of looping. This can only happen if many connectors share the same tunnel token
  - Completes the region-change handling from 2026.11.1 (TUN-11062); only relevant for accounts using Cloudflare's regional services

## 2026.11.2

Routine update, no action needed.

- Bump cloudflared to 2026.11.2, which includes:
  - Dependency hardening: `golang.org/x/net` and `golang.org/x/crypto` bumped to clear scanner findings (CVE-2026-78661, CVE-2026-97045, GO-2026-5932). Typical Home Assistant setups are not affected: the findings are in HTML parsing and OpenPGP code that cloudflared does not use
  - Fix a rare decoding error when the start of a tunnel stream arrives split across packets (TUN-11362); it has not been seen with the standard cloudflared connector, so no visible change is expected

## 2026.11.1

Routine update, no action needed.

- Bump cloudflared to 2026.11.1, which includes:
  - Dependency hardening: OpenTelemetry bumped to 1.47.0, fixing CVE-2026-128085 (VULN-187395). Typical Home Assistant setups are not affected: the add-on does not configure tracing
  - Reconnect cleanly when the account region changes (TUN-11062); only relevant for accounts using Cloudflare's regional services

## 2026.11.0

- Bump cloudflared to 2026.11.0, which includes:
  - Hardening of path matching for tunnels that mix Access-protected and public paths on the same hostname (VULN-170057); typical Home Assistant setups are not affected
  - Built with Go 1.27.4

## 2026.10.3

- Bump cloudflared to 2026.10.7, which includes:
  - Security fix: bump go-jose to v4.1.6 (VULN-184686)
  - Fix a regression limiting concurrent HTTP/2 streams (TUN-11058)

## 2026.10.2

- Bump cloudflared to 2026.10.5
- Log the cloudflared version at startup
- Pass the tunnel token via the `TUNNEL_TOKEN` environment variable instead of the command line, so it is not visible in the process list

## 2026.10.1

- Bump cloudflared to 2026.10.4, which includes security fixes:
  - Metrics server no longer exposes `/debug/vars`, which could leak the tunnel token to local processes (VULN-176088)
  - Built with Go 1.27.3, including the fix for GO-2026-6600

## 2026.10.0

- Bump cloudflared to 2026.10.0

## 2026.9.0

- Map the app configuration folder read-only at `/config`, so a private CA certificate can be referenced by the Cloudflare Tunnel "CA Pool" origin setting (no change for existing setups)

## 2026.8.0

- Bump cloudflared to 2026.8.3

## 2026.7.0

- Bump cloudflared to 2026.7.3

## 2026.5.0

- Bump cloudflared to 2026.5.1

## 2026.4.0

- Bump cloudflared to 2026.3.0
- Restrict default workflow permissions in builder workflow (security hardening)

## 2026.2.2

- Disable AppArmor profile to fix boot loop / segfault (issue #41)

## 2026.2.1

- Re-enable AppArmor profile with proper cloudflared-specific permissions
- Update documentation to reflect Cloudflare UI navigation changes
- Clean up build configuration

## 2026.2.0

- Bump cloudflared to 2026.2.0
- Drop i386, armhf, and armv7 architecture support (no longer supported by Home Assistant builder)
