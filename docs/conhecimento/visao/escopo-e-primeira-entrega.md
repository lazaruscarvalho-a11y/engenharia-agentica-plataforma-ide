# Escopo da primeira entrega

<a id="k-escopo-da-primeira-entrega"></a>

A primeira entrega pretende permitir que o engenheiro obtenha a distribuição Git autorizada, compreenda repositórios selecionados e use esse conhecimento com agentes para refinar uma atividade em um Workspace. A equipe deve conseguir recuperar decisões e recursos pertinentes, receber avisos quando uma dúvida, lacuna ou incoerência for percebida e tornar a vê-los quando afetarem uma decisão. O recorte funcional inclui compreensão, refinamento e planejamento de arquitetura, software, infraestrutura, testes e validações. Pode usar clientes existentes antes de uma interface gráfica própria. [Escopo de referência][escopo] · [Uso na primeira entrega][s3-produto].

A [visão da IDE](visao-e-objetivos.md#k-jornadas-da-visao) também abrange implementação supervisionada, revisão, PR, CI/CD, homologação, incidentes, hotfix e GMUD. Cada ampliação operacional exige especificação validada, controles, direitos e prova próprios. Layout final, stack, SLAs e limiares quantitativos continuam em discovery. A construção externa é progressiva, portátil e verificável com simuladores e dados sintéticos. Internalização, integrações reais, dados do banco e produção dependem de ambiente e profissionais autorizados. [Fronteiras][fronteiras] · [Capacidades](capacidades.md).

<a id="k-escopo-pe-01"></a>

## PE-01 · Distribuição e acesso

Atualizar a raiz ao iniciar e carregar os recursos pertinentes quando abrir uma atividade. R04 define que a raiz de distribuição e instalação coincide fisicamente com o repositório Macro Git clonado. A composição por submódulos conserva vínculos e revisões. Informar os recursos carregados, cobertura e faltas de acesso. A visibilidade do Workspace acompanha o repositório da Sigla, sob decisão do time responsável. Layout e mecanismos de atualização e obtenção incremental seguem em refinamento. [Composição Git](../distribuicao-e-acesso/composicao-git.md) · [Decisões R04-DEC-001 a 003][r04-raiz].

<a id="k-escopo-pe-02"></a>

## PE-02 · Clientes de IA

O alcance específico contempla Devin Web, CLI e Desktop e Claude Code. Copilot permanece possibilidade posterior. O núcleo comum deve acomodar particularidades por cliente, modalidade, versão e configuração. O primeiro uso diário pede última versão disponível e admite diferenças temporárias. A capacidade de executar shell ou hooks e a equivalência de resultado exigem verificação por modalidade. Mecanismos concretos de atualização, adaptação e recuperação seguem em refinamento. [Decisões R04-DEC-009 a 012][r04-clientes] · [Projeção PE-02][s3-frentes].

<a id="k-escopo-pe-03"></a>

## PE-03 · Produção de conhecimento no onboarding

O Motor opera na máquina de trabalho e obtém o material autorizado. O Engenheiro pode indicar diretório local, arrastar repositórios à pasta da Plataforma, informar links GitHub ou pedir a busca de repositórios de uma Sigla dentro do acesso concedido. No GitHub, examina a main por padrão ou a branch explicitamente indicada. Na fonte local, conserva a branch existente salvo escolha do Engenheiro e distingue alterações autorizadas do commit-base. O Motor entrega conhecimento Micro e Meso da revisão estudada, com integridade, origem, evidências, cobertura e ressalvas. A definição funcional de pronto pertence ao produtor. A recuperação para uma atividade futura tem critérios próprios e o onboarding preserva a aplicação original. Representação concreta, limiares, custo, desempenho e avaliação empírica seguem em refinamento. O adendo Motor e Workspaces registra a prioridade ao estudo na máquina de trabalho e à conexão com Workspaces. [Investigação e compreensão](../onboarding/investigacao-e-compreensao.md) · [Entradas P03.7][p03-entradas] · [Projeção PE-03][s3-frentes] · [Adendo][motor].

<a id="k-escopo-pe-04"></a>

## PE-04 · Evidência, lacunas e atualidade

Catalogar e avisar ao perceber uma lacuna. Reapresentá-la com seu efeito quando atingir um consumidor, inclusive fora do Workspace original. Se uma premissa mudar, impedir que suas conclusões dependentes sejam usadas como atuais até reconciliar e verificar na composição corrente. Preservar resultados comprovadamente independentes. A R03/R04 conserva os aceites herdados de P04 no alcance da evidência disponível, inclusive a proveniência indireta dos aceites iniciais. [Validade e drift](../memoria-e-conhecimento/validade-e-drift.md) · [Evolução das revisões][escopo] · [Projeção PE-04][s3-frentes].

<a id="k-escopo-pe-05"></a>

## PE-05 · Workspace de atividade

Guardar e recuperar objetivos, vínculos, evidências, hipóteses descartadas e seus motivos, decisões e próxima ação, inclusive entre Siglas. O time encerra expressamente a atividade e a autorização do refinamento tem ato próprio. A identidade física entre Workspace e Meso e os detalhes de layout e operação continuam em refinamento. [Workspaces de atividade](../camadas-e-workspaces/workspaces-de-atividade.md) · [Projeção PE-05][s3-frentes].

<a id="k-escopo-pe-06"></a>

## PE-06 · Atuação por etapa

Adaptar a investigação e a resposta ao objetivo e à etapa do item, inclusive em histórias, tarefas, subtarefas e bugs. O refinamento termina com aprovação formal e delimitada de um Analista. Após esse ato, histórias são criadas e associadas às features. Criar, modificar e atualizar o status de histórias tem como destino previsto o ServiceNow/portal corporativo de demandas. A definição e o detalhamento de tarefas, subtarefas e bugs também fazem parte do escopo, com operações, transições e permissões a especificar por tipo. [Escopo PE-06][pe06-origem] · [R04-DEC-034][dec034].

A direção de registrar e atualizar o progresso acompanha as etapas do refinamento até o deploy em produção. Pareceres do agente e estados corporativos oferecem evidência de transição. Aceitar refinamento, encerrar atividade, escrever no serviço, promover uma mudança e autorizar implantação em produção têm atos próprios. Contratos, integrações, sinais de etapa e retomada após interrupção exigem especificação. [R04-DEC-027][dec027] · [Projeção PE-06][s3-frentes] · [Saldo histórico da agenda][agenda].

<a id="k-escopo-pe-07"></a>

## PE-07 · Extensões por escopo

Incorporar contribuições autorizadas mesmo depois do onboarding e da internalização, conforme o escopo de repositório, Sigla, Workspace ou Solução. Instruções, skills, documentos, ferramentas e MCPs exigem origem, revisão, finalidade, efeito e direitos identificáveis. Descobrir capacidades por consulta direta ou por dependência, dentro ou fora de um Workspace, com verificação de aplicabilidade. As orientações se conciliam por contexto e evidência, sem precedência automática do recurso mais local. Quando restar incompatibilidade material, preservar as orientações e encaminhar a decisão ao responsável competente. Descoberta, incorporação de material e operação de ferramenta têm atos próprios. Mecanismos de reconhecimento por escopo, tratamento de conflitos, atualização e retirada continuam em especificação. [Extensões e precedência](../clientes-e-extensoes/extensoes-e-precedencia.md) · [R04-DEC-036 e R04-DEC-037][r04-extensoes] · [Projeção PE-07][s3-frentes] · [Direitos por ato](../seguranca-e-permissoes/autorizacoes-e-direitos.md).

<a id="k-escopo-pe-08"></a>

## PE-08 · Solução

A escolha posterior de R04 define referência e identidade estáveis e repositório próprio da Solução. O Analista delimita a descoberta arquitetural com apoio do agente. Identificadores concretos, duplicidade, evolução, composição de cada descoberta, procedimento e ferramental seguem em refinamento. As alternativas de mapa, evidência e base do escopo anterior permanecem recuperáveis em sua revisão. [Descoberta, identidade e questão em aberto](../solucoes/descoberta-e-identidade.md) · [Sucessão PE-08][s3-solucao].

<a id="k-escopo-pe-09"></a>

## PE-09 · Conhecimento de Negócios

Recuperar o significado, alcance e exceções de regras, políticas e jornadas que a implementação não explica por si. A recuperação é transversal a conceitos, produtos, processos, jornadas, Soluções e aplicações. Qualquer pessoa pode esclarecer e sua contribuição mantém autoria, fundamento, fonte e alcance. Competência para incorporar e decidir, forma de organização, armazenamento e destino físico conservam as próprias condições. [Projeção PE-09][s3-frentes] · [Registro R04 P09][r04-negocios].

<a id="k-escopo-autoridade-e-continuidade"></a>

## Autoridade, condições e continuidade

A composição R04 consolida o levantamento P01–P09 e prevalece sobre o estado intermediário somente no objeto sucedido. Mantém explicações, relatos corporativos, propostas e direções humanas com sua natureza. Uma síntese S3 pode aproximar essas fontes. O ato competente, seu alcance e a prova do comportamento são recuperados na fonte própria. Data isolada, coincidência de nome ou relato de uso não demonstram a mesma identidade técnica nem aprovação. D02 conserva HUM-01 a HUM-11 r1, as retificações e a rota de compreensão suficiente e apresentação de lacunas. PE-08 conserva a pergunta B01 sobre distinção entre evolução e criação de Solução. [Precedência na S3][s3-autoridade] · [Rota D02][d02] · [Retomada B01][rt].

A S3 registra o pedido de F3 de memória compartilhada já na primeira versão. Ao recuperar uma investigação, é preciso verificar se intenção, fonte, contexto, revisão e evidências ainda sustentam a resposta e explicitar o que requer revalidação ou permanece pendente. Os mecanismos e as tolerâncias empíricas seguem em refinamento. As responsabilidades de harness, onboarding, recuperação, coordenação e delegação apresentadas em F4 e as tecnologias dos episódios POS conservam o estado de propostas ou antecedentes em seus recortes. A direção de especialização preserva qualidade, precisão, desempenho e custo como propriedades a verificar. [Motivação e alternativas][s3-produto] · [Episódios POS][pos].

A primeira entrega aplica [os dez axiomas](axiomas-arquiteturais.md) com seus recortes, direitos e distinção entre direção e interpretação candidata. Os cenários C01 a C08 do escopo anterior orientam o refinamento de critérios. Cada cenário é documental e sintético, com seu próprio objeto, resultado a verificar e limites. [Cenários de referência][casos]. O aceite de um piloto, o preparo documental e a leitura de uma Fonte preservam seu alcance. A qualidade da IDE e suas capacidades dependem das provas indicadas no [catálogo de maturidade](capacidades.md#k-leitura-de-maturidade).

[escopo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md
[fronteiras]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#limites
[casos]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#cenarios
[agenda]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L196-L212
[r04-raiz]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#L14-L61
[r04-clientes]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#L146-L209
[r04-negocios]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#L718-L824
[s3-produto]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/7385e67f64a8cf5725b5ee8f2f8a0e928651183a/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#produto
[s3-frentes]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/7385e67f64a8cf5725b5ee8f2f8a0e928651183a/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#frentes
[s3-solucao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/7385e67f64a8cf5725b5ee8f2f8a0e928651183a/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#pe08
[s3-autoridade]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/7385e67f64a8cf5725b5ee8f2f8a0e928651183a/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#autoridade
[motor]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/7385e67f64a8cf5725b5ee8f2f8a0e928651183a/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#origem-motor
[pos]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/7385e67f64a8cf5725b5ee8f2f8a0e928651183a/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#episodios
[d02]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/RETOMADA.md
[rt]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/RETOMADA.md#L3-L8
[p03-entradas]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-her-p03-7
[pe06-origem]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L126-L134
[dec027]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-027
[dec034]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-034
[r04-extensoes]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#L564-L592
