## How to update

1. Stop the server.
2. Delete the old BetterLANBroadcasterX file and put the new one in its place.
3. Start the server.

Your `config.yml` is kept. New settings use their default value until you change them.

Since version 2.2.0, the console and administrators are told when a new version is available. To turn this off, set `update-check: false`.

## To 2.4.2

There is nothing to configure. Players with Forge or NeoForge now see your server too. If they do not, see [Troubleshooting](Troubleshooting#players-with-forge-or-neoforge-do-not-see-the-server).

On Fabric and NeoForge, if you come from 2.4.0: in your own game, BLBX now also announces the [worlds you open to LAN](Installation#worlds-opened-to-lan).

## From 2.0.0 or 2.1.0

These versions came with broadcasting turned off, and your configuration still says so. Run `/blb start` once.

Older messages may be in Portuguese for the same reason. Set `language: auto` to follow your system, or choose another [language](Configuration#languages).

From 2.0.0, also delete the old file by hand: Paper and Folia had their own files, and now there is only one for the whole Bukkit family.

## From 1.x (Velocity)

Version 2 is a different plugin with its own folder.

1. Delete the old `BetterLANBroadcaster` file. With both installed, your server is announced twice, and BLBX warns about it.
2. Start the proxy. The first time, version 2.3.0 or newer copies your settings from `plugins/betterlanbroadcaster/config.yml`. The old file is not changed. A language that BLBX does not have becomes `auto`.
3. Replace the permission `betterlanbroadcaster.admin` with `betterlanbroadcasterx.admin`.

The commands `setmotd`, `setdelay`, `setport`, `setinterface` and `debug` are back since 2.3.0. See [[Commands and menu|Commands-and-menu]].

## What is new in each version

See the [releases](https://github.com/GabiFurBR/BetterLANBroadcaster-X/releases).
