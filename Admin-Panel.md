Wawel Auth provides a built-in admin web UI for server administration.

<img width="3010" height="1794" alt="image" src="https://github.com/user-attachments/assets/e7eca700-dad1-42b5-a69a-222bed231a2a" />

When enabled, it is available at:
* `<publicBaseUrl>/admin`

The admin panel is enabled/disabled by `server.admin.enabled` (`server.json`).

The admin login token is resolved in this order:
* `server.admin.tokenEnvVar`, if that environment variable is set and non-empty
* otherwise `server.admin.token`

The default environment variable name is `WAWELAUTH_ADMIN_TOKEN`.

If the request is not detected as HTTPS, the login payload must be encrypted with the server's RSA public key before being sent. The bundled admin UI handles this automatically.

> [!NOTE]
> Your browser might not support the required crypto libraries, if http mode is used.

## Management capabilities

The admin UI can manage:
* Local Wawel Auth users and profiles
* Password resets
* Texture resets
* Invites
* Fallback-provider profile resolution
* Whitelist entries
* Op entries
* `server.json`
* `server.properties`

It also displays server stats:
* User count
* Profile count
* Token count
* Invite count
* Database size
* Texture storage size

> [!NOTE]
> Most `server.properties` changes require a server restart.