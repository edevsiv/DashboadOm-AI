# Dashboard IA

![Visão geral](assets/01-overview.png)

Uma face interativa do Omalauncher para monitorar agentes de IA, sessões, modelos, ferramentas e consumo de tokens.

## Recursos

- Estado operacional ao vivo da API local do OpenCode, com `~/.cache/ai-agent-center/state.json` como fallback.
- Dados reais de sessões, modelos, tokens, cache e custos do SQLite do OpenCode.
- Cards responsivos com detalhes contextuais ao toque.
- Seleção de modelo com detalhamento de tokens, cache, provedor, agentes e datas.
- Visualização de escritório de agentes com status e conexões de ferramentas observadas.
- Gráficos de gastos que são atualizados ao selecionar um modelo.
- Aba Sistema ao vivo, com amostragem a cada 2 s de CPU/RAM/swap/armazenamento/rede, gráficos alinhados às cores do tema, temperatura da bateria e sensores térmicos quando expostos pelo Android, além de detalhes por métrica e processos que mais consomem CPU/RAM.
- Configurações de intervalo, economia em ociosidade, idioma e moeda.
- Gráfico diário expansível para 7, 10, 15 ou 30 dias.
- Cores nativas do tema e face em tela cheia com `page: -1`.
- Nenhum valor inventado de quota, limite ou preço.

## Telas

### Visão geral

![Visão geral](assets/01-overview.png)

### Agentes

![Agentes](assets/02-agents.png)

### Modelos

![Modelos](assets/03-models.png)

### Rede de agentes

![Rede de agentes](assets/04-network.png)

### Gastos

![Gastos](assets/05-spending.png)

## Instalação

```bash
pacman -S --needed jq sqlite python procps-ng btop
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
- `~/.cache/ai-agent-center/state.json` como fallback da ponte
- `~/.local/share/opencode/opencode.db`
- API pública Frankfurter para cotações de referência USD/BRL/EUR

Ela lê a senha local do serviço OpenCode em `~/.local/state/opencode/service.json` para autenticar somente em uma URL HTTP de loopback. Não exporta chaves de API nem envia essa credencial a hosts remotos; redirects e proxies do ambiente são desativados. Quotas e limites externos não são exibidos porque as integrações locais não fornecem dados autenticados de cobrança.

O painel de gastos usa o custo registrado no banco local do OpenCode. Se esse campo estiver zerado, o dashboard não estima dinheiro a partir dos tokens. O uso da assinatura no aplicativo Codex é separado: os logs locais têm contagem de tokens, não o valor em USD mostrado pelo aplicativo; cobrança da API OpenAI também não equivale ao uso da assinatura Codex. A conversão USD para BRL/EUR usa a cotação de referência diária da API pública Frankfurter.

Veja [DATA-SOURCES.md](docs/DATA-SOURCES.md), [ARCHITECTURE.md](docs/ARCHITECTURE.md) e [INSTALLATION.md](docs/INSTALLATION.md).

## Licença

MIT. Veja [LICENSE](LICENSE).
