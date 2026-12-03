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
pacman -S --needed jq sqlite python
cp ai-management-center.owl ~/.config/omalauncher/widgets/
owl-check ~/.config/omalauncher/widgets/ai-management-center.owl
```

A face aparecerá na página vazia à esquerda da primeira página inicial.

## Dados e privacidade

A face lê somente dados locais:

- `android.agents`
- `android.system`
- `android.device`
- API local do OpenCode (`/api/session/active`, sessões e mensagens das sessões ativas)
- `~/.cache/ai-agent-center/state.json` como fallback da ponte
- `~/.local/share/opencode/opencode.db`

Ela lê a senha local do serviço OpenCode em `~/.local/state/opencode/service.json` para autenticar somente em uma URL HTTP de loopback. Não exporta chaves de API nem envia essa credencial a hosts remotos; redirects e proxies do ambiente são desativados. Quotas e limites externos não são exibidos porque as integrações locais não fornecem dados autenticados de cobrança.

Veja [DATA-SOURCES.md](docs/DATA-SOURCES.md), [ARCHITECTURE.md](docs/ARCHITECTURE.md) e [INSTALLATION.md](docs/INSTALLATION.md).

## Licença

MIT. Veja [LICENSE](LICENSE).
