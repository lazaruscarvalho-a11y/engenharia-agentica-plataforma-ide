# Visão e objetivos da Plataforma/IDE

<a id="k-visao-e-objetivos"></a>

O trabalho de engenharia foi relatado como distribuído entre discussões, requisitos, repositórios, arquitetura, infraestrutura, testes, aprovações, implantação e observabilidade. A Plataforma pretende reunir o contexto autorizado e coordenar agentes ao longo desse ciclo, reduzindo esforço manual e perda de entendimento. A visão inclui Workspaces, experiência visual de IDE, compreensão de repositórios, gestão de conhecimento, planejamento, execução supervisionada, verificação independente e rastreabilidade. O engenheiro deve poder inspecionar evidências, redirecionar o trabalho e interrompê-lo dentro de sua alçada. A visão de fundação 0.1.0, de 30/10/2026, consolida intenção declarada em SRC-001 e SRC-002. SRC-002 foi recuperada parcialmente. Organizações e mecanismos propostos continuam sujeitos ao discovery. [Visão original](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/visao-produto.md#L3-L13).

A primeira entrega é um recorte da visão. Consulte o [escopo funcional](escopo-e-primeira-entrega.md), as [capacidades e seus estados](capacidades.md) e os [axiomas de referência](axiomas-arquiteturais.md). [Estado de B01](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/ESTADO-ATUAL.md#L3-L12).

<a id="k-metricas-e-perfis"></a>

## Métricas e perfis

Os objetivos têm resultados a especificar. Indicadores, responsáveis, dados permitidos e evidência de sucesso precisam ser definidos antes de valer como critérios. As referências a engenheiros, analistas, Tech Leads, PMs, SMEs, QA e operadores partem do contexto relatado e de propostas de desenho, com seis grupos de responsabilidade a validar. A mesma pessoa pode exercer mais de um papel. Cada autorização e requisito de independência precisa de base própria. A visão não atribui alçada corporativa, aprovação de negócio, exceção de segurança ou acesso produtivo. [Métricas e perfis na fundação](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/visao-produto.md#L26-L41).

<a id="k-fundacao-obj-001"></a>

## Reduzir tarefas operacionais manuais

**Identidade `fundacao:OBJ-001` · revisão de origem 0.1.0 · recorte inteiro.** Intenção declarada. Resultado a especificar no discovery: identificar uma jornada inicial, sua linha de base de esforço e os passos que poderão ser assistidos ou automatizados. [Origem OBJ-001](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/visao-produto.md#L19).

<a id="k-fundacao-obj-002"></a>

## Preservar entendimento entre ferramentas e sessões

**Identidade `fundacao:OBJ-002` · revisão de origem 0.1.0 · recorte inteiro.** Intenção declarada. Resultado a especificar no discovery: recuperar uma demanda com fontes, decisões, revisões e pendências, distinguindo conteúdo vigente de proposta. [Origem OBJ-002](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/visao-produto.md#L20).

<a id="k-fundacao-obj-003"></a>

## Coordenar agentes com segurança

**Identidade `fundacao:OBJ-003` · revisão de origem 0.1.0 · recorte inteiro.** Intenção declarada. Resultado a especificar no discovery: mostrar plano, escopo, permissões, execução, bloqueios e evidências; permitir redirecionamento e interrupção. [Origem OBJ-003](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/visao-produto.md#L21).

<a id="k-fundacao-obj-004"></a>

## Aumentar qualidade e rastreabilidade

**Identidade `fundacao:OBJ-004` · revisão de origem 0.1.0 · recorte inteiro.** Intenção declarada. Resultado a especificar no discovery: relacionar necessidade, requisito, decisão, mudança, teste e evidência; identificar lacunas sem transformar ausência de teste em sucesso. [Origem OBJ-004](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/visao-produto.md#L22).

<a id="k-fundacao-obj-005"></a>

## Construir uma solução externa real e portátil

**Identidade `fundacao:OBJ-005` · revisão de origem 0.1.0 · recorte inteiro.** Intenção declarada. Resultado a especificar no discovery: entregar progressivamente componentes executáveis e testados com simuladores, preparando a posterior integração interna. [Origem OBJ-005](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/visao-produto.md#L23).

<a id="k-fundacao-obj-006"></a>

## Apoiar incidentes e hotfixes

**Identidade `fundacao:OBJ-006` · revisão de origem 0.1.0 · recorte inteiro.** Intenção declarada. Resultado a especificar no discovery: correlacionar sintomas e componentes, preparar correções verificadas e respeitar autorização produtiva e processos corporativos. [Origem OBJ-006](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/visao-produto.md#L24).

<a id="k-jornadas-da-visao"></a>

## Jornadas da visão do produto

| Jornada | Recorte e condição |
| --- | --- |
| JOR-001 · Compreender um Workspace | Adicionar repositórios autorizados, recuperar evidências por assunto e explicar cobertura e revisão. O inventário inicial preserva código e infraestrutura. |
| JOR-002 · Compreender uma demanda | Partir de reunião, história ou anotação cuja consulta foi autorizada, recuperar autoria, decisões, incertezas e dependências. As sugestões mantêm o estado de proposta até confirmação. |
| JOR-003 · Planejar e supervisionar a implementação | Com requisitos refinados e aprovados, planejar tarefas, dependências, direitos e oráculos. Implementação, revisão e teste têm isolamento, revisão-base e provas próprias. Devin CLI é um executor pretendido sujeito à viabilidade e direitos. |
| JOR-004 · Supervisionar visualmente | Inspecionar tarefas, contexto, bloqueios, diffs e testes, redirecionar e interromper. Navegação, acessibilidade, estados, telas e recuperação exigem refinamento de UX. |
| JOR-005 · Investigar incidente e preparar hotfix | Correlacionar contexto autorizado, distinguir hipótese e causa comprovada e preparar correção, testes e recuperação. A ação produtiva exige confirmação final do engenheiro e aprovações e processos corporativos. Break-glass é um procedimento excepcional relatado. |

Para os cenários completos e o inventário de limites por jornada, consulte a [visão 0.1.0](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/visao-produto.md#L43-L73) e o [mapa de capacidades](capacidades.md#k-cobertura-de-jornadas).

<a id="k-episodios-pos-f4"></a>

## Episódios de estudo do adendo B de F4

Os identificadores POS localizam situações de discovery e propostas técnicas registradas no adendo. Cada assunto conserva suas decisões, condições de acesso e verificações próprias. [Contexto dos episódios no S3](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#episodios).

| Episódio na fonte | Onde continuar por assunto |
| --- | --- |
| [POS-01](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#L90) | [Planos e funções propostos](../agentes-e-fluxos/orquestracao-e-delegacao.md#k-s3-f4-planos-operacionais) e [jornada de início no cliente existente](../clientes-e-extensoes/clientes-e-modalidades.md#k-r04-r04-dec-011) |
| [POS-02](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#L91) | [Alcance das fontes de Negócios](../negocios/conhecimento-de-negocios.md#k-r04-r04-dec-047) e [limites da autorização de procedimentos](../onboarding/procedimentos-e-execucao-local.md#k-d02-hum-03) |
| [POS-03](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#L92) | [Aviso ao perceber uma lacuna](../experiencia-e-documentacao/ux-e-supervisao.md#k-p03-aviso-de-lacuna), [esclarecimento, autoria e autoridade](../negocios/conhecimento-de-negocios.md#k-r04-r04-dec-048) e [procedimento transversal entre repositórios](../qualidade-e-riscos/cenarios-integrados.md#k-cenarios-procedimento-transversal) |
| [POS-04](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#L93) | [Natureza e destino da contribuição](../memoria-e-conhecimento/contribuicao-e-publicacao.md#k-contribuicao-receber) e [tratamento de correção, acréscimo e conflito](../memoria-e-conhecimento/contribuicao-e-publicacao.md#k-contribuicao-s1-s2-s3) |
| [POS-05](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#L94) | [Catálogo da raiz](../distribuicao-e-acesso/distribuicao-e-atualizacao.md#k-pe-01-catalogo-de-siglas), [obtenção seletiva e revisão](../distribuicao-e-acesso/composicao-git.md#k-r04-r04-dec-004) e [carregamento gradual e isolamento do contexto](../memoria-e-conhecimento/recuperacao-e-roteamento.md#k-recuperacao-carregamento-gradual) |
| [POS-06](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#L95) | [Relações e evidências da composição](../solucoes/composicao-e-relacoes.md#k-r04-r04-dec-041) e [evidência do decisor externo](../qualidade-e-riscos/cenarios-integrados.md#k-cenarios-fronteira-operacional) |
| [POS-07](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#L96) | [Decomposição, dependências e despacho](../agentes-e-fluxos/orquestracao-e-delegacao.md#k-s3-a08-012-dependencias-e-despacho). O adendo considera equipes por repositório numa hierarquia que pode ser profunda, com um responsável comum pelo despacho e limites globais de execução. |
| [POS-08](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#L97) | [Replanejamento e efeito das premissas](../agentes-e-fluxos/orquestracao-e-delegacao.md#k-s3-a08-016-fundamentacao-e-replanejamento) |
| [POS-09](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#L98) | [Alternativas de orquestração estudadas](../agentes-e-fluxos/orquestracao-e-delegacao.md#k-s3-a08-021-alternativas-de-orquestracao) e [condições de comparação](../qualidade-e-riscos/avaliacao-e-riscos.md#k-avaliacao-condicoes-de-comparacao) |

<a id="k-estagio-e-alcance-da-fundacao"></a>

## Estágio do projeto e alcance da fundação

O projeto está em discovery e especificação. A fundação documental fornece método, navegação e evidências da sua própria revisão. O relatório fundador qualificou a fundação como proposta auditada e o discovery como pronto no respectivo escopo. Registra ensaios com persistência local e dados sintéticos para o harness. Naquela sessão, o Relatório da Fundação registrou **Projeto ChatGPT NÃO CONFIGURADO** e nenhum upload. Esse estado pertence à revisão histórica observada. A disponibilidade de Instruções e Fontes e os atos posteriores de aplicação dependem de recibos próprios. O C1 tem aceite específico, PGC-001 v1.1.3 e CT-001 a CT-008 v1.0.3 seguem candidatos. Os **49 CA operacionais constam como não executados no alcance documental**. [Fundação e harness assistido](../../governanca/fundacao-e-harness-assistido.md) · [Normas candidatas](../../governanca/candidatos.md). A IDE, os conectores corporativos, o ambiente operacional e a implantação têm especificações, aprovações e provas próprias. [Auditoria da fundação](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/auditorias/fundacao-integral/RELATORIO-FINAL.md#L1-L9) · [Vistoria histórica, sem upload](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/auditorias/fundacao-integral/RELATORIO-FINAL.md#L40-L47) · [Alcance dos 49 critérios](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L175) · [Estado B01](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/ESTADO-ATUAL.md#L3-L12).

Na rota D02, prontidão significa ler a documentação vigente e recuperar decisões, restrições, pendências e continuidade. Os gates históricos da consolidação PM-R5 conservam seu objeto de auditoria e não condicionam a entrevista D02. [Prontidão D02](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/PRONTIDAO.md#L3-L5). Para PE-08, siga a [identidade da Solução](../solucoes/descoberta-e-identidade.md#k-r04-r04-pen-042).

Os riscos RIS-001 a RIS-005 da visão original são propostas de investigação: substituição da especificação por governança, contexto incompleto ou inválido, confusão entre ensaio e homologação, UX incapaz de supervisionar e crescimento antes da delimitação do recorte. Na visão fundadora 0.1.0, PEN-001 registra a priorização de uma primeira fatia de valor. A [primeira entrega](escopo-e-primeira-entrega.md) conserva o recorte funcional refinado e as decisões R04 no alcance registrado. A priorização de um MVP e a especificação detalhada continuam com decisões e verificações próprias. [Riscos e critérios da visão](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/visao-produto.md#L86-L98).
