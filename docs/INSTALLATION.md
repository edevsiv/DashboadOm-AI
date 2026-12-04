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

All widget consent controls start off. Open Settings on the face and enable only the sources you want; provider APIs each need a separate authorization and key. OpenCode API/SQLite data is optional; without consent, the dashboard does not read it. Android battery collection is a separate opt-in; review its field-by-field disclosure first, then allow Omalauncher battery access in Android app settings if prompted/required. Android network metrics also have a separate disclosure and opt-in, but note the OWL limitation shown there: the native read-only counters are sampled while the face is visible even before acceptance; consent gates only derived rates/history/display. No Android permission is available for those counters. Other Android device sources and the installed-agent catalog are not collected.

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

Todos os consentimentos do widget começam desligados. Abra Configurações na face e habilite somente as fontes desejadas; APIs de provedores exigem autorização e chave separadas. Os dados da API/SQLite OpenCode são opcionais; sem consentimento, o dashboard não os lê. A coleta da bateria Android exige aceite separado: leia a explicação de cada campo e, depois, libere acesso à bateria para o Omalauncher nas configurações Android do aplicativo, se solicitado/necessário. Métricas Android de rede também têm explicação e aceite separados, mas observe o limite do OWL indicado ali: contadores nativos somente leitura são amostrados enquanto a face está visível, mesmo antes do aceite; o consentimento controla apenas velocidades/histórico/exibição. Não existe permissão Android para esses contadores. Outras fontes Android de dispositivo e o catálogo de agentes instalados não são coletados.
