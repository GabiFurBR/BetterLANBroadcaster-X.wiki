Everything works without changing the configuration. Edit it only if you want something different.

## Where the file is

| Platform | File |
| :--- | :--- |
| Bukkit, Spigot, Paper, Purpur, Folia, BungeeCord, Waterfall | `plugins/BetterLANBroadcasterX/config.yml` |
| Velocity | `plugins/betterlanbroadcasterx/config.yml` |
| Sponge, Fabric, NeoForge | `config/betterlanbroadcasterx/config.yml` |

After editing, run `/blb reload`. If the file has a mistake, BLBX keeps using the previous settings, tells you what is wrong, and never overwrites your file. If the mistake is there when the server starts, BLBX stays off until you fix it and restart.

Most settings can also be changed in game. See [[Commands and menu|Commands-and-menu]].

## Common settings

| Setting | Default | What it does |
| :--- | :--- | :--- |
| `motd` | `"A Minecraft Server"` | Text shown to players. See [The MOTD](#the-motd). |
| `broadcast-enabled` | `true` | Starts broadcasting with the server. |
| `broadcast-port` | `0` | Port players connect to. `0` or `auto` detects it. |
| `language` | `auto` | Language of the messages. `auto` follows the operating system. |
| `update-check` | `true` | Tells the console and administrators about new versions. |
| `broadcast-delay-ms` | `1500` | Time between announcements, from 50 to 86400000 ms. |
| `debug` | `false` | Writes extra details to the console. |
| `metrics-enabled` | `true` | Anonymous [bStats](https://bstats.org) usage data. Collected on the Bukkit family, Velocity, BungeeCord, Waterfall and Sponge (before 2.4.0, only on Velocity). Sponge must also allow it in `config/sponge/metrics.conf`. |

## The MOTD

```yaml
motd: "&aMy Server &7({online}/{max})"
```

<p align="center">
  <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/cards/setmotd-en.png" alt="/blb setmotd using {server} and {version}, and the text shown in the list" width="720" />
</p>

- `{online}` and `{max}` become the player counts.
- `{version}` becomes the Minecraft version, or the range a proxy accepts, like `1.7.2-26.2`. Since 2.4.0.
- `{server}` becomes the server software, like `Paper` or `Velocity`. Since 2.4.0.
- [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi) placeholders work on Bukkit, Spigot, Paper and Purpur when it is installed, and refresh every 5 seconds. Placeholders that need a player have no value. Not tested on Folia yet. Since 2.4.0.
- `&` color codes work everywhere: `&a` is green, `&l` is bold.
- [MiniMessage](https://docs.advntr.dev/minimessage/format.html) tags such as `<red>` work on Paper, Purpur, Folia, Velocity and Sponge.
- The LAN list only supports Minecraft's 16 classic colors. Any other color becomes the closest one.

Players who already have the list open keep seeing the old text. They need to leave the Multiplayer screen and open it again.

## Choosing the network adapter

By default BLBX announces on every adapter that can be used, including VPNs. Adapters that appear later, such as a VPN you just opened, are added within 15 seconds.

To see your adapters, run `/blb interfaces`. You can refer to an adapter by its name, description or IPv4 address.

Use only one adapter:

```yaml
network-interface: "192.168.0.10"
```

Use all of them except some:

```yaml
network-interface: auto
network-interface-exclude:
  - "Radmin VPN"
  - "172.17.0.1"
```

The text must match exactly, but upper and lower case do not matter.

## Languages

BLBX includes 18 languages: `en-US`, `pt-BR`, `pt-PT`, `es-ES`, `es-MX`, `fr-FR`, `de-DE`, `it-IT`, `nl-NL`, `pl-PL`, `ru-RU`, `uk-UA`, `tr-TR`, `zh-CN`, `zh-TW`, `ja-JP`, `ko-KR`, `id-ID`.

To change a message, edit the file of your language in the `lang` folder, next to `config.yml`, and run `/blb reload`.

## Advanced settings

Minecraft only listens on the default values. **Changing these makes the server disappear from the list.**

| Setting | Default |
| :--- | :--- |
| `multicast-address` | `"224.0.2.60"` |
| `multicast-port` | `4445` |
| `ttl` | `1` |
