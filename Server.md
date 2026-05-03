The Wawel Auth server module allows to configure accepted auth providers, and also to self-host a provider on the local game server.
It provides an admin web UI to manage Wawel Auth configuration, as well as `server.properties`. It also provides a configurable public static website.

The following conditions have to be met for the server module to run:
* The server module ha to be enabled in `server.json` (`wawelAuthEnabled=true`)
* The server must be in online mode
* [`publicBaseUrl`](/publicBaseUrl) must be configured
