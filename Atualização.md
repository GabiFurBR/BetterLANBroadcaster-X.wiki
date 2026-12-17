## Como atualizar

1. Desligue o servidor.
2. Apague o arquivo antigo do BetterLANBroadcasterX e coloque o novo no lugar.
3. Ligue o servidor.

O seu `config.yml` é mantido. Opções novas usam o valor padrão até você mudar.

Desde a versão 2.2.0, o console e os administradores são avisados quando sai uma versão nova. Para desligar, use `update-check: false`.

## Da 2.0.0 ou 2.1.0

Essas versões vinham com a transmissão desligada, e a sua configuração continua assim. Use `/blb start` uma vez.

Elas também vinham em português. Para seguir o idioma do sistema, use `language: auto`, ou escolha outro [idioma](Configuração#idiomas).

Se você vem da 2.0.0, apague o arquivo antigo na mão: Paper e Folia tinham arquivos próprios, e agora há um só para toda a família Bukkit.

## Da 1.x (Velocity)

Para o Velocity, a versão 2 é outro plugin, então as suas configurações não são importadas.

1. Apague o arquivo antigo `BetterLANBroadcaster`. Com os dois instalados, o servidor é anunciado duas vezes.
2. Copie o que precisar de `plugins/betterlanbroadcaster/config.yml` para `plugins/betterlanbroadcasterx/config.yml`.
3. Troque a permissão `betterlanbroadcaster.admin` por `betterlanbroadcasterx.admin`.

Os comandos `setmotd`, `setdelay`, `setport`, `setinterface` e `debug` não existem mais. Use o `/blb menu`, ou edite o arquivo e use `/blb reload`.

## O que há de novo em cada versão

Veja as [releases](https://github.com/GabiFurBR/BetterLANBroadcaster-X/releases).
