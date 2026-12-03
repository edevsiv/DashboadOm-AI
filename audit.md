# Auditoria de segurança — Dashboard IA

**Data:** 3 de dezembro de 2026  
**Escopo:** revisão estática de alto nível da face `ai-management-center.owl` e da documentação de fontes/arquitetura.  
**Resultado:** não foi identificada execução de comandos controlada por entrada remota nem envio intencional de dados para terceiros no fluxo normal. Há riscos de privacidade e de validação de destino que devem ser tratados antes de considerar os dados estritamente locais/confiáveis.

## Resumo executivo

O dashboard é observacional e lê a API local do OpenCode, um banco SQLite e um snapshot da ponte. Não há ações para enviar prompts, aprovar ferramentas ou interromper sessões. A principal preocupação de segurança é que a URL lida de `~/.local/state/opencode/service.json` determina o destino para o qual a senha Basic será enviada, sem validação de esquema/host. Além disso, nomes de sessão e trechos de comandos/caminhos de ferramentas podem revelar dados privados na interface.

## Achados

### A-01 — Destino da autenticação Basic não é validado

**Severidade: Alta (condicional à configuração local)**  
**Evidência:** `ai-management-center.owl`, linhas 27–36: a fonte lê `cfg['url']`, concatena `opencode:` com `cfg['password']`, forma um cabeçalho Basic e faz requisições a `base + path`. Não há validação explícita de esquema, host ou porta.

Se o arquivo de serviço for alterado (por malware, configuração comprometida ou permissões inadequadas), a senha pode ser enviada a um host controlado por terceiro. URLs sem HTTPS também podem expor a credencial na rede. O arquivo de configuração é local, mas isso não elimina o risco de encaminhamento acidental ou de comprometimento local.

**Recomendação:** aceitar apenas `http` para loopback (`localhost`, `127.0.0.1` ou `::1`) ou `https` para um destino explicitamente permitido; rejeitar usuário/senha embutidos, redirects para outro host e esquemas inesperados. Não encaminhar o cabeçalho Authorization em redirects. Proteger o arquivo de serviço com permissões restritas e evitar registrar URL ou credenciais.

### A-02 — Dados potencialmente sensíveis aparecem sem redação

**Severidade: Média**  
**Evidência:** linhas 51–52 e 71–80 coletam título de sessão, agente, nome da ferramenta e até 240 caracteres de `command`, `path` ou `description`; linhas 277–280 e 463–479 exibem atividade/detalhes. O código não exibe conteúdo de mensagens de texto, mas comandos e caminhos podem conter nomes de usuário, nomes de arquivos, argumentos ou outros dados confidenciais.

Qualquer pessoa com acesso visual à tela, captura de tela, gravação ou espelhamento do dispositivo pode observar essas informações. O dashboard também mostra metadados de sessões, agentes e consumo extraídos do banco local.

**Recomendação:** ocultar argumentos/comandos por padrão e permitir revelação explícita; remover caminhos absolutos e mascarar tokens/segredos comuns antes de renderizar. Oferecer uma opção de privacidade que desative atividade detalhada e títulos de sessão.

### A-03 — Grande escopo de leitura de dados locais

**Severidade: Baixa (impacto de privacidade)**  
**Evidência:** linhas 100–102 leem até 100 sessões do SQLite, agregados de todo o histórico e dados diários; linhas 105–143 carregam campos do snapshot `state.json`, incluindo atividade, aprovações e sessões. A interface agrega e exibe parte desses dados.

O código não envia intencionalmente esses dados para fora do dispositivo, mas eles são dados operacionais privados e a exposição depende das permissões locais e de quem pode ver a tela. O fallback pode conter campos além dos necessários, embora a interface use apenas alguns.

**Recomendação:** reduzir a coleta aos campos/quantidades realmente exibidos, documentar a retenção das fontes e garantir permissões restritas no banco e no snapshot. Preferir projeção explícita de campos no fallback em vez de carregar estruturas arbitrárias.

## Controles observados

- Consultas ao SQLite usam SQL constante, sem interpolar dados de sessão na query.
- O código não executa os comandos observados; eles são tratados como texto para exibição.
- A exceção da API é reduzida ao tipo (`type(error).__name__`), evitando imprimir detalhes potencialmente sensíveis.
- As requisições têm timeouts; mensagens detalhadas são limitadas em tamanho.
- A documentação afirma que a face é observacional e não envia prompts, interrompe sessões ou aprova chamadas de ferramentas.

## Limitações

Esta é uma revisão estática e de alto nível do arquivo OWL e da documentação indicada. Não foram executados testes dinâmicos, análise do runtime do Omalauncher/OpenCode, revisão das permissões efetivas dos arquivos, nem inspeção de todos os componentes externos. As conclusões sobre transporte e autenticação dependem da configuração real do serviço. A auditoria não certifica a segurança do sistema hospedeiro.

## Prioridades sugeridas

1. Validar estritamente host/esquema da URL e impedir encaminhamento de credenciais em redirects.
2. Reduzir ou mascarar detalhes de ferramentas e títulos sensíveis na UI.
3. Restringir permissões dos arquivos de configuração/snapshot e minimizar os dados locais lidos.
