## Como atualizar

1. Desligue o servidor.
2. Apague o arquivo antigo do BetterLANBroadcasterX e coloque o novo no lugar.
3. Ligue o servidor.

O seu `config.yml` é mantido. Opções novas usam o valor padrão até você mudar.

Desde a versão 2.2.0, o console e os administradores são avisados quando sai uma versão nova. Para desligar, use `update-check: false`.

## Para a 2.4.2

Não há nada para configurar. Quem joga com Forge ou NeoForge agora também vê o seu servidor. Se ele não aparecer, veja [Solução de problemas](Solução-de-problemas#quem-joga-com-forge-ou-neoforge-não-vê-o-servidor).

No Fabric e no NeoForge, se você vem da 2.4.0: no seu próprio jogo, o BLBX agora também anuncia os [mundos que você abre para a LAN](Instalação#mundos-abertos-para-lan).

## Da 2.0.0 ou 2.1.0

Essas versões vinham com a transmissão desligada, e a sua configuração continua assim. Use `/blb start` uma vez.

Elas também vinham em português. Para seguir o idioma do sistema, use `language: auto`, ou escolha outro [idioma](Configuração#idiomas).

Se você vem da 2.0.0, apague o arquivo antigo na mão: Paper e Folia tinham arquivos próprios, e agora há um só para toda a família Bukkit.

## Da 1.x (Velocity)

A versão 2 é outro plugin, com a sua própria pasta.

1. Apague o arquivo antigo `BetterLANBroadcaster`. Com os dois instalados, o servidor é anunciado duas vezes, e o BLBX avisa.
2. Ligue o proxy. Na primeira vez, a versão 2.3.0 ou mais nova copia as suas configurações de `plugins/betterlanbroadcaster/config.yml`. O arquivo antigo não é alterado. Um idioma que o BLBX não tem vira `auto`.
3. Troque a permissão `betterlanbroadcaster.admin` por `betterlanbroadcasterx.admin`.

Os comandos `setmotd`, `setdelay`, `setport`, `setinterface` e `debug` voltaram na 2.3.0. Veja [[Comandos e menu|Comandos-e-menu]].

## O que há de novo em cada versão

Veja as [releases](https://github.com/GabiFurBR/BetterLANBroadcaster-X/releases).
