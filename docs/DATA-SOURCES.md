# Data sources and consent / Fontes de dados e consentimento

## English

All permissions default to **off**. The widget does not read private local sources until the user separately enables the corresponding control in Settings. Permissions are stored locally with the widget state. The home-screen dashboard on/off control pauses every source and hides the dashboard without changing individual permissions; turning the dashboard back on resumes only previously authorized sources. When local command permissions are switched off, the dynamic commands immediately emit empty/redacted results, replacing their last values, and non-persistent system metric history arrays are cleared. No dashboard data is sent to this project's author.

| Settings permission | Source and data accessed after opt-in | Network destination |
|---|---|---|
| OpenCode sessions and usage | OpenCode service configuration/password; loopback API for up to 5 active sessions, up to 2 coordinator ancestors per active session, and up to 8 tool messages per active session; recent bridge snapshot (max 1 MiB); OpenCode SQLite read-only queries, last 30 days, max 100 session rows | No remote destination. API must use HTTP to an IP literal that is loopback; redirects and environment proxies are disabled |
| Linux system telemetry | `/proc` CPU/memory/swap counters; top 8 process names and resource usage; root filesystem usage/category totals; readable GPU counters | None |
| Currency rates | Fixed USD/BRL/EUR reference-rate request | `https://api.frankfurter.dev` (request exposes normal network metadata such as IP; no widget data or identifiers are included) |
| OpenAI usage | Organization usage and cost grouped by model, last 30 days | `https://api.openai.com`; requires user-entered Admin key and separate provider consent |
| Anthropic usage | Organization usage and cost grouped by model, last 30 days | `https://api.anthropic.com`; requires user-entered analytics key and separate provider consent |
| OpenRouter usage | Key/account usage and limits shared across models | `https://openrouter.ai`; requires user-entered key and separate provider consent |

The installed-agent catalog and Android device, system, battery and network APIs are intentionally **not accessed** in this privacy-first build. Agent command strings are neither displayed nor executed by the widget. Opening an installed agent is not offered. A user tapping the widget's tabs does not grant consent; each source has an explicit Settings control.

Provider keys are `secret` states protected by Omalauncher's encrypted secret storage and are sent only in HTTPS headers to their fixed provider host, only when both the key and provider permission are present. Turning provider permission off pauses requests but retains the encrypted key; use **remove** to delete it. OpenAI/Anthropic report organization usage/cost, not a universal remaining per-model quota. OpenRouter limits are account/key-wide.

The local OpenCode API credential is read only after OpenCode permission is enabled. The configured URL is rejected unless its scheme is HTTP and its host parses as a loopback IP literal (hostname `localhost` is rejected); credentials in the URL, query, fragment, invalid ports, redirects and proxies are rejected/disabled. API response bodies are capped at 4 MiB. Session IDs are retained only in memory to associate active sessions, ancestors and tool events; they are not rendered as text. Tool input, command/path/description fields, prompts, and session titles are not copied to the dashboard data model. Error output includes exception type only.

SQLite queries use fixed SQL and `-readonly`, omit titles and session IDs, and limit rows/aggregates to the last 30 days. The `cost` value is exactly what OpenCode recorded; tokens are never converted into money. The OWL runtime explicitly keeps the last value of an HTTP source when its URL becomes `null`. Consequently, opted-in provider/rate HTTP results cannot be physically cleared by this widget after revocation; they are masked from the UI and remain only in launcher process memory until another authorized response or restart. This is a runtime limitation, not data persisted by the widget.

## Português do Brasil

Todas as permissões começam **desligadas**. O widget não lê fontes locais privadas até o usuário ativar separadamente o controle correspondente em Configurações. As permissões ficam no estado local do widget. O botão liga/desliga da tela inicial pausa todas as fontes e oculta o dashboard sem alterar permissões individuais; ao ligar novamente, somente as fontes previamente autorizadas são retomadas. Quando permissões de comandos locais são desligadas, os comandos dinâmicos emitem imediatamente resultados vazios/redigidos, substituindo os últimos valores, e os arrays não persistentes de histórico de métricas são apagados. Nenhum dado do dashboard é enviado ao autor deste projeto.

| Permissão em Configurações | Fonte e dados acessados após autorização | Destino de rede |
|---|---|---|
| Sessões e uso do OpenCode | Configuração/senha do serviço OpenCode; API loopback para até 5 sessões ativas, até 2 ancestrais coordenadores por sessão ativa e até 8 mensagens de ferramenta por sessão ativa; snapshot recente da ponte (máx. 1 MiB); consultas SQLite somente leitura, últimos 30 dias e até 100 linhas de sessão | Nenhum destino remoto. A API precisa usar HTTP com IP literal loopback; redirects e proxies do ambiente são desativados |
| Telemetria Linux | Contadores de CPU/memória/swap em `/proc`; nomes e uso de recursos dos 8 principais processos; uso/categorias do sistema de arquivos raiz; contadores legíveis de GPU | Nenhum |
| Cotações | Consulta fixa de referência USD/BRL/EUR | `https://api.frankfurter.dev` (a requisição expõe metadados normais de rede, como IP; não inclui dados nem identificadores do widget) |
| Uso OpenAI | Uso/custo da organização agrupado por modelo, últimos 30 dias | `https://api.openai.com`; exige chave Admin informada pelo usuário e consentimento separado |
| Uso Anthropic | Uso/custo da organização agrupado por modelo, últimos 30 dias | `https://api.anthropic.com`; exige chave analytics informada pelo usuário e consentimento separado |
| Uso OpenRouter | Uso e limites da chave/conta compartilhados entre modelos | `https://openrouter.ai`; exige chave informada pelo usuário e consentimento separado |

O catálogo de agentes instalados e as APIs Android de dispositivo, sistema, bateria e rede **não são acessados** nesta versão que prioriza privacidade. Strings de comando dos agentes não são exibidas nem executadas. Não há ação para abrir agentes instalados. Tocar nas abas não concede consentimento; cada fonte tem controle explícito em Configurações.

Chaves de provedores são estados `secret`, protegidos pelo armazenamento secreto criptografado do Omalauncher, e só são enviadas em cabeçalhos HTTPS ao host fixo do respectivo provedor quando chave e permissão estão presentes. Desligar a permissão pausa as consultas, mas mantém a chave criptografada; use **remover** para apagá-la. OpenAI/Anthropic informam uso/custo da organização, não uma quota restante universal por modelo. Limites OpenRouter são da conta/chave.

A credencial da API local OpenCode só é lida após autorizar OpenCode. A URL configurada é recusada exceto se o esquema for HTTP e o host puder ser analisado como IP literal loopback (`localhost` é rejeitado); credenciais na URL, query, fragmento, portas inválidas, redirects e proxies são rejeitados/desativados. Corpos de resposta têm limite de 4 MiB. IDs de sessão são mantidos somente em memória para associar sessões ativas, ancestrais e eventos de ferramenta; não são renderizados como texto. Entrada de ferramenta, campos de comando/caminho/descrição, prompts e títulos de sessão não são copiados ao modelo de dados do dashboard. Saídas de erro incluem somente o tipo da exceção.

As consultas SQLite usam SQL fixo e `-readonly`, omitem títulos e IDs de sessão e limitam linhas/agregados aos últimos 30 dias. `cost` representa exatamente o valor registrado pelo OpenCode; tokens nunca são convertidos em dinheiro. O runtime OWL mantém explicitamente o último valor de uma fonte HTTP quando sua URL vira `null`. Portanto, respostas HTTP de provedor/câmbio autorizadas não podem ser fisicamente apagadas pelo widget após revogação; ficam ocultas na interface e somente na memória do processo até outra resposta autorizada ou reinício. Isso é uma limitação do runtime, não dado persistido pelo widget.
