# Auditoria de segurança e privacidade — Dashboard IA

**Data:** 4 de dezembro de 2026
**Escopo:** `ai-management-center.owl`, configuração de fontes, chamadas de rede, estado/segredos, consultas locais, telas e assets publicados no repositório.
**Método:** revisão estática de todas as fontes/handlers e documentação; `owl-check` ligado/desligado; geração de imagens por variantes OWL isoladas com consentimentos falsos; inspeção de assets e histórico. Nenhuma permissão real nem chamada de API foi ativada durante a geração.

## Resultado

As leituras locais e chamadas externas condicionáveis começam desativadas. O usuário autoriza cada categoria em Configurações; cada provedor externo também exige consentimento separado e sua própria chave. O botão liga/desliga pausa fontes condicionáveis e limpa históricos derivados. Exceção: `android.network` nativo continua sendo amostrado enquanto a face está visível, mesmo sem aceite e com o botão mestre desligado; Configurações explica que o aceite controla uso, cálculo, histórico e exibição, não a leitura nativa.

**Estado da árvore auditada:** controles locais atualizados, capturas sem telemetria e blobs antigos de captura removidos dos commits alcançáveis de `main`. `owl-check` compila ligado/desligado. A limpeza não alcança forks/clones/caches externos. Não é certificação do runtime Omalauncher, Android, OpenCode, provedores ou dispositivo.

## Achados iniciais e correções

### A-01 — Coleta local automática sem autorização explícita

**Severidade inicial: Alta (privacidade/consentimento) — Corrigido**

O widget iniciava leitura da API e SQLite do OpenCode, snapshot da ponte, sistema Android/Linux e processos ao ser mostrado, sem uma escolha do usuário em Configurações.

**Correção:** permissões persistentes `consentOpenCode` e `consentSystem`, ambas `false` por padrão, condicionam os comandos/fontes e o modelo renderizado. A tela mostra um aviso com acesso desligado e fornece as autorizações em Configurações. Consultas SQLite e OpenCode só rodam após opt-in.

### A-02 — Fontes Android intrinsecamente não condicionáveis por estado do widget

**Severidade inicial: Alta (consentimento) — Mitigado por remoção**

`android.agents`, `android.system`, `android.device`, `android.battery` e `android.network` eram declarações de fonte sempre ativas. A linguagem OWL não permite envolvê-las em uma expressão condicional; esconder seus resultados na interface não impediria a leitura.

**Mitigação original:** removi as declarações nativas, que não podem ser condicionadas por consentimento OWL. A versão 2.4.3 adiciona somente a bateria via comando CLI `omalauncher battery`, condicionado por `consentAndroidBattery` e pelo botão mestre; não declara `android.*`. Outras fontes Android de dispositivo/sistema/rede continuam sem coleta. Configurações explica todos os campos antes de mostrar o botão de aceite.

### A-03 — Telemetria Linux e nomes de processos sem consentimento

**Severidade inicial: Média — Corrigido**

Comandos para `/proc`, `ps`, `df`, `du` e contadores de GPU eram executados automaticamente. Nomes de processos podem revelar atividade do usuário.

**Correção:** todos esses comandos são condicionados a `consentSystem`, inicialmente falso. Também são mascarados os valores derivados e históricos quando a permissão está desligada.

### A-04 — Consultas externas sem consentimento separado

**Severidade inicial: Média — Corrigido**

A cotação Frankfurter era consultada automaticamente. A inclusão de uma chave de provedor habilitava consultas de uso/custo, sem um controle específico e independente para autorizar esse compartilhamento.

**Correção:** câmbio e cada API (OpenAI, Anthropic, OpenRouter) têm permissões persistentes independentes, todas desligadas por padrão. A URL é nula sem a permissão correspondente; provedores também exigem chave. Desligar a permissão pausa solicitações. Chaves permanecem em estado `secret` criptografado até o usuário removê-las.

### A-05 — Metadados privados desnecessários na interface

**Severidade inicial: Média — Corrigido**

O fallback do catálogo de agentes podia mostrar `a.command`; uma linha de sessão podia recorrer ao ID da sessão como título. Isso poderia expor comandos configurados ou identificadores.

**Correção:** o catálogo Android foi removido; a interface não lê/exibe/executa strings de comando. Sessões usam título genérico, não ID. A API mantém IDs somente em memória para relacionar sessões ativas, ancestrais e eventos no grafo; eles não são renderizados como texto. A projeção não copia prompts, entradas de ferramenta, caminhos ou descrições de ferramenta. O SQLite não seleciona IDs.

### A-06 — Consulta local de histórico amplo e sem modo somente leitura

**Severidade inicial: Média — Corrigido**

Agregados SQLite cobriam todo o histórico, e o comando não declarava abertura somente leitura. A API consultava uma listagem recente de sessões concluídas para localizar metadados, além das sessões ativas.

**Correção:** as consultas usam `sqlite3 -readonly`, SQL constante, janela de 30 dias e no máximo 100 linhas de sessão; títulos e IDs não são selecionados pelo SQLite. A API não lista mais histórico: busca somente até cinco sessões ativas e, para contexto, até dois ancestrais por sessão, além de até oito mensagens de ferramenta por sessão ativa.

### A-07 — Proteção insuficiente contra destino indevido e resposta excessiva da API local

**Severidade inicial: Alta, condicional à configuração local — Corrigido/reforçado**

A credencial Basic depende da URL em `~/.local/state/opencode/service.json`. Aceitar hostname `localhost` ainda dependeria de resolução de nome local; corpos de resposta não tinham limite explícito.

**Correção:** somente HTTP com host analisado como IP literal loopback é aceito (`localhost` é recusado); usuário/senha na URL, query, fragmento e porta inválida são recusados. Redirects e proxies do ambiente são desativados. Cada corpo de resposta é limitado a 4 MiB, cada requisição tem timeout de 1 s e IDs de sessão são escapados no caminho. Erros expõem somente o tipo da exceção.

### A-08 — Snapshot da ponte sem limite próprio de arquivo

**Severidade inicial: Baixa/Média (disponibilidade) — Corrigido**

O snapshot local podia ser lido integralmente antes da projeção JSON.

**Correção:** só se lê `state.json` quando o tamanho informado é de até 1 MiB; a fonte produz uma projeção de campos permitidos e substitui títulos/detalhes por valores genéricos. Snapshots antigos não alimentam a interface.

### A-09 — Capturas versionadas continham telemetria real

**Severidade inicial: Média (exposição de metadados) — Corrigido no estado atual do repositório**

As capturas e o GIF anteriores continham contagens, modelos, atividade de ferramentas e nomes de processos observados no dispositivo de desenvolvimento.

**Correção:** todas as imagens e o GIF na árvore atual foram regenerados com todas as permissões desligadas. Não incluem dados de sessão, dispositivo, processos, provedor ou conta.

**Situação antes desta atualização:** os blobs antigos continuavam nos commits públicos; a mitigação inicial apenas trocou os arquivos da árvore atual.

**Remediação executada nesta atualização:** os blobs de `assets/` foram removidos dos commits antigos alcançáveis de `main`; as capturas atuais, geradas sem consentimento em variantes isoladas, foram adicionadas novamente no topo. A branch reescrita foi publicada com force-push autorizado pelo pedido, e `main` foi sincronizada/validada localmente. Cópias já clonadas, forks, Pull Requests antigos e caches do GitHub continuam fora do controle desta branch.

### A-10 — Ausência de controle rápido para pausar o dashboard

**Severidade inicial: Baixa (controle do usuário) — Corrigido**

Não havia um botão na face para suspender rapidamente toda a atualização e coleta, mantendo as autorizações específicas intactas.

**Correção original:** adicionado controle persistente `dashboardEnabled` na tela inicial. Para fontes condicionáveis, desligar oculta o conteúdo e interrompe fontes locais/remotas; o cartão desligado mantém um botão de ligar. As permissões individuais são preservadas. Desde a versão 2.4.4, `android.network` é uma exceção nativa que não pode ser pausada pelo widget (A-13) e isso é informado antes do consentimento.

### A-11 — Valores de comandos locais ficavam retidos após revogação

**Severidade inicial: Baixa (retenção em memória) — Mitigado**

Comandos dinâmicos desligados retornavam `null`, podendo manter o último resultado local no runtime.

**Correção:** ao desligar dashboard ou consentimento, comandos de OpenCode/telemetria agora executam um comando constante que retorna JSON vazio ou saída vazia. A mudança de estado reavalia a fonte e substitui seu último resultado. Históricos de métricas foram migrados para estados voláteis (não persistentes) e handlers limpam os arrays imediatamente quando consentimento ou dashboard são desligados.

**Limite do runtime:** as fontes HTTP remotas usam `http(null)`, que, pela especificação OWL, mantém a última resposta em memória. O widget mascara esses valores e interrompe novas requisições, mas não pode zerar fisicamente o cache HTTP sem uma mudança no runtime Omalauncher. Esse resto fica restrito às respostas de câmbio/provedores que o usuário optou por consultar e permanece até nova resposta autorizada ou reinício do widget/launcher.

### A-12 — Métricas do sistema desconectadas de fontes reais

**Severidade: Média (funcionalidade/telemetria) — Corrigido parcialmente com limites documentados**

RAM, bateria e rede ainda estavam associadas a objetos/valores vazios após a remoção das fontes Android. Assim, habilitar o consentimento Linux não podia preencher essas métricas; o cartão de GPU também depende de um nó sysfs que pode não estar exposto no proot.

**Correção:** RAM agora usa `/proc/meminfo` sob `consentSystem`; os cards de visão geral usam memória, armazenamento e contagem de núcleos derivados das fontes Linux; bateria usa `omalauncher battery`, gated por consentimento Android próprio e `dashboardEnabled`. O cartão de rede usa `android.network`, deriva velocidades pelos deltas de `rx`/`tx` sobre `uptime` e mantém até 60 amostras voláteis. Baseline é reiniciado ao aceitar/retomar; revogação e botão mestre apagam dados derivados/históricos.

**Consentimento Android:** a tela de Configurações explica antes do aceite que serão lidos nível, estado/carregamento, temperatura, tensão, saúde, tipo de conexão, tecnologia e ciclos da bateria; informa os dados excluídos, que o resultado fica local/não persistido, e instrui liberar o acesso de bateria do Omalauncher nas configurações Android. Não coletamos localização, contatos, mensagens, notificações, apps ou tráfego de rede.

**Limite OWL:** a fonte nativa `android.network` não pode ser condicionada a estado do widget, não tem permissão de runtime Android e não existe CLI equivalente. Assim, o consentimento controla cálculo, armazenamento derivado e exibição, mas a amostragem read-only começa enquanto a face está visível, inclusive antes do aceite e com o dashboard mestre desligado. A configuração deixa isso explícito antes do botão de aceite. Para interromper a leitura é necessário fechar/remover a face; valores brutos recentes podem permanecer na memória do launcher até substituição/reinício.

### A-13 — Rede nativa não possui gate de leitura no runtime OWL

**Severidade: Média (limite de consentimento) — Mitigação explícita; suporte do launcher necessário para gate forte**

`android.network` é a única fonte disponível neste ambiente para os contadores de bytes; não há comando `omalauncher network`, permissão Android de runtime, nem acesso Linux legível a `/proc/net` para implementar fonte CLI condicionável. Como fontes nativas Android são iniciadas quando a face está visível e não aceitam condição OWL, a leitura bruta ocorre mesmo antes de aceite.

**Mitigação:** antes de autorizar, Settings lista `rx`, `tx`, `mobileRx`, `mobileTx` e `uptime`, o caráter device-wide, ausência de conteúdo/URLs/SSID/per-app, ausência de destino remoto, e a limitação de amostragem antes do aceite. Estado consentido default false bloqueia velocidades/histórico/render; revogar e desligar o mestre limpam essas derivações e reiniciam baseline. Não se afirma que a coleta bruta foi bloqueada.

## Reauditoria após as correções

Foi feita nova leitura de todas as declarações `source`, estados `secret`/`persist`, comandos, URLs, usos dos resultados na UI e telas de Settings. A revisão confirma:

- Fontes Android declaradas: `android.network`, sem gate de leitura nativo (A-13), e comando `omalauncher battery`, gated por autorização própria e pelo botão mestre. As demais fontes Android não são declaradas.
- OpenCode, Linux, câmbio e cada provedor dependem de controles de consentimento explícitos, com estado inicial falso.
- O controle mestre da tela inicial pausa também fontes já autorizadas e preserva as escolhas individuais para retomada explícita.
- O estado padrão não executa comandos locais privados nem faz solicitações HTTP de provedor/câmbio. A bateria Android fica desligada até consentimento próprio; a rede nativa é lida enquanto a face está visível, mas sem cálculo/histórico/exibição até aceite.
- Revogar consentimento substitui imediatamente resultados de comandos locais por saídas vazias e apaga arrays não persistentes de métricas; valores HTTP em cache são mascarados, mas não podem ser apagados pelo OWL atual (A-11).
- SQL é fixo, somente leitura e limitado a 30 dias; a API não busca sessões concluídas.
- A URL autenticada local exige IP loopback literal; redirects/proxies são bloqueados e respostas limitadas.
- Não há interpolação de valores externos em comandos shell; os comandos são constantes. Comandos configurados de agente não são mostrados nem executados.
- Capturas/GIF atuais foram gerados em variantes isoladas com todas as permissões desligadas; não usam dados do dispositivo/conta.
- Blobs antigos de screenshot deixam de ser alcançáveis por `main` após a reescrita de histórico; forks/clones/caches externos permanecem fora do alcance.

## Verificações executadas

- `owl-check ai-management-center.owl`: compilação/prévia com permissões padrão desligadas; também validada uma variante temporária consentida para confirmar valores de RAM, armazenamento, CPU e bateria, sem alterar estado persistente do widget instalado.
- `owl-check` concluiu nos estados ligado e desligado; `owl-send` alternou o controle mestre sem alterar o arquivo do widget.
- Capturas dos seis separadores, modos da Rede, detalhes do Sistema e estado desligado geradas em cópias temporárias com permissões falsas; estado/capturas de usuário ativo não foram lidos.
- `git diff --check` executado durante a revisão.
- `git rev-list --objects main` confirma que os únicos blobs sob `assets/` são os atuais, adicionados depois dos commits reescritos; o clone local foi coletado após expiração dos reflogs.
- Pull request da loja aberto: [#742](https://github.com/SimonSchubert/omarchy-widgets/pull/742), descrição informada abaixo.
- Inspeção estática de fontes Android, consultas SQLite, comandos, hosts, controles de consentimento e caminhos de renderização após revogação.

Não habilitei permissões persistentes no widget nem inseri chaves. A variante temporária de teste consultou apenas as métricas Linux e `omalauncher battery` disponíveis nesta instalação para verificar o fluxo de gráficos; nenhum dado foi enviado remotamente ou incluído em capturas commitadas. Não fiz testes de exploração ou servidor HTTP falso.

## Riscos residuais e limitações

1. **Cache HTTP:** resposta opt-in de câmbio/provedor permanece em memória depois que a URL vira `null`, conforme o runtime OWL; widget mascara e pausa, mas não limpa o objeto sem suporte do launcher. Esse é o único cache de fonte privada que não conseguimos invalidar localmente.
2. **Forks/clones:** reescrita limpa os blobs de `assets/` dos commits alcançáveis em `main`, não cópias já clonadas, forks, Pull Requests anteriores ou caches não alcançáveis do GitHub.
3. **HTTP loopback:** a API local usa HTTP sem criptografia. Restringir a IP loopback impede encaminhamento remoto por URL, mas não protege contra processo local comprometido/interceptador nem substituição maliciosa do arquivo de serviço.
4. **Cofre de segredos/runtime:** proteção em repouso das chaves depende da implementação e do dispositivo Omalauncher; o widget não controla essa camada.
5. **Fonte/uso real:** quando opt-in, métricas de processo, sessões, custos e dados de provedor são exibidos localmente na tela. Pessoas com acesso ao dispositivo podem observá-los.
6. **Loja:** esta auditoria é estática e limitada ao widget. Não substitui a revisão automatizada/manual da loja, auditoria do runtime/dependências, verificação da proteção de segredos nem revisão de permissões no Android.
7. **Fonte Android de rede:** a leitura nativa de contadores não pode ser pausada por estado do widget e ocorre enquanto a face está visível; somente derivações e apresentação obedecem ao consentimento (A-13). Requer suporte futuro do launcher para um gate de leitura real.
8. **Fontes Android nativas restantes:** não são declaradas. A fonte CLI da bateria é gateável, mas depende do acesso do Omalauncher configurado no Android; quando indisponível, a leitura falha e o cartão fica sem valor.

O verificador local da loja (`owl.jar review`) compila/lista o face, mas acusa duas expressões `cmd(...)` dinâmicas como erros de construção segura e alerta sobre intervalos de polling. Esses comandos usam scripts constantes e condições explícitas de consentimento, sem texto de usuário interpolado; o PR #742 informa o resultado e aguarda revisão humana dos mantenedores antes de merge.

## Conclusão

O conteúdo atual usa consentimento por padrão para fontes que o runtime permite condicionar. Bateria tem gate de leitura; rede nativa não, e o limite é explicado antes do aceite, que libera somente derivação/histórico/exibição. As capturas antigas foram retiradas do histórico alcançável da branch principal e resultados/históricos de comandos locais são invalidados na revogação. Não há afirmação de risco zero: cache HTTP conforme A-11, leitura nativa de rede conforme A-13, cópias externas e riscos do runtime/dispositivo permanecem explícitos.
