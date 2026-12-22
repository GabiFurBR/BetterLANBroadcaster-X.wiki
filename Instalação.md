## 1. Escolha o arquivo

Baixe no [Modrinth](https://modrinth.com/plugin/betterlanbroadcaster-x) ou no [GitHub](https://github.com/GabiFurBR/BetterLANBroadcaster-X/releases). `X.Y.Z` é o número da versão.

| Seu servidor | Arquivo | Pasta |
| :--- | :--- | :--- |
| Bukkit, CraftBukkit, Spigot, Paper, Purpur, Folia | `BetterLANBroadcasterX-X.Y.Z.jar` | `plugins/` |
| Velocity | `BetterLANBroadcasterX-Velocity-X.Y.Z.jar` | `plugins/` |
| BungeeCord, Waterfall | `BetterLANBroadcasterX-Bungee-X.Y.Z.jar` | `plugins/` |
| Sponge | `BetterLANBroadcasterX-Sponge-X.Y.Z.jar` | `mods/` |
| Fabric | `BetterLANBroadcasterX-Fabric-X.Y.Z.jar` | `mods/` |
| NeoForge | `BetterLANBroadcasterX-NeoForge-X.Y.Z.jar` | `mods/` |

O **Fabric** também precisa do [Fabric API](https://modrinth.com/mod/fabric-api).

## 2. Ligue o servidor

Coloque o arquivo na pasta indicada e ligue o servidor. A transmissão já vem ligada, então não é preciso configurar nada.

## 3. Confira se funcionou

Em outro computador da mesma rede, abra o Minecraft e vá em **Multijogador**. O servidor aparece no fim da lista, na parte de LAN.

Você também pode usar `/blb status` no servidor. Ele deve mostrar `RUNNING` e pelo menos uma interface ativa.

Se o servidor não aparecer, veja [[Solução de problemas|Solução-de-problemas]].

## Mundos abertos para LAN

Não tem servidor? Desde a 2.4.1, os arquivos do Fabric e do NeoForge também funcionam no seu próprio jogo, nos mundos que você abre para a LAN. Só você precisa do BLBX. Seus amigos não instalam nada.

1. Coloque o arquivo na pasta `mods` do seu jogo. O **Fabric** também precisa do [Fabric API](https://modrinth.com/mod/fabric-api).
2. Abra o seu mundo, pause e escolha **Abrir em LAN**. No Minecraft 26.3 ou mais novo, escolha **Opções do mundo...**.
3. Clique em **Anúncio na LAN (BLBX)...** para mudar o texto, escolher a rede ou desligar o anúncio.

<p align="center">
  <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/cards/lan-world-pt.png" alt="A tela do BLBX no jogo: anunciar este mundo, texto que aparece na lista, prévia e rede" width="720" />
</p>

O mundo é anunciado em todas as suas redes, incluindo VPNs que se comportam como uma LAN, como o Radmin VPN. O Minecraft sozinho usa só uma. Se o BLBX não conseguir anunciar, o Minecraft anuncia como sempre.

No Minecraft 26.1, o jogo esconde esse menu enquanto o mundo está aberto, então escolha as opções antes.

Veja [as opções](Configuração#mundos-abertos-para-lan).

## Usa proxy?

Instale o BLBX só no Velocity, BungeeCord ou Waterfall. Se ele também estiver nos servidores atrás do proxy, os jogadores vão ver esses servidores na lista e podem tentar entrar direto neles.

## Versões testadas

| Plataforma | Testado em |
| :--- | :--- |
| Paper | 1.21.11, 26.2 |
| Spigot, CraftBukkit, Purpur, Folia | 1.21.11 |
| Velocity | 4.1.0-SNAPSHOT |
| BungeeCord, Waterfall | 26.1 |
| Sponge | 1.21.10 |
| Fabric | 26.1.2, 26.2, 26.3, 26.4 |
| NeoForge | 26.1.2, 26.2, 26.3, 26.4 (beta) |
| Mundos abertos para LAN (Fabric e NeoForge) | 26.1, 26.1.2, 26.2, 26.3, 26.4.1 |

O arquivo do Bukkit é feito para o Minecraft 1.18 ou mais novo. Versões que ainda precisam de Java 8 ou 11 não são suportadas.
