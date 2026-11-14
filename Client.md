The Wawel Auth client module provides account management, per-server account binding, and skins for every player from their own provider:
* Modern 64x64 and HD skins and capes
* Animated capes (exclusively for Wawel Auth local accounts)

It allows to keep multiple accounts and connect to multiple auth providers simultaneously.

> [!NOTE]
> Wawel Auth no longer handles modern skin rendering, such as slim arms, outer skin layers on the body and limbs, or 3D skin layers. For a better experience, use it alongside SimpleSkinBackport, Ears, or Salamander. See [Skin rendering](Skin-Rendering).

<img width="850" height="546" alt="image" src="https://github.com/user-attachments/assets/8cef9bf4-7940-48ea-88d2-bca3b671768e" />

> [!NOTE]
> Besides UniMixins and AngelLib, client Wawel Auth also depends on ModularUI2.

<img width="109" height="49" alt="image" src="https://github.com/user-attachments/assets/e7b51fcb-7b98-4e16-b106-b621cd234275" />
The account manager can be opened from Wawel Auth's logo at the top right of the multiplayer and singleplayer screens. A keybind is also available, but is unbound by default. Hovering the logo in the top right corner of its preview shows the installed Wawel Auth version.

> [!TIP]
> On modern Java, skin and cape files can be dragged and dropped.

<img width="500" height="195" alt="image" src="https://github.com/user-attachments/assets/6898bcd8-7f55-47df-b1a4-662f5680bfef" />

## Providers

Built-in providers available by default:
* Microsoft
* Ely.by
* LittleSkin
* Offline

These entries cannot be removed from the account manager, but a proxy can be configured for each of them.
Remote built-in provider definitions are seeded to `default-providers/*.json` in the active client data config directory (`microsoft.json`, `elyby.json`, `littleskin.json`). With shared client data enabled, this directory is shared between instances. If `local.json` sets `useOsConfigDir=false`, it lives under `config/wawelauth/default-providers/` instead. Edit those files and restart the client to change auth/session/services endpoints, Microsoft login endpoints, skin domains, or provider public keys. This is mainly useful if a future provider-side endpoint change needs to be handled before a Wawel Auth update is available. Edited files are kept; files nobody edited are replaced when a Wawel Auth update ships a newer version of them. To go back to the shipped version, delete the file and restart.

<img width="850" height="546" alt="image" src="https://github.com/user-attachments/assets/54e27726-0368-4cdf-a3ef-6206043f6eb2" />

Microsoft only supports OAuth login. Ely.by and LittleSkin support username/password login, and OAuth as well.

<img width="305" height="236" alt="image" src="https://github.com/user-attachments/assets/3e4ec6d9-22e0-4bc6-89b0-f44db3abde44" />

Any Yggdrasil / authlib-injector provider can also be added manually by URL.

If a server advertises local Wawel Auth support, the `Manage Local Auth...` button opens the regular account manager focused on that server's local provider. `Trust & Refresh` trusts the server's advertised auth key and updates saved provider metadata after the server changes address, certificate, or public provider information. Local providers also expose their public key fingerprint, which can be verified against a fingerprint published by the server owner through a trusted channel. The same server can also be added manually as a normal provider if desired.

## Accounts

Each provider can store any amount of accounts.

`Offline` is a special built-in provider. It does not authenticate against a remote service, and uses the vanilla offline UUID for the chosen name. A skin and cape can still be set for it.

### Launcher session import

On startup, Wawel Auth detects the account the launcher started the game with and offers to import it into the account manager. It recognizes:
* Microsoft accounts.
* Accounts on authlib-injector providers, as used by HMCL, PCL and similar launchers, also when the launcher gives a short address such as `ely.by` or `littleskin.cn`.
* Ely.by accounts from launchers that ship Ely.by's own authlib, such as Legacy Launcher and PineconeMC.

The account's provider has to be one of the configured providers. The built-in Microsoft, Ely.by and LittleSkin providers are always there.

After an import, a toast with the account's face slides in at the top right. Clicking it opens the account manager on that account.

An imported account uses the launcher's own session. Wawel Auth never refreshes or ends that session, so the launcher stays signed in, also when the account is removed from Wawel Auth. When the session expires, the next start from the launcher brings a fresh one. An account signed into in Wawel Auth itself is never replaced by the launcher's session.

Choosing `Don't ask again` for a detected launcher account stores that suppression in `launcher_import_suppression.json`.

To import without asking, for example in a modpack for players who shouldn't have to deal with Wawel Auth, set `importWithoutAsking` in [`wawelauth.cfg`](#configwawelauthwawelauthcfg).

> [!NOTE]
> The CurseForge build can't import launcher sessions, because CurseForge doesn't allow it.

## Per-server account bindings

Wawel Auth can remember which account should be used for a specific multiplayer server entry.

These bindings are stored with the server entry itself, so different servers can automatically use different accounts.

If a server has no account bound, Wawel Auth picks one for that connection, without saving a binding:
* the account the launcher started the game with, when the server accepts it or doesn't run Wawel Auth;
* otherwise the only saved account the server accepts.

The server list shows that account's face, faded, next to the castle icon, and hovering it tells which of the two applied. If neither applies but you have accounts the server accepts, joining first asks which one to use and binds it to the server.

Singleplayer works the same way, per world: see below.

Stale bindings are cleaned automatically if the linked account no longer exists.

To bind an account to a server, manage local accounts (if applicable), or set a server proxy, use the little castle icon for the target server. Shift-clicking the castle on a Wawel Auth-enabled server jumps directly to that server's local provider in the regular account manager:
<img width="35" height="35" alt="image" src="https://github.com/user-attachments/assets/8004e87e-6b77-42ac-972d-c365001e75d0" />

<img width="850" height="546" alt="image" src="https://github.com/user-attachments/assets/d5f70f19-5563-475e-9b1d-4663027bac64" />


## Singleplayer worlds and LAN

Each world in the world list has a face at its right edge: the account the world is played with, its own if it has one, otherwise the account the launcher started the game with (or a singleplayer default chosen with the `Account` button older versions had). Clicking the face opens the world's account picker; shift-clicking the face of the world's own account drops it. Shift-clicking the face of a world that uses the old singleplayer default makes that world stop using it, and play as the account the launcher started the game with; other worlds keep the default. The world creation screen has the same face beside the world name, for the account a new world starts with. Each account keeps its own inventory and position in a world.

Wawel Auth's logo at the top right of the world list opens the account manager, as in the server list.

A world's own account is stored in the world's folder (`saves/<world>/wawelauth/world.json`) by provider and UUID, so a copied world finds the same account on another computer.

When a world is opened to LAN (or shared through a relay such as e4mc), Wawel Auth checks joining players with its providers, the way a Wawel Auth server checks them with its fallback providers, and tells every player which provider each player is from, so everyone sees everyone's skins. No web API or port forwarding is involved.

`LAN Access...` in the world's account picker and on the Open to LAN screen lists the providers:
* the providers Wawel Auth ships, and those a pack adds to `default-providers`, start ticked;
* providers a player added start unticked.

The host isn't checked, since they join through the game itself, so they can refuse players of their own provider.

Players none of the ticked providers verifies are turned away, with a message listing the providers the world takes. Ticking `Allow offline players` lets them in the way vanilla LAN worlds do: as offline players, without their skin, and as a separate player from their real account. A player with the same name or account as one already playing is always turned away.

The LAN world also answers the server list's ping as a Wawel Auth server, so a world added to the server list (as e4mc's address is) shows the castle and picks an accepted account like a server does.

Once the world is open, the pause menu's `Open to LAN` button becomes `Manage LAN`:
* the port, and e4mc's address with a button to copy it;
* the game mode and cheats of players who join from then on. Players keep what they joined with: commands go to players who join while cheats are on, until they leave;
* `LAN Access...`;
* `Stop LAN World`, which sends joined players back with a message, ends e4mc's session and closes the world to LAN. It can be opened again.

By default, accounts and most of the client configuration live in a folder outside of the Minecraft installation, shared between all instances. The shared folder can be opened with the folder button at the bottom left of the account manager's player preview.

## Files and configuration
Shared folder locations per OS:
* Linux: `$XDG_DATA_HOME/wawelauth/` or `~/.local/share/wawelauth/`
* macOS: `~/Library/Application Support/wawelauth/`
* Windows: `%APPDATA%/wawelauth/`

A minimal set of settings that make sense to be kept local can be found in `config/wawelauth/`.

If `local.json` sets `useOsConfigDir=false`, all client data is kept locally.

The main client-side files are:
* `local.json` (local, as name implies)
* `default-providers/*.json` (shared by default)
* `accounts.db` (shared by default)
* `launcher_import_suppression.json` (shared by default)
* `config/wawelauth/wawelauth.cfg` (local Minecraft config)

### `local.json`

Contains the following fields:
* `debugMode`: enables verbose client-side logging.
* `useOsConfigDir`

### `config/wawelauth/wawelauth.cfg`

Client UI and rendering options are stored in `config/wawelauth/wawelauth.cfg`.

The `client` category controls account manager provider defaults and cosmetic provider action restrictions:
* `defaultProvider`
* `disableSkinUpload`
* `disableCapeUpload`
* `disableTextureReset`
* `disableCredentials`

`defaultProvider` is the name of the auth provider auto-selected when no provider is already selected.

The `disable*` fields are regex lists matched against provider name or API root. They are meant to hide provider actions that are known not to work cleanly. These are cosmetic UI restrictions, not hard security rules.

`disableCredentials` hides the credential management button for matching providers. By default it matches Mojang, Ely.by, and LittleSkin.

The `launcherimport` category has one option:
* `importWithoutAsking`: add the account the launcher started the game with without asking (default `false`). For modpacks: players then join servers that accept that account, such as a Microsoft or Ely.by account, without opening Wawel Auth. Not present in the CurseForge build.

The skin layer settings moved to Salamander's config, `config/salamander/salamander.cfg`. Salamander carries Wawel Auth's old `skinlayers3d` settings over once.

### `accounts.db`

`accounts.db` is the client's SQLite database.

It stores saved providers and saved accounts.
