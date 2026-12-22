## O servidor não aparece na lista

Comece pelo `/blb doctor`. Em alguns segundos ele confere os pontos abaixo que dá para ver pelo servidor e diz o que corrigir. Ele não enxerga o computador dos jogadores nem o roteador, então, se não achar nada, continue a partir do passo 3.

<p align="center">
  <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/cards/doctor-problem-pt.png" alt="Saída do /blb doctor: o servidor só aceita conexões deste computador, com a solução" width="720" />
</p>

| | No comando | Significado |
| :---: | :---: | :--- |
| <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/icons/ok.svg" alt="Certo" width="20" /> | `●` | Este ponto está certo. |
| <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/icons/info.svg" alt="Nota" width="20" /> | `○` | Uma observação. Não há nada para corrigir. |
| <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/icons/warning.svg" alt="Aviso" width="20" /> | `▲` | Pode funcionar, mas algo merece atenção. |
| <img src="https://raw.githubusercontent.com/GabiFurBR/BetterLANBroadcaster-X/main/assets/icons/problem.svg" alt="Problema" width="20" /> | `✖` | Impede o servidor de aparecer ou os jogadores de entrar. A linha de baixo, com `›`, diz como resolver. |

Ou siga na ordem.

### 1. O BLBX está transmitindo?

Use `/blb status` no servidor.

- **`STOPPED`**: use `/blb start`. Se você atualizou de uma versão antiga, sua configuração pode estar com a transmissão desligada.
- **`FAILED`**: a última linha mostra o motivo. O BLBX tenta de novo a cada 10 segundos, então uma rede que ainda não estava pronta se resolve sozinha.
- **`RUNNING`**: do lado do servidor está tudo certo. Continue abaixo.

### 2. Está usando a placa certa?

No `/blb status`, as interfaces ativas precisam incluir a rede em que os jogadores estão, por exemplo `192.168.0.10`. Se não incluir, veja [Escolher a placa de rede](Configuração#escolher-a-placa-de-rede).

### 3. O jogador consegue entrar pelo IP?

No computador do jogador, adicione o servidor pelo IP local, por exemplo `192.168.0.10:25565`.

- **Não conecta:** o problema não é o BLBX. Confira o firewall do servidor e deixe o `server-ip` do `server.properties` vazio. Com `127.0.0.1`, só o próprio computador consegue entrar.
- **Conecta, mas não aparece na lista:** algo está bloqueando o anúncio. Continue abaixo.

### 4. Algo está bloqueando o anúncio?

Os anúncios são pacotes UDP multicast para a porta `4445`, nos endereços `224.0.2.60` (IPv4) e `ff75:230::60` (IPv6).

- **Firewall no computador do jogador:** permita que o Java receba conexões na porta UDP 4445. No Windows, deixe também a rede como **Particular**, e não Pública.
- **Wi-Fi:** redes de convidados e a opção do roteador chamada "isolamento de AP" ou "isolamento de clientes" impedem que os aparelhos se vejam.
- **Redes diferentes:** os anúncios não passam por roteadores nem entre VLANs.

## Quem joga com Forge ou NeoForge não vê o servidor

Esses jogos procuram servidores de LAN pelo IPv6. O BLBX anuncia lá desde a versão 2.4.2, em todas as plataformas. Confira no servidor:

- **Versão:** o BLBX é a 2.4.2 ou mais nova.
- **Endereço:** o `server-ip` do `server.properties` está vazio, ou o proxy escuta em `0.0.0.0`. Com um endereço fixo esses jogadores não conseguiriam entrar, então o BLBX não anuncia para eles.
- **IPv6:** está ligado no computador do servidor. Se o comando que inicia o servidor tem `-Djava.net.preferIPv4Stack=true`, tire.

Se não der para mudar o servidor, coloque `-Djava.net.preferIPv4Stack=true` nos argumentos Java do jogo do jogador, no launcher. O jogo passa a procurar servidores pelo IPv4, como o Minecraft sem mods.

### Vê o servidor, mas não consegue entrar

Isso acontece no Linux e no macOS, com Forge ou NeoForge no Minecraft 1.21.3 ou mais antigo. O jogo perde uma parte do endereço do servidor quando ele começa com `fe80::`, o que é comum em redes em que o roteador não tem IPv6. O erro é `Invalid argument` ou `No route to host`. O Windows não tem esse problema.

Coloque `-Djava.net.preferIPv4Stack=true` nos argumentos Java do jogo do jogador, no launcher. O jogador também pode digitar o IPv4 do servidor em **Conexão direta**.

## Funciona na LAN, mas não pela VPN

A VPN precisa transportar multicast. As que imitam uma rede local, como o Radmin VPN, costumam fazer isso. As que só encaminham tráfego, como Tailscale e WireGuard, não fazem.

Abra a VPN nos dois computadores e confira se a placa dela aparece no `/blb status`.

## O meu mundo aberto para LAN não aparece

Isto vale para o Fabric e o NeoForge, com o BLBX no [seu próprio jogo](Instalação#mundos-abertos-para-lan).

- Na tela do BLBX, confira se **Anunciar este mundo** está ligado e se a **Rede** está em automática.
- O seu amigo precisa sair da tela Multijogador e abrir de novo.
- Se ele consegue entrar pelo IP, mas não vê o mundo, algo está bloqueando o anúncio: veja o [passo 4](#4-algo-está-bloqueando-o-anúncio).
- Se o botão do BLBX não está no menu, confira se o arquivo está na pasta `mods` do jogo que você abriu. Outro mod que troca o menu de LAN também pode esconder o botão. O anúncio funciona mesmo sem ele.

## Não funciona no Docker

A rede padrão do Docker não deixa o multicast sair do contêiner. No Linux, rode o contêiner com `network_mode: host`.

## O mesmo servidor aparece mais de uma vez

O jogador está recebendo o anúncio por mais de uma rede, por exemplo pelo cabo e pela VPN. [Exclua a placa](Configuração#escolher-a-placa-de-rede) que você não quer.

Se o BLBX está no proxy e também nos servidores atrás dele, tire dos servidores.

## Os jogadores veem um MOTD antigo

O Minecraft não atualiza um servidor que já está na lista. Saia da tela Multijogador e abra de novo. Pelo mesmo motivo, MOTD animado não funciona.

## O servidor aparece, mas ninguém consegue entrar

- Se você definiu o `broadcast-port` na mão, volte para `0` para usar a porta real.
- Se o servidor fica atrás de um proxy, o BLBX precisa estar no proxy, e não no servidor.

## Nada resolveu

[Abra uma issue](https://github.com/GabiFurBR/BetterLANBroadcaster-X/issues) com:

- o resultado de `/blb status` e `/blb interfaces`;
- a plataforma, a versão do Minecraft e a versão do BLBX;
- o sistema operacional, e se você usa VPN ou Docker;
- a parte do log do console que fala do BetterLANBroadcasterX.
