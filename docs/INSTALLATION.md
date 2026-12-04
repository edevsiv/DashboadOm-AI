# Installation / Instalação

## English

1. Install the command dependencies:

   ```bash
   pacman -S --needed bash coreutils gawk jq sqlite python procps-ng
   ```

2. Copy `ai-management-center.owl` directly into:

   ```text
   ~/.config/omalauncher/widgets/
   ```

3. Validate the face:

   ```bash
   owl-check ~/.config/omalauncher/widgets/ai-management-center.owl
   ```

The launcher watches the directory and places a face with `page: -1` on the empty page left of page 1.

All local and external data permissions start off. Open Settings on the face and enable only the sources you want; provider APIs each need a separate authorization and key. OpenCode API/SQLite data is optional; without consent, the dashboard does not read it. The installed-agent catalog and Android battery/network/device sources are not accessed by this build.

## Português do Brasil

1. Instale as dependências:

   ```bash
   pacman -S --needed bash coreutils gawk jq sqlite python procps-ng
   ```

2. Copie `ai-management-center.owl` diretamente para:

   ```text
   ~/.config/omalauncher/widgets/
   ```

3. Valide a face:

   ```bash
   owl-check ~/.config/omalauncher/widgets/ai-management-center.owl
   ```

O launcher observa a pasta e coloca a face com `page: -1` na página vazia à esquerda da página 1.

Todas as permissões de dados locais e externos começam desligadas. Abra Configurações na face e habilite somente as fontes desejadas; APIs de provedores exigem autorização e chave separadas. Os dados da API/SQLite OpenCode são opcionais; sem consentimento, o dashboard não os lê. O catálogo de agentes instalados e fontes Android de bateria/rede/dispositivo não são acessados nesta versão.
