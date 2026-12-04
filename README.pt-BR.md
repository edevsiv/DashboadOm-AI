# Dashboard IA

![Visão geral](assets/01-overview.png)

Uma face interativa do Omalauncher para monitorar agentes de IA, sessões, modelos, ferramentas e consumo de tokens.

## Recursos

- Estado operacional ao vivo da API local do OpenCode, com `~/.cache/ai-agent-center/state.json` como fallback.
- Dados reais de sessões, modelos, tokens, cache e custos do SQLite do OpenCode.
- Cards responsivos com detalhes contextuais ao toque.
- Seleção de modelo com detalhamento de tokens, cache, provedor, agentes e datas.
- Fluxo ao vivo com coordenador, orquestração de tarefas, agentes/subagentes ativos, modelo de cada agente e atividade recente de ferramentas.
- Rastro de execução ordenado pelos horários das ferramentas e árvore de tarefas; sessões encerradas não aparecem, exceto coordenadores necessários, e snapshots antigos da ponte são ignorados.
- Gráficos de gastos que são atualizados ao selecionar um modelo.
- Aba Sistema com cards uniformes na ordem CPU, RAM, SWAP, armazenamento, bateria e rede; CPU inclui barras por núcleo e a temperatura da bateria aparece no próprio card de bateria.
- Consultas opcionais às APIs OpenAI Admin, Anthropic Analytics e OpenRouter. As chaves são guardadas como segredos criptografados pelo launcher; custos/uso por modelo dependem das permissões da conta. Limites compartilhados são identificados como compartilhados, sem inventar quotas por modelo.
- Resumo de esforço do hardware na Visão, calculado pela média das métricas disponíveis de CPU, RAM e GPU.
- Configurações de intervalo, economia em ociosidade, idioma e moeda.
- Gráfico diário expansível para 7, 10, 15 ou 30 dias, com filtro independente por modelo e agregação de variantes pelo ID normalizado.
- Cores nativas do tema e face em tela cheia com `page: -1`.
- Nenhum valor inventado de quota, limite ou preço. OpenAI e Anthropic não fornecem quota restante universal por modelo; OpenRouter informa limites da chave compartilhados entre modelos.

## Telas

### Visão geral

![Visão geral](assets/01-overview.png)

### Agentes

![Agentes](assets/02-agents.png)

### Modelos

![Modelos](assets/03-models.png)

### Rede de agentes

![Rede de agentes](assets/04-network.png)

A aba Rede também inclui o rastro de execução e a árvore de tarefas ativas:

| Rastro de execução | Árvore de tarefas ativas |
|---|---|
| ![Rastro da rede](assets/07-network-trace.png) | ![Árvore de tarefas](assets/08-network-tree.png) |

### Sistema

![Sistema](assets/06-system.png)

Os detalhes expansíveis também estão capturados separadamente:

| Detalhe da visão | Inspeção do modelo | Gastos filtrados |
|---|---|---|
| ![Detalhe da visão](assets/screens/overview-active-detail.png) | ![Inspeção do modelo](assets/screens/model-inspection.png) | ![Gastos filtrados](assets/screens/spending-filtered.png) |

| Memória | CPU | Swap | Armazenamento |
|---|---|---|---|
| ![Detalhe de memória](assets/screens/system-memory.png) | ![Detalhe de CPU](assets/screens/system-cpu.png) | ![Detalhe de swap](assets/screens/system-swap.png) | ![Detalhe de armazenamento](assets/screens/system-storage.png) |

| Rede | Bateria | Maiores processos |
|---|---|---|
| ![Detalhe de rede](assets/screens/system-network.png) | ![Detalhe de bateria](assets/screens/system-battery.png) | ![Detalhe de processos](assets/screens/system-processes.png) |

Configurações e o histórico de tokens ampliado são telas do launcher abertas pelos controles de engrenagem e do gráfico. Os controles e comportamentos estão descritos em [INSTALLATION.md](docs/INSTALLATION.md) e [VALIDATION.md](docs/VALIDATION.md); a prévia do `owl-check` mostra a face, mas não ativa as telas sobrepostas do launcher.

### Demonstração

![Demonstração do dashboard](assets/demo.gif)

### Gastos

![Gastos](assets/05-spending.png)

## Instalação

```bash
pacman -S --needed bash coreutils gawk jq sqlite python procps-ng
cp ai-management-center.owl ~/.config/omalauncher/widgets/
owl-check ~/.config/omalauncher/widgets/ai-management-center.owl
```

A face aparecerá na página vazia à esquerda da primeira página inicial.

## Dados e privacidade

A face lê dados locais e consulta cotações públicas diárias:

- `android.agents`
- `android.system`
- `android.device`
- API local do OpenCode (`/api/session/active`, sessões e mensagens das sessões ativas)
- `~/.cache/ai-agent-center/state.json` como fallback recente da ponte
- `~/.local/share/opencode/opencode.db`
- API pública Frankfurter para cotações de referência USD/BRL/EUR

Ela lê a senha local do serviço OpenCode em `~/.local/state/opencode/service.json` para autenticar somente em uma URL HTTP de loopback. Não envia essa credencial a hosts remotos; redirects e proxies do ambiente são desativados. Chaves opcionais de provedores ficam no cofre criptografado do Omalauncher e são enviadas apenas à API HTTPS correspondente. Veja [DATA-SOURCES.md](docs/DATA-SOURCES.md) para escopos e limitações.

O painel de gastos usa o custo registrado no banco local do OpenCode. Se esse campo estiver zerado, o dashboard não estima dinheiro a partir dos tokens. O uso da assinatura no aplicativo Codex é separado: os logs locais têm contagem de tokens, não o valor em USD mostrado pelo aplicativo; cobrança da API OpenAI também não equivale ao uso da assinatura Codex. A conversão USD para BRL/EUR usa a cotação de referência diária da API pública Frankfurter.

Veja [DATA-SOURCES.md](docs/DATA-SOURCES.md), [ARCHITECTURE.md](docs/ARCHITECTURE.md) e [INSTALLATION.md](docs/INSTALLATION.md).

## Licença

MIT. Veja [LICENSE](LICENSE).
