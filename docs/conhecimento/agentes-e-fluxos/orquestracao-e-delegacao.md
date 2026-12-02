# Orquestração e delegação

O material publicado do Tema 08 apresenta propostas para coordenar o trabalho da futura IDE. As definições aceitas de [papel e autoridade](papeis-e-autoridade.md#k-r04-r04-dec-032) e de [atuação por etapa](atuacao-por-etapa.md#k-r04-r04-dec-026) delimitam o objeto. A execução real, arquitetura de processos, alocação dinâmica e supervisão ainda dependem de desenho e prova. A coordenação das sessões do Projeto segue seu [método de trabalho próprio](../../governanca/metodologia-e-fases.md#k-metodo-coordenacao).

<a id="k-s3-f4-planos-operacionais"></a>

## Responsabilidades e planos propostos

F4 descreve cinco funções da Plataforma no recorte inicial. O harness contextual fornece instruções, procedimentos, ferramentas e limites. O onboarding produz conhecimento para a revisão estudada. O recuperador seleciona e compõe o contexto pertinente. A coordenação acompanha o estado e os critérios de saída da atividade. A delegação distribui recortes quando houver benefício verificável. O runtime do cliente administra a própria sessão e suas chamadas. Os [contratos do harness](../clientes-e-extensoes/harness-e-contratos.md#k-harness-fronteiras) permitem avaliar onde a Plataforma pode demonstrar um controle e onde depende da modalidade.

| Plano lógico proposto | Responsabilidade no desenho |
| --- | --- |
| Atuação | Papel, etapa, habilidades e contexto para interpretar e conduzir a tarefa. |
| Capacidades | Produção e recuperação de conhecimento, materialização, testes e validação. |
| Controle | Direitos, integridade, estados e auditoria, com aplicação demonstrada por percurso. |
| Fundação persistente | Fontes e referências sob os direitos aplicáveis, conhecimento versionado em Git, índices reconstruíveis e estado autorizado para continuidade. |

Os planos atravessam camadas de conhecimento e etapas da engenharia. Um papel pode atravessar mais de um plano e ser assumido por executores diferentes. Subdividir a árvore de objetivos ou organizar dependências não determina pastas, serviços, instâncias de agente ou atomicidade de repositórios. Os atos de autorização e a verificação da execução continuam próprios de cada operação. [Funções e runtime na tese de F4](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#L142-L145) · [Camadas e planos operacionais de F4](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/02-camadas-e-workspaces.md#L75-L79).

<a id="k-s3-a08-009-contrato-de-tarefa"></a>

## O que delimitar antes de delegar

O perfil candidato combina atividade, etapa, papel, instruções incidentes, fontes e revisões, ferramentas, permissões e saída. Quatro dimensões orientam o encaminhamento e a conferência:

| Dimensão | Informação a explicitar |
| --- | --- |
| Obrigação | Objetivo, produto e efeitos a entregar. |
| Limite | Recorte, atos vedados, dependências, dados e permissões efetivas. |
| Capacidade | Conhecimento e recursos disponíveis no cliente e na modalidade. |
| Conclusão | Verificação, evidência, cobertura e efeito de uma lacuna sobre a entrega. |

Uma devolução registra origem, revisão, transformações, cobertura, falhas e limites. Em caso de fonte inacessível ou capacidade ausente, registre a parte verificada, a condição faltante e alternativa autorizada quando houver. Uma tarefa pode encerrar com saldo material ainda aberto. Adaptadores de ferramenta traduzem parâmetros, respostas e erros; adaptadores de cliente acomodam instruções, hooks, skills e permissões efetivas. A portabilidade da tarefa e a aplicação de controles exigem prova por modalidade.

<a id="k-s3-a08-010-exemplo-investigador"></a>

No exemplo sintético, o perfil `repository-investigator` recebe a tarefa `TASK-203` para investigar as dependências do [registro ilustrativo `REG-042`](../memoria-e-conhecimento/memoria-e-evidencias.md#k-memoria-natureza-e-escopo), com manifesto das revisões examinadas e recuperação seletiva. O contrato limita a leitura ao acesso efetivo, veda escrita e condiciona a execução remota à aprovação específica. Para julgar a devolução, confira impactos com evidências, hipóteses por verificar, lacunas e suas consequências, próximas verificações e cobertura. A inspeção estática sustenta observações do código e da documentação na revisão examinada. Atribuir um comportamento à execução exige evidência da ocorrência. [Exemplo na origem](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/08-papeis-e-delegacao.md#a08-010) · [Autorização de cada ato](../seguranca-e-permissoes/autorizacoes-e-direitos.md#k-d02-hum-06).

[S3, contrato e devolução](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/08-papeis-e-delegacao.md#contrato)

<a id="k-s3-a08-012-dependencias-e-despacho"></a>

## Separar decomposição, dependências e despacho

A árvore de objetivos organiza a decomposição lógica. As dependências estabelecem o trabalho pronto e podem cruzar ramos da árvore. No desenho candidato, o planejador descobre tarefas e condições, o escalonador identifica tarefas prontas, distribui recursos e acompanha a execução, o executor realiza as operações autorizadas e o verificador confronta as provas com os critérios. Essa separação não exige um processo ou gerente por nó ou repositório.

Comece pelo reconhecimento de baixo custo. Compare especialização, caminho crítico, restrições de acesso, recursos compartilhados, tamanho do contexto, inicialização, custo da integração e valor da revisão independente. A solução pode ser trabalho direto, consulta programática, uma delegação, leituras paralelas, execução segundo dependências ou escrita isolada com autorização. Reavalie a divisão se o material revelar novas dependências ou reduzir a utilidade do paralelismo.

Uma descoberta gera proposta de tarefa, com revisão, motivo, dependências, risco e produto esperado. Antes de despachar, verifique duplicação, autorização, conflito, prioridade e capacidade. O agente que encontrou a questão pode prosseguir no recorte independente. O exemplo de investigar contrato, possível regra de um provedor e consumidor da resposta ilustra a ordem entre evidenciar impacto, planejar e verificar a integração. É um caso de desenho, sem execução demonstrada.

[S3, decomposição e discovery de tarefas](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/08-papeis-e-delegacao.md#L45-L58)

<a id="k-s3-a08-015-integracao-e-incerteza"></a>

## Isolar efeitos e reconciliar o resultado integrado

Separar branches ou worktrees pode reduzir concorrência no mesmo arquivo. Alterações separadas ainda podem divergir sobre o significado de um contrato, uma interface, uma regra, a autoridade de publicação ou a associação de um teste à revisão. O integrador precisa das condições e dependências, revisões, resultados e evidências de cada lado. A unidade de aceite é a composição integrada. Dois componentes que compilam isoladamente podem discordar sobre o significado de um valor.

O desenho considera reservas ou locks com expiração, reconciliação, persistência de estado e idempotência onde necessárias. Essas alternativas não comprovam proteção, execução ou equivalência entre clientes. Após efeito externo incerto, consulte o destino e reconcilie o estado antes de cogitar repetir. A independência do avaliador depende de responsabilidades e evidência observáveis. Subdividir a análise ou chegar à mesma conclusão não substitui confrontar as premissas e examinar fontes alternativas pertinentes.

[S3, isolamento e aceite integrado](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/08-papeis-e-delegacao.md#L59-L63) · [Papéis de verificação](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/08-papeis-e-delegacao.md#L18-L24)

<a id="k-s3-a08-016-fundamentacao-e-replanejamento"></a>

## Replanejar quando a premissa perde validade

F4 propõe separar o conhecimento (afirmações, fontes, revisões e validade), as tarefas (objetivos, dependências, estados, executores e resultados) e a fundamentação que liga a tarefa às premissas, evidências e decisões que sustentam seu estado. Uma mudança na regra de um sistema externo pode exigir reexaminar planos e testes de um consumidor cuja revisão permaneceu igual. A contagem de respostas dependentes no exemplo é ilustrativa.

O percurso candidato compreende quatro ações:

1. Registrar o evento, a revisão e o fundamento afetado. Gatilhos candidatos incluem alteração de requisito, acesso perdido, dependência, teste inesperado e limite de recurso. Sem monitor efetivo, detecte a mudança na próxima leitura ou ciclo.
2. Localizar especificações, tarefas, critérios, testes e demais resultados dependentes. Isolar o material atingido e manter o independente quando sua validade estiver demonstrada.
3. Ajustar a tarefa, o conjunto de dependências ou a estratégia conforme o alcance. Versionar o ajuste e reconciliar resultados já produzidos. Alterações de requisito, autoridade, vínculo, custo ou risco que ultrapassem o autorizado exigem decisão específica. Mudança de finalidade ou fronteira da Solução é encaminhada ao [Analista competente](../solucoes/descoberta-e-identidade.md#k-r04-r04-dec-040).
4. Conferir progresso, custo marginal, ciclos, tarefas órfãs, estagnação e reaberturas. Janelas de observação, orçamento e períodos de espera são mecanismos candidatos. Comparar tempo até conclusão validada, coordenação, retrabalho, oportunidades, conflitos e retomada em tarefas comparáveis.

A [validade do conhecimento e seus dependentes](../memoria-e-conhecimento/validade-e-drift.md) tem critérios próprios. A proposta de mecanismos não implica monitoramento existente, revalidação automática ou poder de atuação fora dos limites autorizados.

[S3, premissas e replanejamento](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/08-papeis-e-delegacao.md#replanejamento)

<a id="k-s3-a08-021-alternativas-de-orquestracao"></a>

## Alternativas e critérios para escolha futura

O material publicado estuda MAPE-K para separar monitoramento, análise, planejamento e execução com conhecimento comum, HTN para decomposição hierárquica e DAG para ordem de dependências, com escalonamento de tarefas prontas. Bazel e Nx ilustram reexecução incremental. TMS ilustra a rastreabilidade entre premissas e conclusões. Execução durável, reconstrução por eventos e auditoria respondem a necessidades distintas. São referências de estudo.

A decisão entre orquestração nativa e externa exige provar adequação à integração, durabilidade, controle e custo na modalidade concreta, preservando o modo de iniciar o cliente diretamente no recorte da primeira entrega. Nenhuma tecnologia, benchmark, política de escala ou divisão física de agentes foi aprovada por esses exemplos.

[Alternativas estudadas no S3](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/08-papeis-e-delegacao.md#L80-L86) · [AX-05, direção e limites](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/fundacao/axiomas-arquiteturais.md#L63-L75) · [AX-10, agnosticidade](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/fundacao/axiomas-arquiteturais.md#ax-10)
