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

OpenCode API/SQLite data is optional; without it, the dashboard reports the integration as unavailable. Provider usage is also optional and requires separately configured keys in Settings.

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

Os dados da API/SQLite do OpenCode são opcionais; sem eles, o dashboard informa que a integração está indisponível. O uso dos provedores também é opcional e exige chaves configuradas separadamente em Configurações.
