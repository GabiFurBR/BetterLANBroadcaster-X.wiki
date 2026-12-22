## Commands

You can also write `/blbx` or `/betterlanbroadcaster`.

The commands are for servers. Worlds opened to LAN are set up in the [game menu](Installation#worlds-opened-to-lan).

| Command | What it does |
| :--- | :--- |
| `/blb help` | Lists the commands. |
| `/blb menu` | Opens the menu. Players only. |
| `/blb start` | Starts broadcasting and keeps it on after a restart. |
| `/blb stop` | Stops broadcasting and keeps it off after a restart. |
| `/blb doctor` | Finds out why the server does not appear and tells you what to do. See [[Troubleshooting]]. |
| `/blb status` | Shows whether it is running, the port, the adapters in use and the last error. |
| `/blb interfaces` | Lists the network adapters in use or available. Add `all` to also see the ones that cannot be used. |
| `/blb reload` | Applies changes made to `config.yml` and the language files. |
| `/blb info` | Shows the version and the platform. |

### Changing settings

Since 2.3.0 every setting below can be changed without opening `config.yml`. The change is saved and applied at once.

| Command | Example |
| :--- | :--- |
| `/blb setmotd <text>` | `/blb setmotd &aMy Server &7({online}/{max})` |
| `/blb setport <port\|auto>` | `/blb setport auto` |
| `/blb setdelay <ms>` | `/blb setdelay 1500` |
| `/blb setinterface <name\|IP\|auto>` | `/blb setinterface 192.168.0.10` |
| `/blb debug [on\|off]` | `/blb debug on`. Without `on` or `off`, shows the current state. |

`setinterface` only accepts an adapter that exists on this computer. See [Choosing the network adapter](Configuration#choosing-the-network-adapter).

## Who can use them

The console always can. Players need the permission `betterlanbroadcasterx.admin`.

| Platform | Who has it |
| :--- | :--- |
| Bukkit, Spigot, Paper, Purpur, Folia | Operators, or anyone with the permission |
| BungeeCord, Waterfall | Groups with the permission in the proxy's `config.yml` |
| Velocity | Nobody by default. Use a permission plugin such as LuckPerms |
| Sponge | Operators, or anyone with the permission |
| Fabric, NeoForge | Operators of level 3 or higher. Permission mods are not supported yet |

## Menu

`/blb menu` opens a chest window on Bukkit, Spigot, Paper, Purpur and Folia. On the other platforms it opens in the chat: click an option, or type its number, for example `/blb menu 3`.

| Section | What you can do |
| :--- | :--- |
| Broadcasting | Start, stop, reload and choose the interval |
| General Settings | Auto-start, debug, update notifications |
| Network Settings | Choose or exclude network adapters |
| MOTD Settings | Change the text shown to players |
| Language Settings | Change the language |
| Diagnostics | Statistics and the last error |
| Information | Version, platform and protocol |

A change is only applied after you choose **Save & Apply**. Network changes ask for a confirmation first.

To edit the MOTD:

- **Chest menu:** type the new text in the chat, or `cancel` to give up.
- **Chat menu:** use `/blb menu motd <text>`.

## Reading `/blb interfaces`

| Status | Meaning |
| :--- | :--- |
| `SELECTED` | BLBX is announcing on this adapter. |
| `AVAILABLE` | It could be used, but your configuration chose another one. |
| `EXCLUDED` | It is in `network-interface-exclude`. |
| `INELIGIBLE` | It is off, has no IPv4 address, or does not support multicast. |

`INELIGIBLE` adapters are hidden unless you add `all`, or unless your configuration chose one of them. On Windows there are usually dozens: they are internal drivers and can be ignored.
