# Documentação visual da arquitetura

<a id="k-visual-finalidade"></a>

A vista responde à pergunta que motivou a descoberta. O agente organiza as relações e evidências. O Analista delimita a finalidade e o alcance funcional da Solução. A decisão de PE-08 sobre camada e repositório próprio vale independentemente da notação ou ferramenta. O estudo F2 de 22/11/2026 registra alternativas de representação e avaliação, com escolhas ainda em aberto. [PE-08 e autoridade][pe08] · [Escopo do estudo visual][inicio]

<a id="k-visual-evidencia"></a>

## O que uma figura permite afirmar

Vincule elementos e relações a fonte, revisão, condição e natureza da evidência. Uma chamada registrada no código do emissor pode sustentar que ele prevê o envio. O processamento por um receptor, um contrato compatível e a ocorrência em um ambiente exigem suas próprias evidências. Um repositório pode conter várias aplicações, e um componente compartilhado pode cumprir papéis diferentes em cada Solução. Uma ligação técnica entre Siglas não delimita por si a Solução. A ausência de aresta em um grafo parcial conserva a questão sobre a relação. Uma mudança em componente, contrato ou evidência exige revalidar as relações afetadas e as vistas que as consomem. Se o impacto alcançar finalidade, fronteira ou comportamento funcional, a competência para a decisão permanece no [dono da Solução](../solucoes/composicao-e-relacoes.md#k-r04-r04-dec-044). Um modelo pode se distribuir por arquivos ou projetos desde que mantenha identidades e relações coerentes. Use texto complementar para condições, razões, exceções e fronteiras que a figura não consiga mostrar. [Evidências e composição][evidencias] · [R04-DEC-041 a 044][composicao]

<a id="k-visual-seis-vistas"></a>

## Seis vistas propostas

| Vista | Pergunta e prova pertinente |
| --- | --- |
| **Ecossistema** | Que atores, sistemas e domínios participam? Mostrar integrações principais no escopo delimitado e identificar fronteiras desconhecidas. |
| **Conjunto** | Como serviços, filas, bancos e outros componentes colaboram para o resultado? Marcar o papel sustentado e os componentes compartilhados. |
| **Integração** | Quem envia e quem recebe? Mostrar direção, contrato, protocolo e sincronia apenas no alcance das fontes. O registro do emissor não comprova execução do lado receptor. |
| **Repositórios** | Onde está o código de uma responsabilidade? Ligar componentes e módulos às revisões efetivas. Correspondência a unidades implantadas requer prova quando relevante. |
| **Fluxo** | O que ocorre neste cenário? Indicar entradas, chamadas, decisões, retornos, erros e variações nas condições sustentadas. |
| **Infraestrutura** | Em qual ambiente os componentes executam? Distinguir branch/commit do código, configuração declarada e implantação observada. |

F2 propõe essas seis opções, com passagem da visão geral ao detalhe conforme a finalidade. A comparação inicial propõe três vistas. Definição de um formato, desenho funcional e demonstração em ambiente conservam avaliações próprias. [Vistas e nível de detalhe][vistas] · [Três vistas do piloto][piloto]

<a id="k-visual-codewiki"></a>

## Identificar os insumos e suas origens

F2 relata páginas individuais, uma documentação consolidada e dificuldade de ler diagramas draw.io associados ao nome CodeWiki 2.0. A causa depende de recuperar a figura original e o contexto de leitura. O teste breve relatado em F1 carece de versão e instalação identificadas. A pesquisa em FSoft-AI4Code/CodeWiki registra possíveis entradas como `module_tree.json`, `metadata.json`, `temp/dependency_graphs`, `temp/artifact_index.json` e páginas Markdown. Também menciona CLI, atualização incremental e MCP. A coincidência de nomes não atribui esses artefatos à instalação efetivamente usada. Verifique objeto, revisão e arquivos disponíveis antes de reaproveitá-los.

O estudo registra retorno MCP com possível path temporário em `.codewiki/sessions`, removido após a sessão. Uma demonstração precisa mostrar que o cliente e a modalidade pertinentes conseguem abrir o arquivo a tempo e, se devido, preservá-lo no canal permitido. A presença de shell, IDE, Browser ou de um transporte STDIO/SSE/HTTP não prova a leitura de um path entregue pela ferramenta. [CodeWiki, artefatos e acesso][codewiki]

<a id="k-visual-alternativas"></a>

## Alternativas no catálogo F2

O quadro recupera características atribuídas ao estudo de 22/11/2026. Identidade, versão, licença e resultado no ambiente pretendido têm verificação própria. F2 recomenda comparar LikeC4 para o modelo navegável, D2 como complemento estático e melhoria do draw.io existente para a mesma pergunta. Os localizadores S01–S30 identificam referências desse catálogo. [Ferramentas, versões e licenças estudadas][ferramentas] · [Catálogo e precisões por origem][loci]

| Opção citada | Uso estudado e condição a verificar |
| --- | --- |
| **LikeC4** | Modelo textual com identidades, relações e várias vistas, CLI de validação, publicação estática, exportação e consulta MCP opcional. O núcleo consta como MIT. Pode exigir projetos carregados no mesmo workspace para importar elementos de nível superior. |
| **D2** | Linguagem e CLI para vistas estáticas, registradas como MPL-2.0, com SVG, PNG, PDF, PPTX e GIF no catálogo. Testar fidelidade e estilo da derivação sem inferir preservação pela disponibilidade do formato. |
| **TALA, ELK e Dagre** | Alternativas de layout. TALA propõe disposição ortogonal e posições calculadas ou indicadas. O catálogo registra abertura em 07/09/2026 e inclusão no D2 0.9.0, MPL-2.0. ELK trabalha hierarquia, direção e portas. Dagre favorece grafos dirigidos. Distinguir implementações Go de bibliotecas ELK.js (EPL-2.0) e Dagre (MIT). |
| **Structurizr** | Opção C4 formal. O estudo distingue o projeto Apache-2.0, comando local sucessor do Lite sem autenticação/colaboração, servidor aberto compilável sem autenticação/RBAC e binários oficiais do servidor licenciados. Conferir perdas nas saídas Mermaid, PlantUML, HTML, PNG e SVG. |
| **Mermaid** | Fluxos e sequências junto do Markdown, com CLI MIT e SVG, PNG e PDF segundo F2. O estudo registra ELK padrão a partir de 12.0.0 em vários tipos. Testar o renderizador concreto e as condições da notação C4. |
| **Excalidraw** | Editor e CLI registrados como MIT, edição livre e exportação local PNG/SVG, com conversão parcial de diagramas Mermaid em formas. A coerência de identidades entre vistas tem prova própria. |
| **draw.io** | Reparar, normalizar ou exportar em cópia mantendo o original. Distinguir editor Apache-2.0, Desktop GPL v3 e regimes de demais ativos. Comparar esforço e resultado na mesma vista. |
| **Graphviz e Cytoscape.js** | DOT e mecanismos de layout no primeiro, registrado como EPL-2.0. F2 indica núcleo e extensões oficiais MIT no segundo para exploração e filtros, com desenvolvimento e manutenção da interface ainda devidos. |

<a id="k-visual-modelo-e-exportacao"></a>

## Modelo, fonte e exportação

O código, os documentos e as demais evidências sustentam a interpretação arquitetural. Se LikeC4 vier a ser adotado, o modelo autoritativo regerá a geração de suas vistas. A relação corrigida deve voltar ao modelo. Um ajuste visual entra na configuração reproduzível ou fica identificado como exceção editorial. Fixe as versões das fontes e das ferramentas, comandos e opções, semente de layout quando aplicável e quais vistas devem ser regeneradas. Fontes D2, site, imagens e arquivos editáveis derivados conservam identidade e perdas próprias.

Os recortes F2-P061 e F2-P134–136 distinguem a exportação para draw.io dos testes de ida e volta. A exportação pode transportar nós e relações resultantes por vista ou aba. As regras de inclusão, exclusão e estilo permanecem no modelo. Uma imagem legível pode perder essas regras e deixar de ser regenerável. No alcance reportado por F2, a CLI, o editor e o Playground não oferecem retorno suportado de alterações feitas no draw.io para o modelo. Um conversor de baixo nível exigiria ensaio separado. Preservar os originais e comparar reparo, reconstrução ou complemento da vista. A busca nominal de S2 em 290 arquivos textuais da R04 e a leitura de P08 localizaram a novidade no recorte pesquisado. O resultado não estabelece que outros termos estivessem ausentes nem qual capacidade existe hoje. [Exportação e regeneração][exportacao] · [Origem F2 e rastreio][loci]

<a id="k-visual-piloto"></a>

## Como o estudo propõe comparar

Inventariar insumos e revisões, reconciliar nomes e elementos, fixar a pergunta da vista, gerar a definição e a figura e verificar separadamente a aceitação pela linguagem, a fidelidade de cada relação e a leitura no meio efetivo. Validação de sintaxe, semântica da linguagem ou layout não prova concordância com as fontes do sistema.

Comparar uma vista de conjunto com LikeC4 e reparo do original, considerar Structurizr se C4 formal for material, testar o detalhe na vista de repositório e o sentido das conexões na de integração com opções de D2 ou Mermaid para sequência. A amostra inclui uma dificuldade visual concreta. C01–C10 de F2 consideram fidelidade, pergunta atendida, rótulos, conexões, hierarquia, navegação, validação, conversão, regeneração e esforço. Alterar uma relação sustentada e regenerar, registrando tempo, perdas e ajustes. Pesos, notas mínimas e compensações entre tamanho, cruzamentos e detalhe seguem abertos. Um corte que dificulta a leitura pode exigir vista mais seletiva.

A instrução exemplificativa de F2 §11 organiza quatro partes: insumos revisados, proposta LikeC4/D2, preservação de relações e marcação de inferências, e três vistas com validação e renderização antes de ampliar. Complementos editoriais acrescentam versões, licenças, perdas, prova de acesso MCP e comparação com o reparo em cópia. A instrução descreve uma tarefa hipotética. O estudo não registrou sua execução. [Piloto e critérios][piloto] · [Instrução de exemplo][instrucao] · [Qualidade visual e regressão][criterios]

<a id="k-visual-catalogo"></a>

## Natureza e localização das alternativas

F2 distingue N01–N05, necessidades de reutilizar o material, legibilidade, investigação de opções abertas com Devin, catálogo e fidelidade. As F01–F12 propõem entrada e reconciliação, níveis de leitura, navegação e formatos estáticos/editáveis, suporte de CLI, consulta MCP e conferência. D01–D07 detalham reprodução, identidade, versões, opções de layout, autoridade do modelo, perdas e manutenção. O índice publicado de S3 localiza essas famílias, as seis vistas, S01–S30, a trilha de propostas, fonte autoritativa, precisões técnicas, instrução e glossário. As propostas não herdam aprovação pelo fato de terem sido identificadas e organizadas. [Catálogo visual e famílias][familias] · [Mapa de loci F2][loci]

O modelo reúne elementos, responsabilidades e relações. A vista seleciona conteúdo para uma pergunta e um público. Layout dispõe elementos; renderizar produz a figura. Uma DSL descreve o domínio, a CLI opera comandos e o MCP expõe ferramentas ou contexto via servidor. C4 distingue contexto, contêineres, componentes e código. A possibilidade de fazer alterações voltarem ao modelo exige suporte de ida e volta próprio. [Glossário do estudo][familias]

Antes de selecionar ferramental, recuperar as revisões dos insumos, direito de uso, público, finalidade, necessidade de edição ou consulta, dificuldade observada e saída devida. Definir com os responsáveis autorizados o domínio, a origem do modelo e o destino dos ajustes. Criar ou abrir o repositório da Solução não atribui representação permanente sobre seus desenhos. [Questões de escolha][escolhas] · [R04-DEC-045][representacao]

<a id="k-visual-pdfs"></a>

## Como ler os PDFs históricos

| Artefato e localização na revisão B01 | Função e limite |
| --- | --- |
| **Diagrama da primeira entrega, p. 1** | As três colunas mostram produzir a base, organizar o conhecimento e refinar a atividade. O Motor produz Micro/Meso a partir de repositórios autorizados. Macro e raiz aparecem em caixas de funções distintas. A figura conecta Workspace de Atividades, agente e equipe e distingue ação do agente nas bases de reflexo de mudança entre níveis. Os benefícios do rodapé são potenciais. O rodapé conserva a dúvida sobre identidade física Macro/raiz e a Solução aparece como “BASE EM DECISÃO”. Preserve a figura como Escopo r2/P03. R04-DEC-003 consolida a mesma estrutura de raiz, instalação local e Macro. R04-DEC-042 decide a camada e o repositório próprio da Solução. R04-RET-06 conserva a **identidade física Workspace/Meso em aberto**. As setas e caixas não demonstram implantação, execução nem estruturas físicas além do recorte decidido. [Diagrama][pdf-diagrama] · [R04-DEC-003][dec003] · [R04-DEC-042][dec042] · [R04-RET-06][ret06] |
| **Consolidação histórica do Motor e Conhecimento, revisão documental 1, pp. 1–11** | A p. 1 distingue direção declarada, definição registrada, proposta e questão em aberto. A p. 4 (§3) separa evidência técnica, fronteira funcional e proposta de mapa. A p. 9 (§8) conserva as perguntas de época sobre Motor, Solução, Workspace e raiz. A p. 10 (§9) lista referências e proveniência da cópia. A p. 11 (§10) preserva notas de continuidade, separa fundação/IDE e delimita próximos refinamentos no contexto do PDF. Use os loci históricos com as decisões posteriores de R04 e D02. [PDF publicado][pdf-motor] · [Retomada D02][retomada-d02] |

A figura tem blob `3a358db0d73702bac2c098e4b1e4e05e7ac73558` e SHA-256 `0b61996350549691a93bd63011abf68baa6d4774f12afeb2a7ad015ec873972b`. O PDF do Motor tem blob `9de002efb71764c6c7c45521601f7c9fe98989b6` e SHA-256 `4aaca47838ce5d2286329b5e3fc44206a8fc07cd8193d504a792238af90aeb0d`. A enumeração estática da figura observou dois links na única página. No PDF do Motor, observou cinco links na p. 10. São objetos de anotação distintos do texto e da imagem. A comparação histórica está localizada no Plano EA-REEST 1.1-c4, PL-05 L110, que remete ao registro catalogos/pdf-provas.json do diagnóstico citado. Esse registro relata confronto do texto extraído e da renderização de 11 páginas na escala usada, com oito links no original e cinco no derivado da p. 10. O destinatário recupera o PDF publicado por sua identidade. A leitura atual da figura p. 1 e das pp. 1, 4, 9, 10 e 11 do Motor foi local, com anotações ocultadas no renderizador. A prova atual não refez a comparação com o original nem visitou alvos. A versão publicada não concede direito aos destinos ou nomes suprimidos. [Figura em B01][pdf-diagrama] · [Derivado publicado em B01][pdf-motor]

[pe08]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#pe08
[inicio]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/09-documentacao-visual.md#L1-L5
[evidencias]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/09-documentacao-visual.md#L23-L25
[composicao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#L640-L698
[vistas]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/09-documentacao-visual.md#L27-L42
[codewiki]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/09-documentacao-visual.md#L7-L21
[ferramentas]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/09-documentacao-visual.md#L44-L61
[exportacao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/09-documentacao-visual.md#L63-L73
[piloto]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/09-documentacao-visual.md#L75-L89
[instrucao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/09-documentacao-visual.md#L91-L117
[escolhas]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/09-documentacao-visual.md#L119-L133
[familias]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/09-documentacao-visual.md#L142-L159
[loci]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/09-documentacao-visual.md#L161-L176
[criterios]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/12-avaliacao-riscos-e-provas.md#a12-015
[representacao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-045
[pdf-diagrama]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/referencias/Diagrama-Engenharia-Agentica.pdf
[pdf-motor]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/referencias/CONSOLIDACAO-MOTOR-E-CONHECIMENTO.pdf
[dec003]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-003
[dec042]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-042
[ret06]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/HISTORICO-E-RETIFICACOES.md#L12-L15
[retomada-d02]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/RETOMADA.md#L3-L17
