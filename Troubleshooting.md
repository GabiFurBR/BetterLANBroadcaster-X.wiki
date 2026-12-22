## The server does not appear in the list

Start with `/blb doctor`. In a few seconds it checks the points below that can be seen from the server and tells you what to fix. It cannot see the players' computers or the router, so if it finds nothing, continue from step 3.

<p align="center">
  <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/cards/doctor-problem-en.png" alt="/blb doctor output: the server only accepts connections from this computer, with the fix" width="720" />
</p>

| | In the command | Meaning |
| :---: | :---: | :--- |
| <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/icons/ok.svg" alt="OK" width="20" /> | `●` | This point is fine. |
| <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/icons/info.svg" alt="Note" width="20" /> | `○` | A note. Nothing to fix. |
| <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/icons/warning.svg" alt="Warning" width="20" /> | `▲` | It may work, but something deserves attention. |
| <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/icons/problem.svg" alt="Problem" width="20" /> | `✖` | This keeps the server from appearing or players from joining. The line below it, with `›`, says how to fix it. |

Or go through these in order.

### 1. Is BLBX broadcasting?

Run `/blb status` on the server.

- **`STOPPED`**: run `/blb start`. If you updated from an old version, your configuration may still have broadcasting turned off.
- **`FAILED`**: the last line shows the reason. BLBX tries again every 10 seconds, so a network that was not ready yet fixes itself.
- **`RUNNING`**: the server side is fine. Continue below.

### 2. Is it using the right adapter?

In `/blb status`, the active interfaces must include the network your players are on, for example `192.168.0.10`. If not, see [Choosing the network adapter](Configuration#choosing-the-network-adapter).

### 3. Can the player join by IP?

On the player's computer, add the server by its local IP address, for example `192.168.0.10:25565`.

- **It does not connect:** the problem is not BLBX. Check the server's firewall and make sure `server-ip` in `server.properties` is empty. With `127.0.0.1`, only the same computer can join.
- **It connects, but is not in the list:** the announcement is being blocked. Continue below.

### 4. Is something blocking the announcement?

Announcements are UDP multicast packets to `224.0.2.60`, port `4445`.

- **Firewall on the player's computer:** allow Java to receive connections on UDP port 4445. On Windows, also set the network as **Private** instead of Public.
- **Wi-Fi:** guest networks and the router option called "AP isolation" or "client isolation" stop devices from seeing each other.
- **Different networks:** announcements do not cross routers or VLANs.

## It works on the LAN, but not over a VPN

The VPN must carry multicast. VPNs that imitate a local network, such as Radmin VPN, usually do. VPNs that only route traffic, such as Tailscale and WireGuard, do not.

Open the VPN on both computers and check that its adapter is listed in `/blb status`.

## My world opened to LAN does not appear

This is about Fabric and NeoForge, with BLBX in [your own game](Installation#worlds-opened-to-lan).

- In the BLBX screen, check that **Announce this world** is on and that **Network** is on automatic.
- Your friend has to leave the Multiplayer screen and open it again.
- If your friend can join by IP but does not see the world, something is blocking the announcement: see [step 4](#4-is-something-blocking-the-announcement).
- If the BLBX button is not in the menu, check that the file is in the `mods` folder of the game you opened. Another mod that replaces the LAN menu can also hide the button. The announcement works even without it.

## It does not work in Docker

Docker's default network does not let multicast out of the container. On Linux, run the container with `network_mode: host`.

## The same server appears more than once

The player receives the announcement through more than one network, for example Ethernet and a VPN. [Exclude the adapter](Configuration#choosing-the-network-adapter) you do not want.

If BLBX is on the proxy and also on the servers behind it, remove it from those servers.

## Players see an old MOTD

Minecraft does not refresh a server that is already in the list. Leave the Multiplayer screen and open it again. For the same reason, animated MOTDs do not work.

## The server appears, but players cannot join

- If you set `broadcast-port` by hand, set it back to `0` to use the real port.
- If the server is behind a proxy, BLBX must be installed on the proxy, not on the server.

## Nothing helped

[Open an issue](https://github.com/GabiFurBR/BetterLANBroadcaster-X/issues) with:

- the output of `/blb status` and `/blb interfaces`;
- the platform, the Minecraft version and the BLBX version;
- the operating system, and whether you use a VPN or Docker;
- the part of the console log that mentions BetterLANBroadcasterX.
