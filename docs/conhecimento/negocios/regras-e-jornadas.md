# Regras, vigência e jornadas de Negócios

Uma regra pode atingir diferentes públicos, canais, processos e Soluções, com condições, exceções e efeitos próprios. Recupere a regra a partir do assunto e, no sentido inverso, a partir da história, atividade ou aplicação que a consome. Preserve a [origem principal, a evidência e a autoridade](conhecimento-de-negocios.md#k-r04-r04-dec-049) em ambos os percursos. [R04-DEC-049][recuperacao]

<a id="k-r04-r04-dec-046"></a>
## P09.1 · A análise manual vale para o novo canal?

**Unidade r04:R04-DEC-046, revisão R04, recorte inteiro.** No cenário sintético aceito como referência, uma Solução envia dados de vários serviços a um motor de regras. A nota de origem usa o IBM ODM como exemplo. Na revisão estudada, o canal existente encaminha uma proposta para análise manual quando recebe determinada resposta. A demanda é oferecer o mesmo produto em um canal novo. A evidência técnica pode identificar resposta, consumidor e encaminhamento implementado. Uma política abrangente do produto, condição específica do canal antigo, contingência temporária ou outro motivo são explicações a investigar. A mesma implementação é compatível com mais de uma delas. [Nota de origem, caso sintético][origem] · [R04-DEC-046][caso]

O requisito do canal novo depende de conhecer a finalidade da análise, o público abrangido, as exceções, a sequência que ocorre após o encaminhamento e a responsabilidade operacional. Indique que parte da história e dos critérios de aceite cada interpretação altera. Uma declaração de que houve contingência preserva sua autoria, alcance e fundamento, e deve ser confrontada quando outra fonte sustentar hipótese incompatível. O aceite humano escolheu o caso para recuperar significado, alcance, justificativa e consequência. A política aplicável ao cenário continua uma pergunta do caso. Sua elaboração e avaliação detalhadas por agentes ficam para refinamento. [R04-U023][ato] · [P09.2/3, tratamento das fontes e esclarecimentos](conhecimento-de-negocios.md#k-r04-r04-dec-047) · [R04-PEN-046][avaliacao]

<a id="k-r04-r04-dec-051"></a>
## P09.6 · Vigência da orientação e estado implementado

**Unidade r04:R04-DEC-051, revisão R04, recorte inteiro.** Identifique a vigência conhecida da orientação para aquele público, condição e período. Preserve sua história e substituições e ligue o entendimento aos estados implementados pertinentes. Registre diferenças materiais entre o comportamento acordado e o observado. Se data, alcance ou adoção estiverem sem suporte, declare a incerteza e seu efeito. Identifique e revalide as histórias, critérios, consumidores, testes e conclusões que dependam da mudança. Um estado anterior conserva seu valor histórico. [R04-DEC-051][vigencia] · [J07–J09, mudança e exceção][mudancas]

No exemplo sintético de P09.6, a análise deixará de ser obrigatória no próximo mês, enquanto a revisão em produção ainda segue o encaminhamento anterior. A orientação descreve uma vigência e a evidência do sistema descreve um estado observado. A decisão de D01 distingue código em branches e versões efetivamente implantadas em desenvolvimento, homologação e produção. Uma leitura de `main` sustenta seu código, enquanto a implantação requer evidência do ambiente. O registro temporal e a correspondência com cada ambiente continuam para especificação. [Caderno P09, exemplo temporal][tempo] · [D01-DEC-008 r2][ambientes] · [R04-PEN-051][tempo-saldo]

<a id="k-negocios-jornadas-ilustrativas"></a>
## Jornadas que ajudam a testar a explicação

As jornadas reunidas em S3 ilustram perguntas, evidências e limites. Elas conservam origens e escopos próprios. O aceite do exemplo de P09.1 se aplica ao caso escolhido naquele item. [Jornadas, critérios e origem][jornadas]

| Jornada | O que examinar e o que falta provar |
| --- | --- |
| Reenvio de solicitação, J03 | Diferencie identidade de negócio, canal, contrato e tratamento técnico. Confronte concorrência, timeout, recuperação e o caso de duas solicitações legítimas. A análise pode distinguir reenvio de duplicidade. Aprovar o refinamento e escrever no sistema de trabalho são efeitos com autoridade própria. |
| Emissão condicionada em Alfa/Beta | O lado de Alfa pode evidenciar a validação e o evento sob condição de canal. Beta pode evidenciar o consumo e a delegação. A política externa de elegibilidade continua dependente da fonte pertinente. Preserve canal, contrato, versão e público ao comparar resultados. |
| Delegação a motor de regras, J06 | A montagem da solicitação, o tratamento da resposta, a falha e o despacho são observáveis no consumidor. A seleção feita pelo provedor para uma entrada exige evidência própria do lado que decidiu, de sua revisão e das condições. Número de destinos possíveis e presença de conector não identificam o retorno da ocorrência. |
| Exceção nova por canal, J08 | Recupere a declaração, autoria, autoridade, alcance e evidências. Identifique histórias, critérios, opções e testes afetados. Quando o entendimento mudar o objeto anteriormente aceito, volte à aprovação aplicável. |
| Pesquisa entre Siglas, J09 | Use apenas índices, contratos, referências e relações permitidos no destino. Uma lacuna em outra Sigla limita a resposta mesmo quando a relação é conhecida. Preserve o limite divulgável e aplique os direitos próprios de inclusão, leitura e circulação. |

Em mudanças de revisão, localize os consumidores do comportamento, registre as limitações e revalide a afirmação antes de utilizá-la como atual. Uma hipótese que cruza uma condição de canal, uma evidência de implementação e uma orientação futura precisa carregar cada qualificador na mesma explicação. A [resposta suficiente ao Engenheiro](conhecimento-de-negocios.md#k-r04-r04-dec-050) aponta a decisão, a lacuna e a próxima ação. [Mudanças, exceções e acesso parcial][mudancas] · [Investigação por amplitude e fundamento][alcance]

[recuperacao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-049
[origem]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/notas/NEGOCIOS.md#L19-L23
[caso]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-046
[ato]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/fontes/CADERNO-P09.md#r04-u023
[avaliacao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REFINAMENTOS-POSTERGADOS.md#L265-L269
[vigencia]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-051
[tempo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/fontes/CADERNO-P09.md#L155-L174
[ambientes]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REGISTRO.md#d01-dec-008
[tempo-saldo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REFINAMENTOS-POSTERGADOS.md#L295-L299
[jornadas]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/11-jornadas-e-casos.md#L1-L69
[mudancas]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/11-jornadas-e-casos.md#mudancas
[alcance]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/06-investigacao-e-contexto.md#alcance
