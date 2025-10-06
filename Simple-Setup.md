# Mod Metadata

Mods contain two files, `pack.json` and `meta.json` (while `meta.json` is optional).

`pack.json` is actually the exact same as `_polymod_meta.json` in V-Slice, just renamed. I'm not going to over the fields used in pack.json, but [this](https://polymod.io/docs/mod-metadata/) may help if you need it.

`meta.json` is different, it handles fields that `pack.json` doesn't handle. Here is an example:

``` json
{
   "windowName": "MOD NAME HERE",
   "discordRPC": "DISCORD APPLICATION ID"
}
```

`windowName` handles the name of the window. Simple enough.

`discordRPC` is just the application ID used for Discord.