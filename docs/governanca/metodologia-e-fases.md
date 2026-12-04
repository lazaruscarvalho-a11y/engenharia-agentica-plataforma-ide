# Método de engenharia do Projeto

As sete etapas reproduzem o método relatado pelo usuário. As fases 00–09 organizam esse trabalho conforme a proposta da fundação adotada para orientar as sessões. O Projeto está em discovery e especificação. Requisitos de produto, escolhas técnicas e vigência normativa dependem dos atos próprios. [Método de origem][metodo] · [Orientações D02][instrucoes]

## Alcance do método e das capacidades

Este arquivo descreve o método de desenvolvimento do Projeto e a finalidade das fases. A atuação das sessões atuais tem núcleo em [Trabalho e autoridade](trabalho-e-autoridade.md), com permissões efetivas do ambiente e da tarefa. Descrições de agentes, memória, orquestração e extensões em `docs/conhecimento/` pertencem à futura IDE; não comprovam que o cliente atual dispõe dessas capacidades. Nomes propostos como `AGENTES.MD` e `PENDENCIAS.MD` não substituem os caminhos operacionais existentes. A qualificação é editorial; não aprova mecanismos de produto.

Gates históricos de uma migração, condições atuais de edição/publicação e critérios futuros da IDE têm objetos próprios. A reestruturação documental concluída não implementa a plataforma, e um refinamento aberto não invalida a definição funcional que o antecede. Se houver necessidade de voltar a uma etapa, reabra somente o recorte que a nova evidência afetou, com a autoridade pertinente.

<a id="k-metodo-sete-etapas"></a>

## Sete etapas

| Etapa | Trabalho e resultado verificável |
| --- | --- |
| **M-01 · Discovery, discussões e refinamento** | O agente investiga problemas, atores, contexto, alternativas, dúvidas e pendências. Consulta as fontes acessíveis antes de perguntar. O responsável consegue recuperar as necessidades, suas origens e as incertezas relevantes. |
| **M-02 · Especificação aprofundada** | Descrever requisitos de negócio, funcionais e de UX da IDE, dados, regras, estados, exceções, permissões, interfaces e dependências. Vincular requisitos verificáveis a ID, fonte e critérios de aceite. Consultar o [roteiro de formalização do requisito candidato](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/INICIO-DISCOVERY.md#L58-L64) para explicitar gatilho, pré-condições e resultado observável. O exemplo sintético do roteiro conserva o estado de proposta, assim como os acréscimos dos agentes. |
| **M-03 · Revisões profundas** | Revisores distintos dos autores examinam negócio, UX, engenharia, segurança e testes. Classificar achados. Resolver contradições na revisão ou registrar a decisão no alcance do responsável legítimo. O parecer do revisor e o aceite humano têm efeitos próprios. |
| **M-04 · Plano de implementação, testes e validações** | Dividir entregas, contratos, dependências, ambientes, oráculos, execução e recuperação. Vincular plano executável a requisitos revisados, às condições de passagem e aos limites de autorização. |
| **M-05 · Prompts-mestres especializados** | Preparar tarefas por especialidade e responsabilidade. Fixar objetivo, fontes e revisões, arquivos, interfaces, permissões, dependências, entregas e oráculos. |
| **M-06 · Prompt final de execução** | Consolidar ordem, coordenação, auditoria e correções. Vincular o instrumento às versões exatas dos requisitos e do plano. A execução depende da autorização aplicável. |
| **M-07 · Contexto e paralelismo útil** | Aplicar transversalmente o menor contexto suficiente, roteamento por dependências e revisão de resultados. Delegar onde houver ganho e a independência for real. Preservar revisão, evidência e fronteiras de escrita para evitar colisões e duplicação. |

Uma nova evidência ou revisão pode devolver trabalho a descoberta, especificação ou planejamento. O retorno reabre o recorte afetado em revisão rastreável, preserva decisões anteriores e mantém a necessidade de autorização para o novo efeito. [Etapas e retornos][metodo] · [Axiomas de contexto][contexto]

<a id="k-metodo-fases"></a>

## Fases 00–09

Cada fase descreve o objeto de trabalho, a evidência de saída e o retorno diante de uma insuficiência material. A tabela apresenta o processo completo; sua aplicação por funcionalidade segue o percurso abaixo, sem pressupor maturidade uniforme de todos os assuntos. As fases guiam o trabalho e a manutenção de documentos com conteúdo e finalidade. O nome histórico do diretório `docs/06-execucao` conserva seu significado de origem. [Fases e retornos de origem][fases]

| Fase | Entrada, trabalho e evidência de saída | Retorno pertinente |
| --- | --- | --- |
| **00 · Fundação e governança** | Dossiê e fontes acessíveis, autorização de escopo e snapshot real sustentam visão, método, estado, continuidade e harness assistido. Evidenciar cobertura, limites, auditoria e mudanças revisáveis. Configuração comprovada ou saldo explícito. Ratificação do PGC tem condição própria e não impede brainstorm exploratório. | Corrigir cobertura, persistência ou prova em 00. Investigações independentes autorizadas podem avançar. |
| **01 · Estudo investigativo e discovery** | A partir da fundação, de relatos, intenções e pendências, investigar problemas, perfis, jornadas atuais/desejadas, oportunidades, hipóteses, riscos e prioridades propostas. Demonstrar compreensão suficiente para formular requisitos e registrar impacto e responsável pelas dúvidas restantes. | Retomar 01 ou reconciliar 00 se faltarem fonte ou contexto essenciais. |
| **02 · Requisitos de negócio e produto** | Das necessidades refinadas em 01, explicitar objetivos, resultados, fronteiras, prioridades, perfis, regras de negócio e métricas propostas. O responsável de produto valida o escopo e os critérios relevantes. | Voltar a 01 se problema ou valor forem incertos, ou revisar 02 diante de contradição de escopo. |
| **03 · Requisitos funcionais, UX e experiência visual da IDE** | A partir de regras de negócio, jornadas, perfis e restrições, especificar fluxos, telas, navegação, Workspaces, estados, ações, permissões, acessibilidade e exceções testáveis. Aprovação visual vale para a edição e o recorte apresentados. | Voltar a 02 diante de conflito de regra, a 01 diante de necessidade desconhecida ou revisar 03 se a usabilidade falhar. |
| **04 · Requisitos não funcionais e restrições** | Relacionar requisitos funcionais, riscos e ambiente a segurança, privacidade, desempenho, disponibilidade, observabilidade, acessibilidade, custo e operação. Produzir metas mensuráveis com orçamento e método acordados. Tratar conflitos de custo e risco ou registrar o saldo. | Retomar 02/03 quando metas alterarem o escopo ou revisar 04 quando medição ou limite forem inviáveis. |
| **05 · Arquitetura e contratos** | Partir de requisitos revisados e de contratos disponíveis ou lacunas identificadas. Justificar alternativas e documentar decisões técnicas. Definir contratos testáveis para frontend/backend, dados, persistência, motor, agentes e adaptadores. Provas isoladas podem reduzir incerteza. | Voltar a 03/04 quando um requisito for inviável. Revisar 05 e usar prova isolada autorizada se persistir risco técnico. |
| **06 · Qualidade, testes e validações** | Partir de requisitos, riscos, arquitetura e contratos versionados. Definir estratégia e matriz por requisito, oráculos objetivos, ambientes e evidências com dados sintéticos. Cobrir falhas, segurança, integração, regressão e recuperação, com testes independentes. | Voltar a 02–05 quando faltar oráculo ou contrato. Corrigir lacuna de cobertura em 06. |
| **07 · Plano-mestre de implementação** | Com arquitetura, testes e requisitos revisados, planejar entregas, dependências, arquivos, interfaces, capacidade, tarefas, prompts e condições de revisão. Plano e autorização fixam versões e escopo. Paralelizar tarefas materialmente independentes. | Voltar a 05/06 se a decomposição ou o teste forem inviáveis. Reabrir 02–04 se o escopo continuar ambíguo. |
| **08 · Implementação e verificação** | Plano autorizado, revisões exatas, ambiente e permissões reais dão entrada à construção externa de uma plataforma executável. Ela deve incluir frontend, backend, persistência, motor, agentes, conectores desacoplados, simuladores, testes, documentação e pacote. Comprovar capacidades com execução e testes, auditar independentemente, corrigir P0/P1 e declarar limitações. | Corrigir em 08, replanejar em 07 ou reabrir 02–06 em mudança material. |
| **09 · Internalização e homologação** | Pacote externo verificado, contratos internos e profissionais autorizados dão entrada à admissão controlada, adaptação e homologação. Verificar segurança, identidade, redes, dados, integrações e operação. Efeito produtivo exige controles corporativos, GMUD, janela e aprovação explícita. | Voltar a 05/08 diante de incompatibilidade ou a 04 diante de restrição interna. Manter a passagem produtiva condicionada aos controles devidos. |

<a id="k-metodo-especificacao-e-prova"></a>

## O que libera construção e o que pode ser investigado

Uma funcionalidade segue a cadeia necessidade → decisão ou requisito aprovado → critérios de aceite → plano → tarefa → implementação → testes → evidência. O axioma SDD exige especificação validada e aprovações aplicáveis antes de código produtivo. Um item que carece de aprovação material permanece como proposta. Investigação e preparação reversível continuam no alcance já autorizado. [Vínculo entre requisitos e evidências][gates] · [AX-04 r1][sdd]

Uma prova técnica isolada em discovery precisa de hipótese, recorte de dados e permissões, critério de conclusão e destino explícito do material. Um resultado favorável vale no objeto e cenário examinados. Autorização de construção, arquitetura ou operação exige prova e ato próprios. A passagem futura de simulação para integração interna deve reconciliar contratos e observar direitos, ambientes, dados e resultados reais. [Provas isoladas][gates] · [Construção e internalização][externo] · [Autoridade e limites](trabalho-e-autoridade.md#k-trabalho-atos)

<a id="k-metodo-funcionalidade"></a>

## Da definição aceita à conclusão de uma funcionalidade

Este percurso aplica as etapas M-01–M-07 e as fases 00–09 ao recorte concreto. É orientação metodológica deste projeto; não acrescenta funcionalidade, arquitetura ou norma à futura IDE. A visão da plataforma completa na fase 08 não exige construir todos os seus componentes em cada entrega. Funcionalidades aceitas, outras em desenvolvimento e outras em discovery podem coexistir.

| Momento | Trabalho legítimo e condição | Evidência e lugar de registro |
| --- | --- | --- |
| Recuperar o que está definido | Localizar dono, requisito/decisão, ato competente, revisão, negativas, condições, critérios de aceitação e saldo. Ausência de código não reabre uma definição aceita. | Vínculo ao dono e à origem; distinguir texto aceito de proposta técnica e pendência residual. |
| Refinar a parcela restante | Separar esclarecimento, detalhe compatível, escolha material nova, alteração de decisão e correção factual. Escolha ordinária coberta pelo mandato pode ser executada; mecanismo que determine semântica, interface, direito ou critério ainda aberto precisa de proposta e decisão devida. | Registrar no dono somente a formulação substantiva, com origem e alcance; atualizar saldo e consumidores incidentes. |
| Preparar desenvolvimento | Confirmar escopo já autorizado, base, especificação validada, critérios competentes, interfaces, restrições, dependências, testes e recuperação. Demonstrar por relação concreta qual lacuna impede qual resultado. | Plano/tarefa existente do recorte com requisito → critério → mudança → teste → prova. Se faltar aprovação material ou oráculo essencial, preparar proposta e prosseguir nas partes independentes. |
| Desenvolver o escopo pronto | Implementar somente a funcionalidade suficientemente definida e autorizada, na revisão e fronteira de mudança escolhidas. Não exigir fechamento de todo o backlog, ratificação de candidatos não incidentes ou gates históricos da migração. | Mudanças e testes vinculados às definições; desvio material permanece proposto até ato competente. Um protótipo autorizado continua protótipo. |
| Receber aprovação parcial ou mudança | Aplicar somente a parcela, edição e condições aprovadas. Conservar alternativas não aceitas como propostas. Se o requisito mudar durante código, localizar implementações, testes, critérios, docs e projeções afetados. | Preservar ato anterior; registrar sucessão/retificação e impacto, reabrir apenas a dependência atingida e revalidar os consumidores. Não reescrever retrospectivamente o aceite. |
| Verificar e concluir | Comparar o comportamento entregue com critérios devidos, incluindo falhas e condições relevantes. Obter revisão/aceite no alcance requerido. Commit, PR ou um teste isolado não bastam. | Evidências reproduzíveis, revisão, critérios atendidos e saldo com impacto; atualizar dono e continuidade antes do fechamento lógico. Publicação e operação exigem provas e autorizações próprias. |

No recibo ou na continuidade da tarefa, use o vocabulário da fonte e diferencie: **implementado** (mudança existente identificada), **testado** (ensaio executado com cenário e resultado), **aceito** (ato competente sobre edição e recorte), **publicado** (destino e revisão observados) e **operado** (execução real no ambiente e alcance provados). Um desses fatos não implica os demais. Uma falha de teste não revoga automaticamente o requisito; uma aprovação de requisito não comprova a implementação.

Uma lacuna não incidente não bloqueia a funcionalidade pronta. Uma dependência impeditiva também não pode ser dispensada por chamar o trabalho de refinamento. Registre a relação que justifica prosseguir ou restringir; não crie um gate global. Preserve SDD, controles corporativos e alçadas realmente aplicáveis. As perguntas PE-08/R04-PEN-042 e D02-PEN-001/002 continuam abertas no seu residual: referência estável/repositório próprio não determinam algoritmo de identidade; compreender a necessidade não decide stack, schema, limiar ou arquitetura.

<a id="k-metodo-coordenacao"></a>

## Distribuição, integração e revisão

A coordenação delega com identidade de tarefa, objetivo, fontes e versões, caminhos exclusivos, interfaces, dependências, direitos, entregas, oráculos e condição de escalonamento. A equipe declara evidência, limites e dependências no retorno, integra diffs e resolve colisões. Resultados úteis de uma frente seguem quando não dependem da parte impedida. O saldo de tentativa se vincula à causa material, inclusive ao trocar de agente ou tarefa. [Protocolo de delegação][delegacao] · [Limites de tentativa e falha](trabalho-e-autoridade.md#k-trabalho-persistencia)

Na decomposição do trabalho atual, use o [procedimento de paralelismo e integração](manutencao-da-base.md#k-manutencao-paralelo), incluindo conflitos de significado e consumidores compartilhados. Essa convenção de trabalho não decide como a futura IDE implementará seu orquestrador.

Orientar verificações independentes a partir dos requisitos. A auditoria final incide sobre versão congelada e tem revisor distinto da autoria. Quando o exame disponível for da própria autoria, registrar sua natureza e limitar a conclusão. Prova local, parecer técnico, aceite e vigência têm alcances distintos. [Revisão e independência][delegacao]

<a id="k-metodo-propostas-d02"></a>

## Modelo funcional candidato de D02

D02-PROP-001 projeta HUM-01/02 e D01 P-A/P-L no modelo candidato de compreensão. A [jornada de oito passos](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/MODELO-FUNCIONAL.md#L5-L16) conserva, por etapa, entradas, ações e saídas, falhas e limites. Ela inclui conhecimento lido ou não lido, delimitação do bloqueio ao efeito dependente, e a distinção entre uso e revalidação. Leia a jornada com o [dono da investigação de onboarding](../conhecimento/onboarding/investigacao-e-compreensao.md#k-d02-pen-001). Ela permanece uma proposta de produto.

D02-PROP-003 relaciona HUM-05/09 a D01 P-C/P-D/P-E. O modelo candidato trata de roteamento, projeções portáteis e contribuições concorrentes entre níveis. Formato, algoritmo e gatilhos permanecem em especificação. Consulte a [recuperação e o roteamento](../conhecimento/memoria-e-conhecimento/recuperacao-e-roteamento.md), a [contribuição e publicação](../conhecimento/memoria-e-conhecimento/contribuicao-e-publicacao.md) e as origens por revisão. [Propostas D02](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/REGISTRO.md#L103-L113) · [Matriz de origem D01 R2](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/MATRIZ.md)

<a id="k-metodo-prontidao-d02"></a>

## Prontidão para continuar o Discovery 02

**Unidade `d02:D02-RET-006`, revisão r1, recorte `inteiro`.** Na rota D02, a entrevista pode seguir quando a sessão lê a documentação vigente e recupera decisões, restrições, pendências de produto e ponto de continuidade. Um impedimento atual, material e demonstrado limita a etapa dependente. RG, os demais gates do PM-R5 e o estado histórico INTEGRALMENTE_COMPROVADO não condicionam a entrevista. A retificação D02-RET-006 preserva essas provas na missão de consolidação em que foram produzidas. Retome do ponto comprovado, sem reexecutar os gates históricos para liberar a conversa. Use a retomada vigente da branch `proposta/discovery-02-consolidacao`, separada da retomada PE-08 em B01. [Prontidão D02][prontidao] · [D02-RET-006][retificacao] · [Retomada D02][retomada-d02] · [Retomada B01][retomada-b01]

O registro D02 atribui esta determinação diretamente ao usuário, sem ID de mensagem registrado. Os resultados anteriores mantêm seus próprios efeitos e não recebem aprovação retroativa ou técnica de produto. Uma atualização de cópia de referência exige releitura própria para comprovar aplicação. A [questão de manter a identidade dessas cópias](trabalho-e-autoridade.md#k-d02-d02-pen-006) tem escopo próprio.

[metodo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/metodologia-fases.md#L1-L17
[instrucoes]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/chatgpt/INSTRUCOES-PERMANENTES.md#L5-L13
[contexto]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/fundacao/axiomas-arquiteturais.md#L77-L117
[fases]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/metodologia-fases.md#L19-L51
[gates]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/metodologia-fases.md#L53-L57
[sdd]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/fundacao/axiomas-arquiteturais.md#ax-04
[externo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/fundacao/construcao-internalizacao.md#L24-L61
[delegacao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/metodologia-fases.md#L59-L63
[prontidao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/PRONTIDAO.md#L1-L19
[retificacao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/RETIFICACOES.md#L22-L24
[retomada-d02]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/RETOMADA.md#L3-L17
[retomada-b01]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/RETOMADA.md#L1-L8
