The Wawel Auth client module provides account management, per-server account binding, and client-side skin rendering improvements.
List of the latter:
* Modern skin format support
* HD skin/cape support
* Animated cape support (exclusively for Wawel Auth local accounts)
* 3D Skin Layers

It allows to keep multiple accounts, connect to multiple auth providers simultaneously, and render modern skins, animated capes, and 3D skin layers.

<img width="850" height="479" alt="image" src="https://github.com/user-attachments/assets/ffbe5c6a-9bff-4040-9d5a-43d64366dedd" />

> [!NOTE]
> Besides UniMixins and FentLib, client Wawel Auth also depends on ModularUI2.

<img width="109" height="49" alt="image" src="https://github.com/user-attachments/assets/e7b51fcb-7b98-4e16-b106-b621cd234275" />
The account manager can be opened from the `Auth` button in the multiplayer screen. A keybind is also available, but is unbound by default.

> [!TIP]
> On modern java, you can drag and drop skin files.
<img width="502" height="197" alt="image" src="https://github.com/user-attachments/assets/9da44f93-3db5-4e9b-be5f-26be5d34cf6f" />

## Providers

Built-in providers available by default:
* Microsoft
* Ely.by
* LittleSkin
* Offline Account

Those can not be modified or removed, but a proxy can be configured for each of them.
<img width="620" height="459" alt="image" src="https://github.com/user-attachments/assets/4fafd4be-f2b9-4b31-969f-e3d0fea27405" />

Microsoft only supports OAuth login. Ely.by and LittleSkin support username/password login, and OAuth as well.
<img width="611" height="472" alt="image" src="https://github.com/user-attachments/assets/3e4ec6d9-22e0-4bc6-89b0-f44db3abde44" />
<img width="475" height="302" alt="image" src="https://github.com/user-attachments/assets/4f034859-96f2-4c10-89d4-a44d8bcb578e" />

Any Yggdrasil / authlib-injector provider can also be added manually by URL.

If a server advertises local Wawel Auth support, the `Manage Local Auth...` button is the quickest way to trust and use that server's local provider. The same server can also be added manually as a normal provider if desired.

## Accounts

Each provider can store any amount of accounts.

`Offline Account` is a special built-in provider. It does not authenticate against a remote service, and uses the vanilla offline UUID for the chosen name. A skin and cape can still be set for it.

## Per-server account bindings

Wawel Auth can remember which account should be used for a specific multiplayer server entry.

These bindings are stored with the server entry itself, so different servers can automatically use different accounts. If no explicit binding exists and the server advertises exactly one matching provider among your saved accounts, Wawel Auth will auto-choose that account for that connection without saving a permanent binding.

Stale bindings are cleaned automatically if the linked account no longer exists.

To bind an account to a server, manage local accounts (if applicable), and set a server proxy, click on the little castle icon for the server of your choice: 
<img width="35" height="35" alt="image" src="https://github.com/user-attachments/assets/8004e87e-6b77-42ac-972d-c365001e75d0" />
<img width="652" height="466" alt="image" src="https://github.com/user-attachments/assets/827a4559-e818-4c9c-bb70-584c104933d1" />

By default, accounts and most of the client configuration live in a folder outside of your Minecraft installation, shared between all instances. Configure your accounts once, use them everywhere. You can easily access the shared folder using this button: 
<img width="46" height="43" alt="image" src="https://github.com/user-attachments/assets/78fb7da0-7f19-4fbe-9ee1-6bb6a3a7cc55" />

## Files and configuration
Shared folder locations per OS:
* Linux: `$XDG_DATA_HOME/wawelauth/` or `~/.local/share/wawelauth/`
* macOS: `~/Library/Application Support/wawelauth/`
* Windows: `%APPDATA%/wawelauth/`

A minimal set of settings that make sense to be kept local can be found in `config/wawelauth/`.

If `local.json` sets `useOsConfigDir=false`, all client data is kept locally.

> [!NOTE]
> Local Wawel Auth accounts, and providers are strictly tied to server entries in `servers.dat`. This is intended and simplifies the implementation a lot.

The main client-side files are:
* `local.json` (local, as name implies)
* `client.json` (shared by default)
* `skinlayers.json` (shared by default)
* `accounts.db` (shared by default)

### `local.json`

Contains the following fields:
* `debugMode`: enables verbose client-side logging.
* `useOsConfigDir`

### `client.json`

`client.json` controls client-side provider defaults and cosmetic UI restrictions.

The available fields are:
* `defaultProvider`
* `disableSkinUpload`
* `disableCapeUpload`
* `disableTextureReset`

`defaultProvider` is the name of the auth provider auto-selected when no provider is already selected.

The `disable*` fields are regex lists matched against provider name or API root. They are meant to hide skin-management actions for providers that do not support them cleanly. These are cosmetic UI restrictions, not hard security rules.

### `skinlayers.json`

`skinlayers.json` controls 3D skin layers behavior.

* Flat skin layer toggles
* 3D skin layer settings
* Per-part 3D enable flags
* Render distance and voxel size settings

### `accounts.db`

`accounts.db` is the client's SQLite database.

It stores saved providers and saved accounts.
