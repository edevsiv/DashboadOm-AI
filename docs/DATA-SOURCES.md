# Data sources / Fontes de dados

## English

The dashboard deliberately separates observed data from unavailable data.

| Source | Data used |
|---|---|
| `android.agents` | Installed Linux agents, names, icons and commands |
| `android.system` | Android memory, storage, CPU and system theme |
| `android.network` (2-second interval) | Device-wide received/transmitted byte counters and live throughput |
| `android.battery` | Battery temperature and status, displayed in the battery card |
| Linux `/sys/class/kgsl`, `/sys/class/devfreq` | GPU utilization for the overview effort average only when a readable driver counter is available; no clock-based estimate |
| Linux `/proc` and `ps` | CPU ticks, RAM/swap process usage and top processes, sampled every 2 seconds |
| Linux `df` | Root filesystem usage and free space, sampled every 2 seconds |
| `android.device` | Device model |
| OpenCode local API | Active sessions, session status, active-session tool interactions and models |
| `~/.cache/ai-agent-center/state.json` | Bridge fallback for live status, sessions, activity and approvals |
| `~/.local/share/opencode/opencode.db` | Persistent sessions, model/provider IDs, input/output/reasoning/cache tokens, timestamps and recorded cost |
| Frankfurter public API | Daily USD reference rates for BRL and EUR; no API key |
| OpenAI Organization Usage/Costs API | Optional last-30-day organization usage/cost grouped by model; requires an Admin API key and permissions |
| Anthropic Organization Analytics API | Optional last-30-day organization usage/cost grouped by model; requires an analytics-scoped key |
| OpenRouter `GET /api/v1/key` | Optional key usage, key limit and remaining amount; these are shared across models |

Provider API keys are entered in Settings as password fields and stored in the launcher's encrypted secret store. They are sent only in HTTPS requests to their corresponding provider. OpenAI and Anthropic report organization usage and costs, but do not expose a universal remaining quota per model. OpenRouter exposes key/account-level limits shared across models, not per-model remaining quota. Missing permissions, unsupported plans or API errors are shown as unavailable.

The `cost` value means exactly the value recorded by OpenCode. Tokens are never converted into money. Currency conversion applies only to recorded USD costs and uses the Frankfurter/ECB reference rate, not a bank/card rate. Codex subscription usage is separate: local Codex logs do not provide the USD amount displayed by the Codex app, and OpenAI API billing is not equivalent to Codex subscription usage.

## Português do Brasil

O dashboard separa deliberadamente dados observados de dados indisponíveis.

| Fonte | Dados usados |
|---|---|
| `android.agents` | Agentes Linux instalados, nomes, ícones e comandos |
| `android.system` | Memória, armazenamento, CPU e tema do Android |
| `android.network` (intervalo de 2 s) | Contadores de bytes recebidos/enviados no dispositivo e tráfego ao vivo |
| `android.battery` | Temperatura e estado da bateria, exibidos no card Bateria |
| Linux `/sys/class/kgsl`, `/sys/class/devfreq` | Uso de GPU somente na média da Visão e se houver contador legível do driver; sem estimativa baseada em clock |
| `/proc` e `ps` do Linux | Contadores de CPU, uso de RAM/swap por processo e maiores consumidores, a cada 2 s |
| `df` do Linux | Uso e espaço livre do sistema de arquivos raiz, a cada 2 s |
| `android.device` | Modelo do dispositivo |
| API local do OpenCode | Sessões ativas, status, interações de ferramentas das sessões ativas e modelos |
| `~/.cache/ai-agent-center/state.json` | Fallback da ponte para status, sessões, atividades e aprovações |
| `~/.local/share/opencode/opencode.db` | Sessões persistidas, IDs de modelo/provedor, tokens de entrada/saída/raciocínio/cache, datas e custo registrado |
| API pública Frankfurter | Cotações diárias de referência USD para BRL e EUR; sem chave de API |
| API OpenAI Organization Usage/Costs | Uso/custo opcional da organização nos últimos 30 dias, agrupado por modelo; exige chave Admin e permissões |
| API Anthropic Organization Analytics | Uso/custo opcional da organização nos últimos 30 dias, agrupado por modelo; exige chave com escopo analytics |
| OpenRouter `GET /api/v1/key` | Uso, limite e restante opcionais da chave; valores compartilhados entre modelos |

As chaves são informadas em campos de senha nas Configurações e armazenadas no cofre secreto criptografado do launcher. São enviadas apenas por HTTPS ao respectivo provedor. OpenAI e Anthropic informam uso/custo da organização, mas não uma quota restante universal por modelo. OpenRouter informa limites da chave/conta compartilhados entre modelos, não quota restante individual. Falta de permissão, plano incompatível ou erro de API aparece como indisponível.

O campo `cost` significa exatamente o valor registrado pelo OpenCode. Tokens nunca são convertidos em dinheiro. A conversão aplica-se somente a custos USD registrados e usa a taxa de referência Frankfurter/BCE, não a taxa de banco/cartão. O uso da assinatura Codex é separado: logs locais do Codex não fornecem o valor em USD exibido pelo aplicativo, e a cobrança da API OpenAI não equivale ao uso da assinatura Codex.

O gráfico de esforço da Visão calcula a média aritmética das métricas disponíveis (CPU, RAM e GPU). GPU pode ficar indisponível em Android/proot quando o host não expõe contador; nenhum valor é estimado.
