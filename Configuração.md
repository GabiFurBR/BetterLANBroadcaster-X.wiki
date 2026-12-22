Tudo funciona sem mexer na configuração. Edite só se quiser algo diferente.

## Onde fica o arquivo

| Plataforma | Arquivo |
| :--- | :--- |
| Bukkit, Spigot, Paper, Purpur, Folia, BungeeCord, Waterfall | `plugins/BetterLANBroadcasterX/config.yml` |
| Velocity | `plugins/betterlanbroadcasterx/config.yml` |
| Sponge, Fabric, NeoForge | `config/betterlanbroadcasterx/config.yml` |

Depois de editar, use `/blb reload`. Se o arquivo tiver um erro, o BLBX continua com as configurações anteriores, avisa o que está errado e nunca sobrescreve o seu arquivo. Se o erro já estiver lá quando o servidor ligar, o BLBX fica desativado até você corrigir e reiniciar.

Quase tudo também pode ser mudado dentro do jogo. Veja [[Comandos e menu|Comandos-e-menu]].

## Configurações comuns

| Opção | Padrão | O que faz |
| :--- | :--- | :--- |
| `motd` | `"A Minecraft Server"` | Texto que aparece para os jogadores. Veja [O MOTD](#o-motd). |
| `broadcast-enabled` | `true` | Começa a transmitir junto com o servidor. |
| `broadcast-port` | `0` | Porta em que os jogadores entram. `0` ou `auto` detecta sozinho. |
| `language` | `auto` | Idioma das mensagens. `auto` segue o sistema operacional. |
| `update-check` | `true` | Avisa o console e os administradores quando sai uma versão nova. |
| `broadcast-delay-ms` | `1500` | Tempo entre os anúncios, de 50 a 86400000 ms. |
| `debug` | `false` | Escreve mais detalhes no console. |
| `metrics-enabled` | `true` | Dados anônimos de uso no [bStats](https://bstats.org). Coletados na família Bukkit, Velocity, BungeeCord, Waterfall e Sponge (antes da 2.4.0, só no Velocity). O Sponge também precisa permitir em `config/sponge/metrics.conf`. |

## O MOTD

```yaml
motd: "&aMeu Servidor &7({online}/{max})"
```

<p align="center">
  <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/cards/setmotd-pt.png" alt="/blb setmotd com {server} e {version}, e o texto que aparece na lista" width="720" />
</p>

- `{online}` e `{max}` viram a quantidade de jogadores.
- `{version}` vira a versão do Minecraft, ou a faixa que o proxy aceita, como `1.7.2-26.2`. Desde a 2.4.0.
- `{server}` vira o tipo do servidor, como `Paper` ou `Velocity`. Desde a 2.4.0.
- Os placeholders do [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi) funcionam no Bukkit, Spigot, Paper e Purpur quando ele está instalado, e se atualizam a cada 5 segundos. Os que dependem de um jogador ficam sem valor. Ainda não foi testado no Folia. Desde a 2.4.0.
- Os códigos de cor com `&` funcionam em todas as plataformas: `&a` é verde, `&l` é negrito.
- As tags do [MiniMessage](https://docs.advntr.dev/minimessage/format.html), como `<red>`, funcionam no Paper, Purpur, Folia, Velocity e Sponge.
- A lista de LAN só aceita as 16 cores clássicas do Minecraft. Qualquer outra vira a mais parecida.

Quem já está com a lista aberta continua vendo o texto antigo. É preciso sair da tela Multijogador e abrir de novo.

## Escolher a placa de rede

Por padrão, o BLBX anuncia em todas as placas que dá para usar, incluindo VPNs. Placas que aparecem depois, como uma VPN que você acabou de abrir, entram em até 15 segundos.

Para ver as suas placas, use `/blb interfaces`. Você pode indicar uma placa pelo nome, pela descrição ou pelo endereço IPv4.

Usar só uma placa:

```yaml
network-interface: "192.168.0.10"
```

Usar todas, menos algumas:

```yaml
network-interface: auto
network-interface-exclude:
  - "Radmin VPN"
  - "172.17.0.1"
```

O texto precisa ser exatamente igual, mas maiúsculas e minúsculas não fazem diferença.

## Mundos abertos para LAN

No Fabric e no NeoForge, os mundos que você abre para a LAN têm opções próprias, no [menu de LAN do jogo](Instalação#mundos-abertos-para-lan). Elas ficam salvas em `config/betterlanbroadcasterx/lan-world.yml`, dentro da pasta do jogo, e valem para todos os seus mundos.

| No menu | Opção | Padrão |
| :--- | :--- | :--- |
| Anunciar este mundo | `broadcast-enabled` | `true` |
| Texto que aparece na lista | `motd` | `"{player} - {world}"`, como no Minecraft |
| Rede | `network-interface` | `auto`, todas |

- `{player}` vira o seu nome e `{world}` o nome do mundo. `{online}`, `{max}`, `{version}` e os códigos de cor com `&` também funcionam.
- A porta é a do próprio menu do Minecraft.
- Deixe o texto vazio para voltar ao padrão.
- Para anunciar em todas as redes, menos algumas, edite o arquivo e use `network-interface-exclude`, como mostrado [acima](#escolher-a-placa-de-rede).
- Se você editar o arquivo na mão com o mundo aberto, abra a tela do BLBX e clique em **Salvar** para aplicar. No Minecraft 26.1, saia do mundo e abra para a LAN de novo.

## Idiomas

O BLBX vem com 18 idiomas: `en-US`, `pt-BR`, `pt-PT`, `es-ES`, `es-MX`, `fr-FR`, `de-DE`, `it-IT`, `nl-NL`, `pl-PL`, `ru-RU`, `uk-UA`, `tr-TR`, `zh-CN`, `zh-TW`, `ja-JP`, `ko-KR`, `id-ID`.

Nos menus do jogo, o BLBX segue o idioma do seu jogo.

Para mudar uma mensagem do servidor, edite o arquivo do seu idioma na pasta `lang`, ao lado do `config.yml`, e use `/blb reload`.

## Configurações avançadas

O Minecraft só escuta nos valores padrão. **Mudar estas opções faz o servidor sumir da lista.**

| Opção | Padrão |
| :--- | :--- |
| `multicast-address` | `"224.0.2.60"` |
| `multicast-port` | `4445` |
| `ttl` | `1` |

Quem joga com Forge ou NeoForge usa outro endereço, `ff75:230::60`. O BLBX também anuncia lá, e não há opção para mudar isso.
