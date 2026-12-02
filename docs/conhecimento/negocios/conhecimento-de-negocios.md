<a id="k-pe09-escopo"></a>
# Conhecimento de Negócios

PE-09 trata do significado, da vigência e dos efeitos de políticas, produtos, conceitos e regras para suas atividades e públicos. Uma aplicação pode mostrar o comportamento implementado. O conjunto de aplicações, Siglas e Soluções pode explicar o fluxo técnico. Ainda assim, parte de uma decisão pode depender da finalidade do produto, de uma orientação da área, da operação fora dos sistemas ou de uma jornada que atravesse várias Soluções. O Workspace reúne as fontes e os artefatos da atividade que precisa da resposta. [Origem da intenção em PE-09][intencao] · [Fronteiras das camadas][camadas] · [Direção D01 de compreensão ampla][d01-compreensao] · [Escopo PE-09 no S3][pe09]

<a id="k-r04-r04-dec-047"></a>
## P09.2 · O alcance de cada fonte

**Unidade r04:R04-DEC-047, revisão R04, recorte inteiro.** Fundamente o entendimento em fontes pertinentes. Registre a origem, a natureza, o alcance e o estado temporal conhecido de cada afirmação. Distinga comportamento implementado na revisão estudada, orientação declarada, hipótese e decisão para comportamento futuro. Confronte contradições e contraevidências e procure o suporte autorizado que falta. Entregue a parte sustentada com as lacunas visíveis. [R04-DEC-047][fontes]

O código pode sustentar a condição de um ramo e a consequência implementada. Uma orientação legítima pode sustentar por que a condição existe e a quem se aplica. Uma decisão posterior pode definir o que outro canal deverá fazer. Cada peça vale para seu objeto, período e prova. Uma declaração pode corroborar parte da explicação sem comprovar a implementação interna de um serviço externo, uma implantação ou a extensão a outro público. O R04 conservou a escolha das fontes corporativas e dos mecanismos para depois, sem estabelecer hierarquia universal entre fontes. [R04-DEC-047][fontes] · [D01-INT-005, sistemas externos][d01-externos]

<a id="k-r04-r04-dec-048"></a>
## P09.3 · Esclarecimento, autoria e autoridade

**Unidade r04:R04-DEC-048, revisão R04, recorte inteiro.** Qualquer pessoa pode fornecer esclarecimentos. Receba a contribuição sem exigir classificação prévia do papel de quem a oferece. Preserve autoria quando identificada, contexto, alcance declarado, fundamento disponível, divergências e consequência para a atividade. Uma afirmação recebida mantém seu estatuto enquanto o agente confronta as fontes pertinentes. Se duas explicações incompatíveis afetarem um requisito, conserve ambas e explicite a decisão que depende delas. [R04-U023, manifestação humana][ato] · [R04-DEC-048][esclarecimentos]

Quando o significado exigir validação ou houver uma decisão a tomar, identifique a competência para aquele assunto e alcance. O Analista pode validar no recorte de sua competência ou ajudar a localizar a instância apropriada. A aprovação formal do refinamento continua com o Analista no escopo aplicável. Incorporar novo entendimento segue S2, com autorização competente sobre entendimento, origem, destino e efeito, observados os direitos efetivos de escrita. Fora da atividade, se faltar autoridade para aquele destino e público, preserve o entendimento como candidato e o conflito como questão. Silêncio mantém a proposta pendente. A negativa incide sobre a incorporação naquele destino, preservando a origem e eventual lacuna factual independente. [P09.3, distinções na investigação][caderno-validacao] · [R04-DEC-048][esclarecimentos] · [S2/S3, contribuição e conflito][contribuicao] · [Competência fora da atividade][fora-atividade]

<a id="k-r04-r04-dec-049"></a>
## P09.4 · Recuperação transversal

**Unidade r04:R04-DEC-049, revisão R04, recorte inteiro.** Recupere conceitos e regras de negócio e suas relações com produtos, processos, jornadas, Soluções e aplicações. O caminho inverso parte da atividade ou aplicação e alcança a definição pertinente. Preserve uma origem principal por fato, com referências e derivados verificáveis, e descubra dependências gradualmente à medida que mudem a resposta. Quando duas fontes usam o mesmo termo para públicos ou períodos diferentes, preserve essa distinção na relação. O caderno deixa para comparação a organização por produto, domínio, processo, jornada ou uma combinação dessas unidades. A escolha da unidade, a taxonomia, os identificadores, os formatos e o armazenamento permanecem postergados. O repositório próprio aprovado para Solução tem escopo PE-08. A localização física de Negócios continua em aberto. [R04-DEC-049][recuperacao] · [Caderno P09.4, alternativas][caderno-unidades] · [Fronteira Solução e Negócios][camadas] · [Saldo de P09.4][saldo]

<a id="k-r04-r04-dec-050"></a>
## P09.5 · Resposta suficiente para a atividade

**Unidade r04:R04-DEC-050, revisão R04, recorte inteiro.** A profundidade depende do que o Engenheiro ou o agente precisa decidir. A resposta recupera significado, finalidade e justificativa conhecidas, condições, público, exceções e limites. Apresenta fontes, fundamento, vigência e relação com o comportamento implementado, além da consequência para a atividade. Inclui lacunas, conflitos, próxima ação e autoria da manifestação quando identificada. A observação de P09.3 permite registrar a autoria sem exigir um responsável formal como condição para receber todo esclarecimento. Preserve o trabalho independente quando parte da resposta ficar sustentada. O formato de resposta e sua representação seguem para refinamento. [R04-DEC-050][resposta] · [R04-U023 e interpretação registrada][ato]

<a id="k-r04-r04-dec-052"></a>
## P09.7 · Acesso e circulação

Ao responder sobre uma regra ou jornada, indique o que pode ser compartilhado com o público da atividade conforme a [regra de acesso e circulação de R04-DEC-052](../seguranca-e-permissoes/dados-e-fronteiras.md#k-r04-r04-dec-052). Se uma fonte essencial estiver inacessível, explicite o limite divulgável e a consequência para a história ou decisão. Preserve as conclusões com fundamento independente. Os mecanismos nos recursos e destinos concretos seguem para refinamento. [R04-DEC-052][direitos] · [Fontes e derivados no S3][derivados]

<a id="k-p09-saldo"></a>
## Estado do refinamento

Os sete itens de P09 têm definições funcionais no alcance do R04. A [jornada sintética de referência e o tratamento da vigência](regras-e-jornadas.md#k-r04-r04-dec-046) preservam duas dessas definições. Continuam para refinamento a elaboração e avaliação de cenários, as fontes e mecanismos concretos, o tratamento operacional dos esclarecimentos, a unidade e a forma de armazenamento, a representação das respostas, o registro temporal e as integrações com ambientes, além dos mecanismos de acesso nos destinos. O caderno conserva propostas e observações de cada momento. A decisão e seu saldo são recuperados pelo registro vinculado ao ato. [Saldo P09.1–7][saldo] · [Refinamentos postergados][postergados] · [Caderno de P09, natureza das manifestações][caderno]

[intencao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/notas/NEGOCIOS.md#L11-L17
[camadas]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/02-camadas-e-workspaces.md#L11-L18
[d01-compreensao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REGISTRO.md#d01-rel-001
[d01-externos]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REGISTRO.md#d01-int-005
[pe09]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#a01-013
[fontes]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-047
[esclarecimentos]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-048
[recuperacao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-049
[resposta]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-050
[direitos]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-052
[ato]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/fontes/CADERNO-P09.md#r04-u023
[caderno]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/fontes/CADERNO-P09.md#L6-L10
[caderno-validacao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/fontes/CADERNO-P09.md#L91-L111
[caderno-unidades]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/fontes/CADERNO-P09.md#L113-L129
[saldo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/SALDO-P01-P09.md#L79-L85
[postergados]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REFINAMENTOS-POSTERGADOS.md#L265-L305
[contribuicao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/05-evidencias-e-memoria.md#L32-L44
[fora-atividade]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/13-decisoes-e-continuidade.md#L53-L55
[derivados]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/13-decisoes-e-continuidade.md#L37-L39
