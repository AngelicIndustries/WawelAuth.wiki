The Wawel Auth server module allows to configure accepted auth providers, and also to self-host a provider on the local game server.
It provides an admin web UI to manage Wawel Auth configuration, as well as `server.properties`. It also provides a configurable public static website.

The following conditions have to be met for the server module to run:
* The server module ha to be enabled in `server.json` (`wawelAuthEnabled=true`)
* The server must be in online mode
* [`publicBaseUrl`](publicBaseUrl) must be configured

Once [`publicBaseUrl`](publicBaseUrl) is configured, the rest of Wawel Auth's public HTTP layout is controlled by a small set of path settings. These decide where the auth API is mounted, where the public website is served, and where the website reads public server information from.

## `apiRoot`

`apiRoot` is the relative path under [`publicBaseUrl`](publicBaseUrl) where the Yggdrasil/auth API is mounted.

For example, if `publicBaseUrl = "play.example.com:25565"` and `apiRoot = "auth"`, the effective API root becomes `http://play.example.com:25565/auth`.

`apiRoot` must be a relative path such as `auth` or `auth/v2`. It must not be configured as a full URL. If it is left empty, the auth API is mounted directly at the base URL root.

## `publicPagePath`

`publicPagePath` is the mount path of the [public static website](Static-Site) served by Wawel Auth.

If it is set to `/`, the website is served from the root of the public HTTP server. If it is set to something like `/info`, the website moves there instead, if you wish to keep the root path free for something else.

## `publicInfoApiPath`

`publicInfoApiPath` is the path of the [public JSON endpoint](JSON-API) used by the bundled landing page to display server information.

By default, it is a relative path, so it is resolved under `publicPagePath`. For example, with `publicPagePath = "/"` and `publicInfoApiPath = "__server-info"`, the endpoint is served at `/__server-info`. If `publicPagePath = "/info"`, the same setting becomes `/info/__server-info`.

Set `publicInfoApiPath` to an empty string to disable it.

> [!IMPORTANT]
> Make sure that `apiRoot` and `publicPagePath` do not conflict.
