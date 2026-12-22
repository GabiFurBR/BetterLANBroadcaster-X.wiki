## Comandos

Também dá para escrever `/blbx` ou `/betterlanbroadcaster`.

Os comandos são para servidores. Os mundos abertos para LAN são configurados no [menu do jogo](Instalação#mundos-abertos-para-lan).

| Comando | O que faz |
| :--- | :--- |
| `/blb help` | Lista os comandos. |
| `/blb menu` | Abre o menu. Só para jogadores. |
| `/blb start` | Liga a transmissão, que continua ligada depois de reiniciar. |
| `/blb stop` | Desliga a transmissão, que continua desligada depois de reiniciar. |
| `/blb doctor` | Descobre por que o servidor não aparece e diz o que fazer. Veja [[Solução de problemas|Solução-de-problemas]]. |
| `/blb status` | Mostra se está funcionando, a porta, as placas em uso e o último erro. |
| `/blb interfaces` | Lista as placas de rede em uso ou disponíveis. Acrescente `all` para ver também as que não podem ser usadas. |
| `/blb reload` | Aplica o que você mudou no `config.yml` e nos arquivos de idioma. |
| `/blb info` | Mostra a versão e a plataforma. |

### Mudar configurações

Desde a 2.3.0, tudo abaixo pode ser mudado sem abrir o `config.yml`. A mudança é salva e aplicada na hora.

| Comando | Exemplo |
| :--- | :--- |
| `/blb setmotd <texto>` | `/blb setmotd &aMeu Servidor &7({online}/{max})` |
| `/blb setport <porta\|auto>` | `/blb setport auto` |
| `/blb setdelay <ms>` | `/blb setdelay 1500` |
| `/blb setinterface <nome\|IP\|auto>` | `/blb setinterface 192.168.0.10` |
| `/blb debug [on\|off]` | `/blb debug on`. Sem `on` ou `off`, mostra como está. |

O `setinterface` só aceita uma placa que exista neste computador. Veja [Escolher a placa de rede](Configuração#escolher-a-placa-de-rede).

## Quem pode usar

O console sempre pode. Os jogadores precisam da permissão `betterlanbroadcasterx.admin`.

| Plataforma | Quem tem |
| :--- | :--- |
| Bukkit, Spigot, Paper, Purpur, Folia | Operadores, ou quem tiver a permissão |
| BungeeCord, Waterfall | Grupos com a permissão no `config.yml` do proxy |
| Velocity | Ninguém por padrão. Use um plugin de permissões, como o LuckPerms |
| Sponge | Operadores, ou quem tiver a permissão |
| Fabric, NeoForge | Operadores de nível 3 ou maior. Mods de permissão ainda não são suportados |

## Menu

O `/blb menu` abre uma janela de baú no Bukkit, Spigot, Paper, Purpur e Folia. Nas outras plataformas ele abre no chat: clique em uma opção ou digite o número dela, por exemplo `/blb menu 3`.

| Seção | O que dá para fazer |
| :--- | :--- |
| Transmissão | Ligar, desligar, recarregar e escolher o intervalo |
| Configurações Gerais | Início automático, depuração e avisos de atualização |
| Configurações de Rede | Escolher ou excluir placas de rede |
| Configurações de MOTD | Mudar o texto que aparece para os jogadores |
| Idioma | Mudar o idioma |
| Diagnóstico | Estatísticas e o último erro |
| Informações | Versão, plataforma e protocolo |

Uma mudança só vale depois que você escolhe **Salvar e Aplicar**. Mudanças de rede pedem uma confirmação antes.

Para editar o MOTD:

- **Menu de baú:** digite o novo texto no chat, ou `cancelar` para desistir.
- **Menu no chat:** use `/blb menu motd <texto>`.

## Entendendo o `/blb interfaces`

| Situação | Significado |
| :--- | :--- |
| `SELECIONADA` | O BLBX está anunciando nesta placa. |
| `DISPONÍVEL` | Poderia ser usada, mas a sua configuração escolheu outra. |
| `EXCLUÍDA` | Está em `network-interface-exclude`. |
| `INELEGÍVEL` | Está desligada, sem endereço IPv4 ou não aceita multicast. |

As placas `INELEGÍVEL` ficam escondidas, a não ser que você acrescente `all` ou que a sua configuração tenha escolhido uma delas. No Windows costumam ser dezenas: são drivers internos e podem ser ignorados.
