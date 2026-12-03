# Data sources / Fontes de dados

## English

The dashboard deliberately separates observed data from unavailable data.

| Source | Data used |
|---|---|
| `android.agents` | Installed Linux agents, names, icons and commands |
| `android.system` | Android memory, storage, CPU and system theme |
| `android.network` (2-second interval) | Device-wide received/transmitted byte counters and live throughput |
| `android.battery` | Battery temperature and status; Linux thermal-zone/hwmon sensors are shown only when exposed by the host |
| Linux `/proc` and `ps` | CPU ticks, RAM/swap process usage and top processes, sampled every 2 seconds |
| Linux `df` | Root filesystem usage and free space, sampled every 2 seconds |
| `android.device` | Device model |
| OpenCode local API | Active sessions, session status, active-session tool interactions and models |
| `~/.cache/ai-agent-center/state.json` | Bridge fallback for live status, sessions, activity and approvals |
| `~/.local/share/opencode/opencode.db` | Persistent sessions, model/provider IDs, input/output/reasoning/cache tokens, timestamps and recorded cost |
| Frankfurter public API | Daily USD reference rates for BRL and EUR; no API key |

The dashboard does not display provider quotas, rate limits, billing balances or catalog pricing. Those values require provider-specific authenticated APIs and are not safely available from the local sources.

The `cost` value means exactly the value recorded by OpenCode. Tokens are never converted into money. Currency conversion applies only to recorded USD costs and uses the Frankfurter/ECB reference rate, not a bank/card rate. Codex subscription usage is separate: local Codex logs do not provide the USD amount displayed by the Codex app, and OpenAI API billing is not equivalent to Codex subscription usage.

## Português do Brasil

O dashboard separa deliberadamente dados observados de dados indisponíveis.

| Fonte | Dados usados |
|---|---|
| `android.agents` | Agentes Linux instalados, nomes, ícones e comandos |
| `android.system` | Memória, armazenamento, CPU e tema do Android |
| `android.network` (intervalo de 2 s) | Contadores de bytes recebidos/enviados no dispositivo e tráfego ao vivo |
| `android.battery` | Temperatura e estado da bateria; sensores térmicos Linux aparecem somente se o host os expuser |
| `/proc` e `ps` do Linux | Contadores de CPU, uso de RAM/swap por processo e maiores consumidores, a cada 2 s |
| `df` do Linux | Uso e espaço livre do sistema de arquivos raiz, a cada 2 s |
| `android.device` | Modelo do dispositivo |
| API local do OpenCode | Sessões ativas, status, interações de ferramentas das sessões ativas e modelos |
| `~/.cache/ai-agent-center/state.json` | Fallback da ponte para status, sessões, atividades e aprovações |
| `~/.local/share/opencode/opencode.db` | Sessões persistidas, IDs de modelo/provedor, tokens de entrada/saída/raciocínio/cache, datas e custo registrado |
| API pública Frankfurter | Cotações diárias de referência USD para BRL e EUR; sem chave de API |

O dashboard não mostra quotas, limites de requisição, saldo de cobrança ou preços de catálogo. Esses dados exigem APIs autenticadas específicas de cada provedor e não estão disponíveis com segurança nas fontes locais.

O campo `cost` significa exatamente o valor registrado pelo OpenCode. Tokens nunca são convertidos em dinheiro. A conversão aplica-se somente a custos USD registrados e usa a taxa de referência Frankfurter/BCE, não a taxa de banco/cartão. O uso da assinatura Codex é separado: logs locais do Codex não fornecem o valor em USD exibido pelo aplicativo, e a cobrança da API OpenAI não equivale ao uso da assinatura Codex.
