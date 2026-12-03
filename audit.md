# Auditoria de segurança — Dashboard IA

**Revisão inicial:** 3 de dezembro de 2026
**Reauditoria:** 3 de dezembro de 2026
**Escopo:** revisão estática de `ai-management-center.owl` e documentação relacionada, incluindo validação das correções aplicadas.
**Resultado atual:** as duas falhas reportadas foram corrigidas no widget ativo. Permanece um risco residual baixo de privacidade por se tratar de dados operacionais locais exibidos na tela e por agregados históricos ainda serem consultados.

## Achados iniciais e correções verificadas

### A-01 — Destino da autenticação Basic não era validado

**Inicial: Alta, condicional à configuração local — Corrigido**

Antes, o widget usava a URL do arquivo `~/.local/state/opencode/service.json` diretamente e enviava a senha Basic sem verificar o destino.

**Correção verificada:** a URL agora é analisada e aceita somente como HTTP em loopback (`localhost` ou endereço IP loopback). São rejeitados usuário/senha embutidos, query string e fragmento. O cliente não usa proxies do ambiente e bloqueia redirects, evitando encaminhar Authorization a outro destino. Os IDs de sessão são escapados antes de compor o caminho da API.

**Risco residual:** a comunicação HTTP local não fornece criptografia contra outro processo local com capacidade de interceptar/trafegar no loopback. A proteção do arquivo de serviço e do próprio host continua fora do escopo do widget. A senha é lida desse arquivo para autenticação, não exibida nem registrada pelo código revisado.

### A-02 — Títulos e detalhes de ferramenta podiam revelar dados privados

**Inicial: Média — Corrigido**

Antes, títulos reais de sessões e trechos de comandos, caminhos ou descrições de ferramentas eram incluídos nos dados renderizados.

**Correção verificada:** a API ao vivo agora usa título genérico e detalhe fixo `Detalhes ocultos`, sem ler `command`, `path` ou `description` da entrada da ferramenta. O fallback do snapshot aplica uma projeção de campos permitidos e também substitui títulos/detalhes por valores genéricos. O snapshot bruto deixou de ser uma fonte direta da UI. O título de sessão foi removido da consulta SQLite.

**Risco residual:** nomes de agentes/ferramentas, modelos, status, horários e estatísticas ainda são metadados operacionais mostrados na interface. Pessoas com acesso à tela podem observá-los; isso é inerente ao dashboard e não equivale à exposição de conteúdo de prompts ou comandos.

### A-03 — Leitura ampla de dados locais

**Inicial: Baixa — Mitigado parcialmente; residual baixo**

O widget ainda consulta estatísticas agregadas de custo/tokens sobre o histórico local para alimentar o painel e lê até 100 linhas recentes do banco. A consulta agora omite títulos e IDs que não são necessários para a UI. O fallback do snapshot retorna somente campos usados, sem aprovações ou estruturas arbitrárias.

**Recomendação residual:** se o modelo de privacidade exigir coleta mínima estrita, limitar também o intervalo das agregações históricas e revisar permissões do banco e do snapshot no host.

## Verificações após as correções

- URL remota, esquemas diferentes de HTTP e hosts não-loopback são recusados antes da requisição autenticada.
- Redirects e proxies de ambiente não são usados pelo cliente da API.
- Não há leitura nem renderização de entrada de comando/caminho/descrição das ferramentas na fonte ao vivo.
- A UI não recebe o snapshot bruto: a fonte de fallback sanitiza atividades e sessões por lista permitida.
- SQL permanece constante (sem interpolação de dados externos); a consulta de sessões não seleciona títulos nem IDs.
- Comandos observados não são executados pelo widget.
- `owl-check` compilou o widget ativo após as alterações.

## Conclusão da reauditoria

Não foram identificadas outras falhas de alta ou média severidade no escopo estático revisado. A-01 e A-02 estão corrigidas conforme o código inspecionado. A-03 permanece como observação de privacidade de baixo risco, não como vulnerabilidade de execução ou exfiltração identificada. Esta conclusão não cobre o runtime do Omalauncher/OpenCode, permissões efetivas no dispositivo, dependências, nem testes dinâmicos de rede.

## Limitações

Revisão estática de alto nível; não foram executados testes de exploração, testes de rede com servidor falso, análise do runtime nem inspeção das permissões dos arquivos locais. A validação dinâmica limitou-se à compilação com `owl-check`. A auditoria não certifica a segurança do sistema hospedeiro.
