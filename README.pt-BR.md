# Dashboard IA

**Descrição para a loja:** Dashboard OpenCode com privacidade por padrão e telemetria opcional de sessões, uso e sistema.

![Visão geral](assets/01-overview.png)

Uma face interativa do Omalauncher para monitorar agentes de IA, sessões, modelos, ferramentas e consumo de tokens.

## Recursos

- Acesso à API OpenCode, ponte local e SQLite começa desligado e exige autorização explícita em Configurações; em tempo real, consulta somente sessões ativas e ancestrais necessários.
- Agregados de sessão, modelo, tokens, cache e custo registrado ficam limitados aos últimos 30 dias e são lidos em modo somente leitura.
- Cards responsivos com detalhes contextuais ao toque.
- Botão liga/desliga na tela inicial pausa todas as fontes de dados sem alterar os consentimentos salvos.
- Ao desligar uma permissão local, resultados de comandos são substituídos imediatamente por valores vazios e o histórico não persistente de métricas é apagado.
- Seleção de modelo com detalhamento de tokens, cache, provedor, agentes e datas.
- Fluxo ao vivo com coordenador, orquestração de tarefas, agentes/subagentes ativos, modelo de cada agente e atividade recente de ferramentas.
- Rastro de execução ordenado pelos horários das ferramentas e árvore de tarefas; sessões encerradas não aparecem, exceto coordenadores necessários, e snapshots antigos da ponte são ignorados.
- Gráficos de gastos que são atualizados ao selecionar um modelo.
- Telemetria Linux opcional de CPU, memória (via `/proc/meminfo`), swap, armazenamento e processos começa desligada e exige consentimento separado. A coleta da bateria Android tem autorização própria e lê somente os campos retornados por `omalauncher battery`; rede/dispositivo Android e catálogo de agentes não são coletados. GPU depende de um nó sysfs específico do aparelho que esteja acessível.
- APIs OpenAI Admin, Anthropic Analytics e OpenRouter são opcionais: cada uma exige autorização separada em Configurações e uma chave. As chaves usam o cofre criptografado do launcher; desligar a autorização pausa as consultas.
- Consultas públicas de câmbio USD também ficam desligadas até autorização separada; a requisição não envia dados do dashboard.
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

Nenhuma fonte local ou remota é acessada até a autorização correspondente ser ativada em Configurações. Quando autorizada, a face pode ler:

- API local OpenCode em loopback e `~/.cache/ai-agent-center/state.json` somente para sessões ativas/metadados de ferramentas; hosts que não sejam IPs loopback, redirects e proxies são recusados.
- `~/.local/share/opencode/opencode.db` em modo somente leitura, com consultas limitadas aos últimos 30 dias.
- `/proc`, `ps`, `df`, `du` e contadores de GPU legíveis do Linux para telemetria de sistema/processos.
- Endpoint fixo Frankfurter USD/BRL/EUR somente após consentir com consulta de câmbio.
- APIs de uso/custo dos provedores somente após consentimento por provedor e inclusão da chave.

O consentimento começa desligado, persiste neste dispositivo e pode ser revogado em Configurações. Revogar interrompe novas consultas, substitui imediatamente os resultados de comandos locais por valores vazios e apaga o histórico não persistente de métricas do sistema. A coleta Android da bateria só ocorre com autorização própria e o botão mestre ligado; se o acesso for negado, libere a permissão de bateria para o Omalauncher nas configurações Android do aplicativo. A fonte HTTP do OWL mantém a última resposta quando pausada, então valores de provedor/câmbio podem permanecer na memória do launcher até outra resposta autorizada ou reinício do widget/launcher. Chaves de provedor continuam criptografadas até serem removidas; removê-las impede consultas futuras. O widget não acessa prompts nem entradas de ferramentas, não mostra strings de comando dos agentes e não envia dados ao autor do widget. Veja [DATA-SOURCES.md](docs/DATA-SOURCES.md) para escopos e limitações.

O painel de gastos usa o custo registrado no banco local do OpenCode. Se esse campo estiver zerado, o dashboard não estima dinheiro a partir dos tokens. O uso da assinatura no aplicativo Codex é separado: os logs locais têm contagem de tokens, não o valor em USD mostrado pelo aplicativo; cobrança da API OpenAI também não equivale ao uso da assinatura Codex. A conversão USD para BRL/EUR usa Frankfurter somente com autorização em Configurações.

Veja [DATA-SOURCES.md](docs/DATA-SOURCES.md), [ARCHITECTURE.md](docs/ARCHITECTURE.md) e [INSTALLATION.md](docs/INSTALLATION.md).

## Licença

MIT. Veja [LICENSE](LICENSE).
