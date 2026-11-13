# `publicBaseUrl`

`publicBaseUrl` is the public-facing base URL of the Wawel Auth HTTP server.

It is the origin that clients and browsers should use to reach Wawel Auth. In a typical setup, this is the same host and port as the game server. `publicBaseUrl` without a scheme is normalized to `http://...`. `publicBaseUrl` can be an IP address.

Example: `play.example.com:25565`

The following variables are appended to it, in order to expose different services:
* `apiRoot`: API paths used by the Yggdrasil protocol.
* `publicPagePath`: Public website of the server.
* `publicInfoApiPath`: URL that exposes live information for the public website (like the player count).

The [admin web UI](Admin-Panel) is mounted at `/admin`.

For login, use the HTTPS form of the same host and port:
* `https://your-host:your-port/admin`

If `publicBaseUrl` uses plain HTTP, `<publicBaseUrl>/admin` can still load the UI and bootstrap/status data, but admin login requires HTTPS.

> [!TIP]
> When `publicBaseUrl` is configured, Wawel Auth automatically adds the host from the effective API root to `skinDomains` at runtime.

> [!TIP]
> Use `http://localhost:25565` for a local testing setup.

> [!NOTE]
> Same-port HTTPS works with IP-only hosts too. The certificate is self-signed, so verify its SHA-256 fingerprint when accepting the browser warning.

> [!NOTE]
> For CI smoke tests only (GT:NH buildscript CI), missing `publicBaseUrl` is bypassed when `WAWELAUTH_CI` or `GITHUB_ACTIONS` is truthy.

## Players who can't reach `publicBaseUrl`

Some players join the game by another address than `publicBaseUrl`, and can't reach `publicBaseUrl` at all. A common case is the server owner playing from inside the server's own network, or over a VPN such as WireGuard, while `publicBaseUrl` names the public address, which many routers don't loop back.

Wawel Auth serves its web API on the game port, so the client then retries through the address the player joined with, and keeps using it for the rest of the session. The first request waits for one timeout; after that, skins, logins and joins work as usual. The client log notes it once: `A server's advertised Wawel Auth address didn't answer (...), using the address it was joined with`.

## `illegal IPv4 address`

Forge runs Minecraft with a security manager, and with it Java refuses web requests to a host whose last dot-separated part is a number but which isn't a valid IPv4 address. The request then fails with `illegal IPv4 address`. Common causes:
* A trailing dot: `1.2.3.4.` or `example.com.`
* A part over 255: `203.0.113.300`
* Too many parts: `1.2.3.4.5`
* A host name ending in a number: `play.server.2`

Wawel Auth checks `publicBaseUrl` and the fallback servers' URLs when the server starts, and the providers' URLs when the client starts, and logs a warning naming the setting and the reason. The address is only described by its shape, digits as `N` and letters as `a`, so the log can be shared without it.
