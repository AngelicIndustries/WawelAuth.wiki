# Compatibility

## Skin renderers

Wawel Auth supplies skins; drawing them in the modern format is up to a skin renderer: Salamander, SimpleSkinBackport, or Ears. See [Skin rendering](Skin-Rendering) for what each combination draws.

## authlib-injector

Wawel Auth has explicit client-side compatibility for authlib-injector: launcher session import, also when the launcher gives a short provider address such as `ely.by`, and correct skin resolution.

This is mainly a convenience feature. Wawel Auth already handles multiple Yggdrasil / authlib-injector-compatible providers directly, so authlib-injector is normally unnecessary on Wawel Auth clients. Server-side authlib-injector is not supported.

## Ely.by's authlib

Legacy Launcher and PineconeMC replace the game's authlib with Ely.by's own for Ely.by accounts. Wawel Auth detects their session for [launcher session import](Client#launcher-session-import), and reads skins itself under that authlib. Ely.by's authlib checks no signatures or skin domains, and shows an Ely.by player's skin in place of a same-named player's from another provider. Profiles without any skin, from players Wawel Auth doesn't know a provider for, still get Ely.by's skin for their name.

If a player still shows an Ely.by skin after updating Wawel Auth, delete `.minecraft/assets/skins`.

## Server Utilities

When Server Utilities is present, Wawel Auth makes Server Utilities player identity handling provider-aware. Team member, ally, moderator, enemy, and ownership operations use UUID/provider-aware player keys instead of relying only on plain names.

Server Utilities player lookups can use `player@provider` for stable offline targets. Plain names are not guessed when they would be ambiguous.

Server Utilities player head icons and tab-list skin cache use Wawel Auth's provider-aware skin resolver, so skins can resolve through the correct trusted provider.

## Better Questing

When Better Questing is present, Wawel Auth makes Better Questing player target resolution provider-aware. Better Questing admin commands, copy-progress commands, and party invite/kick flows can resolve `player@provider`, with provider-qualified tab completion where applicable.

Better Questing name and party sync packets include provider identity metadata so clients can distinguish players that come from different auth providers.

## ArmoredArms

ArmoredArms 1.3.9 ships its own Wawel Auth integration, written for an older Wawel Auth, which fails when armor is equipped. Wawel Auth turns it off, so ArmoredArms draws the first-person arm with its regular player renderer, where Salamander adds the sleeve.

## Model Citizens

Model Citizens figures are given a player's name. Wawel Auth finds that player like other plain names, so figures show the skin of the server's player, and Salamander draws them in the modern format.
