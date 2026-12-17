## 1. Choose the file

Download it from [Modrinth](https://modrinth.com/plugin/betterlanbroadcaster-x) or [GitHub](https://github.com/GabiFurBR/BetterLANBroadcaster-X/releases). `X.Y.Z` is the version number.

| Your server | File | Folder |
| :--- | :--- | :--- |
| Bukkit, CraftBukkit, Spigot, Paper, Purpur, Folia | `BetterLANBroadcasterX-X.Y.Z.jar` | `plugins/` |
| Velocity | `BetterLANBroadcasterX-Velocity-X.Y.Z.jar` | `plugins/` |
| BungeeCord, Waterfall | `BetterLANBroadcasterX-Bungee-X.Y.Z.jar` | `plugins/` |
| Sponge | `BetterLANBroadcasterX-Sponge-X.Y.Z.jar` | `mods/` |
| Fabric | `BetterLANBroadcasterX-Fabric-X.Y.Z.jar` | `mods/` |
| NeoForge | `BetterLANBroadcasterX-NeoForge-X.Y.Z.jar` | `mods/` |

**Fabric** also needs [Fabric API](https://modrinth.com/mod/fabric-api).

## 2. Start the server

Put the file in the folder above and start the server. Broadcasting is already on, so there is nothing to configure.

## 3. Check that it works

On another computer in the same network, open Minecraft and go to **Multiplayer**. Your server appears at the end of the list, under the LAN section.

You can also run `/blb status` on the server. It should say `RUNNING` and list at least one active interface.

If the server does not appear, see [[Troubleshooting]].

## Using a proxy?

Install BLBX only on Velocity, BungeeCord or Waterfall. If it is also on the servers behind the proxy, players will see those servers in the list and may try to join them directly.

## Tested versions

| Platform | Tested on |
| :--- | :--- |
| Paper | 1.21.11, 26.2 |
| Spigot, CraftBukkit, Purpur, Folia | 1.21.11 |
| Velocity | 4.1.0-SNAPSHOT |
| BungeeCord, Waterfall | 26.1 |
| Sponge | 1.21.10 |
| Fabric | 26.1.2, 26.2, 26.3, 26.4 |
| NeoForge | 26.1.2, 26.2, 26.3, 26.4 (beta) |

The Bukkit file is made for Minecraft 1.18 and newer. Versions that still need Java 8 or 11 are not supported.
