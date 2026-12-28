# Pangea StratBal++ (aka "Fish Map")

A Civilization V map script: Pangea with strategic balance to include 7 coal, 3 aluminum.

Created by **Fish**

Pulled automatically by [kek-mod's installer](https://github.com/OBLASTWAR/kek-mod)
if a player doesn't already have it.

## Resource settings

| Setting | Every start gets |
|---|---|
| Strategic Balance (default) | iron, horses, oil, 7 coal and 3 aluminum within 3 tiles |
| Legendary Start + Strategic Balance | the same, plus more food and an extra luxury |
| Legendary Start + Strategic Balance + Uranium | the same, plus two tiles with 1 uranium each, 4 to 6 tiles away |

World Age defaults to 3 Billion Years and Sea Level to Low.

Everyone in a multiplayer game needs the same version. A player with another
one sees the map in red in the lobby.

## Manual install

Download `FishMapScript-v<version>.zip` from the latest
[release](https://github.com/OBLASTWAR/pangea-stratbal/releases/latest) (not
GitHub's "Source code" zip, which has the wrong layout). The zip holds a single
`Fish Map Script` folder; put that folder into
`Sid Meier's Civilization V/Assets/Maps/`, replacing any older
`Fish Map Script` folder. You should end up with exactly:

```
Sid Meier's Civilization V/Assets/Maps/Fish Map Script/VanillaPangaea_v<version>.lua
Sid Meier's Civilization V/Assets/Maps/Fish Map Script/VFishMapScriptv<version>.modinfo
...
```

The folder name has **no version** in it, unlike the `KEK Mod v<version>` DLC
folder. Don't rename it, and don't leave it nested inside a
`FishMapScript-v<version>` folder. Windows **Extract All** adds one by
default: in its dialog, set the destination to the `Maps` folder itself, or
move `Fish Map Script` out afterwards. Multiplayer matches the map by its full path, so any other folder
name gives that player a red map in the lobby. Keep only one copy.

The version you have is in the name of the `.modinfo` file inside
(`VFishMapScriptv1.0.modinfo` = v1.0).

## Releasing

```
./release.sh 1.1            # new version: renames the map and .modinfo, tags, publishes FishMapScript-v1.1.zip
./release.sh 1.1 --dry-run  # build and check only
./release.sh --rebuild 1.0  # re-publish an existing version (only if the files are unchanged)
```

kek-mod's installer reads the installed version from the `.modinfo` file name
(`VFishMapScriptv1.1.modinfo`) and compares it with the latest release tag,
so always release through the script -- it keeps the two in step.
