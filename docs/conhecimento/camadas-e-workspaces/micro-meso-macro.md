# Micro, Meso e Macro

Esta página define a identidade das camadas de conhecimento, o que o pertencimento a uma Sigla permite afirmar e como recuperar as decisões sobre a raiz da Plataforma. O fluxo de obtenção e atualização está em [Composição e revisões Git](../distribuicao-e-acesso/composicao-git.md). A seleção do material de uma atividade tem suas próprias condições em [Workspaces de atividade](workspaces-de-atividade.md).

<a id="k-d02-hum-05"></a>

## Topologia canônica

**Unidade `d02:HUM-05`, revisão 1, recorte `inteiro`.** Decisão conceitual/topológica reproduzida no registro D02. Vale no escopo de Discovery. A fonte reproduzida sustenta a decisão dentro desse escopo, com a literalidade do original histórico por confirmar.

O conhecimento canônico acompanha Git. A topologia fixa o repositório de cada camada e as referências entre as revisões dos repositórios. [Canônica e auxiliares em D01-DEC-005 r2](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REGISTRO.md#d01-dec-005).

| Camada | Identidade e responsabilidade |
| --- | --- |
| Micro | Repositório individual. Seu conhecimento se refere ao estado estudado e documenta responsabilidades, comportamentos, contratos, configuração, evidências, cobertura e incertezas. A observação do consumidor de uma interface prova o lado observado do contrato. A seleção feita por um provedor externo exige evidência desse outro lado. |
| Meso | Repositório Git específico por Sigla ou conta. Contém os repositórios Micro do agrupamento como submódulos. O Meso encaminha a investigação por responsabilidade, revisão e dependência sustentada. No conhecimento produzido pelo Motor, a cobertura refere-se ao conjunto de Micros efetivamente analisado. |
| Macro | Workspace Git que incorpora os repositórios Meso como submódulos. A raiz da distribuição é explicada na [decisão sobre Macro e instalação](#k-r04-r04-dec-003). O [catálogo da raiz](../distribuicao-e-acesso/distribuicao-e-atualizacao.md#k-pe-01-catalogo-de-siglas) permite localizar o Meso responsável sem materializar toda a árvore ou reunir as bases em cópias centrais. A visibilidade da entrada do catálogo não estende direitos ao conteúdo que ela referencia. [Catálogo da raiz em PE-01](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L63-L74) |

A composição não sincroniza ponteiros entre repositórios, estende direitos de acesso ou autoriza redistribuir conteúdo. O desenho da clonagem, atualização, permissões e experiência de uso continua em refinamento, assim como a correspondência organizacional fina entre Sigla, conta, projeto e domínio. [HUM-05 r1 e proveniência](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/REGISTRO.md#hum-05) · [D02-RET-002](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/RETIFICACOES.md#L8) · [Roteamento Meso e Macro, herança funcional de R03](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-her-p03-4) [Alcance da retificação](#k-d02-d02-ret-002).

<a id="k-d02-d02-ret-002"></a>

### Alcance da retificação da topologia

**Unidade `d02:D02-RET-002`, revisão r1, recorte `inteiro`.** A retificação D02-RET-002 qualifica a formulação mais genérica de D01-REL-003 no objeto topologia. D01-REL-004 e D01-DEC-006 sustentam os dois vínculos por submódulos. A dúvida organizacional em D01 conserva seu alcance. [D01-REL-003 r2](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REGISTRO.md#d01-rel-003) · [D01-REL-004 r2](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REGISTRO.md#d01-rel-004) · [D01-DEC-006 r2](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REGISTRO.md#d01-dec-006) [Topologia vigente em HUM-05 r1](#k-d02-hum-05) · [Retificação na origem](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/RETIFICACOES.md#L8).

<a id="k-d02-hum-05-cobertura"></a>

## Pertencimento organizacional, cobertura e dependência técnica

Na especificação D02-ESP-001 r1, o pertencimento a uma Sigla orienta a consolidação Meso. A dependência técnica orienta a investigação de fluxos, chamadas e contratos. Uma dependência pode atravessar Siglas e uma única Sigla pode reunir componentes sem relação técnica. A evidência registrada do lado que foi lido delimita a afirmação sobre a dependência. O conhecimento Meso declara a cobertura do conjunto estudado, fontes inacessíveis e lacunas, incluindo quando o universo total da Sigla é desconhecido.

A relação observada também não muda de ofício a composição de uma atividade. A inclusão em [Workspace](workspaces-de-atividade.md#k-r04-r04-dec-025) tem o Engenheiro como decisor. A fronteira funcional de uma [Solução](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#pe08) cabe ao Analista com apoio do agente. Quando uma relação muda, reavalie os consumidores conforme o vínculo que sustentava cada uso. [D02-ESP-001 r1, especificação funcional publicada para revisão](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/MOTOR-E-WORKSPACES-DE-ATIVIDADE.md#L11-L30) · [Tema 02, síntese versionada S3](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/7385e67f64a8cf5725b5ee8f2f8a0e928651183a/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/02-camadas-e-workspaces.md#L3-L28)

<a id="k-r04-r04-dec-003"></a>

## Identidade da raiz de distribuição e instalação

**Unidade `r04:R04-DEC-003`, revisão R04, recorte `inteiro`.** Decisão humana em Discovery, vinculada a R04-U004. A raiz comum de distribuição, a raiz da instalação local e o Macro são a mesma estrutura Git. O engenheiro clona o Macro do GitHub. Mesos, Micros, skills, camadas e configurações ficam sob essa raiz no alcance da composição prevista. A topologia de submódulos permanece.

A decisão encerra a dúvida de PE-01/P01.3 sobre separar raiz e Macro. A organização interna, obtenção incremental e mecanismos de atualização ainda serão especificados. A [identidade física do repositório de Workspaces e do Meso](workspaces-de-atividade.md#k-r04-r04-dec-024) tem decisão própria postergada. A formulação anterior de PE-01 que mantinha a raiz e o Macro em aberto permanece recuperável na origem histórica. [R04-DEC-003](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-003) · [R04-RET-02](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/HISTORICO-E-RETIFICACOES.md#L8) · [Escopo histórico de PE-01](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L55-L74)

Para o refinamento da topologia e da investigação, a entrada D02 conserva seu próprio estado e próxima pergunta. A continuidade PE-08 da Solução é outra rota. [Retomada D02, revisão documental 4](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/RETOMADA.md) · [Retomada B01](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/RETOMADA.md)
