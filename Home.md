# Wawel Auth

### Broad feature overwiew

Wawel Auth is a Minecraft `1.7.10` Forge mod that combines:

* A client-side account manager for multiple authentication providers, which can take over the account the launcher started the game with.
* A server-side Yggdrasil-compatible auth/session/profile/skin service.
* Allowing to enable any Yggdrasil-compatible provider on the server.
* Skins and capes for every player from their own provider, HD skins and animated capes included. Modern skin rendering (slim arms, 3D skin layers) comes from SimpleSkinBackport, Ears, or Salamander alongside it; see [Skin rendering](Skin-Rendering).
* A server admin web UI and a customizable public server landing page.

Wawel Auth can be installed on the server, client, or both.

### Dependencies

* UniMixins [required]
* AngelLib [required]
* ModularUI2 [required on client]

Each release also includes `slim` jars. They do not ship `sqlite-jdbc` or Bouncy Castle and download them at startup instead.

### Articles

* [Client setup and configuration](Client)
* [Server setup and configuration](Server)
* [Auth providers](Providers)
* [Skin rendering](Skin-Rendering)
* [Compatibility](Compatibility)
