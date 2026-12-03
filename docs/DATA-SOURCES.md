# Data sources / Fontes de dados

## English

The dashboard deliberately separates observed data from unavailable data.

| Source | Data used |
|---|---|
| `android.agents` | Installed Linux agents, names, icons and commands |
| `android.system` | Android memory, storage, CPU and system theme |
| `android.device` | Device model |
| OpenCode local API | Active sessions, session status, active-session tool interactions and models |
| `~/.cache/ai-agent-center/state.json` | Bridge fallback for live status, sessions, activity and approvals |
| `~/.local/share/opencode/opencode.db` | Persistent sessions, model/provider IDs, input/output/reasoning/cache tokens, timestamps and recorded cost |

The dashboard does not display provider quotas, rate limits, billing balances or catalog pricing. Those values require provider-specific authenticated APIs and are not safely available from the local sources.

The `cost` value means exactly the value recorded by OpenCode. Tokens are never converted into money.

## Português do Brasil

O dashboard separa deliberadamente dados observados de dados indisponíveis.

| Fonte | Dados usados |
|---|---|
| `android.agents` | Agentes Linux instalados, nomes, ícones e comandos |
| `android.system` | Memória, armazenamento, CPU e tema do Android |
| `android.device` | Modelo do dispositivo |
| API local do OpenCode | Sessões ativas, status, interações de ferramentas das sessões ativas e modelos |
| `~/.cache/ai-agent-center/state.json` | Fallback da ponte para status, sessões, atividades e aprovações |
| `~/.local/share/opencode/opencode.db` | Sessões persistidas, IDs de modelo/provedor, tokens de entrada/saída/raciocínio/cache, datas e custo registrado |

O dashboard não mostra quotas, limites de requisição, saldo de cobrança ou preços de catálogo. Esses dados exigem APIs autenticadas específicas de cada provedor e não estão disponíveis com segurança nas fontes locais.

O campo `cost` significa exatamente o valor registrado pelo OpenCode. Tokens nunca são convertidos em dinheiro.
