# Wawel Auth

### Broad feature overwiew

Wawel Auth is a Minecraft `1.7.10` Forge mod that combines:

* A client-side account manager for multiple authentication providers.
* A server-side Yggdrasil-compatible auth/session/profile/skin service.
* Allowing to enable any Yggdrasil-compatible provider on the server.
* Client rendering improvements for modern skins, HD skins, animated capes, and 3D skin layers.
* A server admin web UI and a customizable public server landing page.

Wawel Auth can be installed on the server, client, or both.

### Dependencies

* UniMixins [required]
* FentLib [required]
* ModularUI2 [required on client]

Each release also includes a `nodep` jar. It does not ship `sqlite-jdbc` or Bouncy Castle, and relies on FalsePatternLib to supply them.

### Articles

* [Client setup and configuration](Client)
* [Server setup and configuration](Server)
* [Auth providers](Providers)
* [Compatibility](Compatibility)
