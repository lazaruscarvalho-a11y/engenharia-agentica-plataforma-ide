# Bases de conhecimento e representação

A base deve permitir localizar, entender e evoluir informação sustentada no recorte estudado. A [entrega Micro e Meso do Motor de Onboarding](../onboarding/motor-de-onboarding.md#k-pe-03-saidas) define a produção e seu estado. Esta página trata da forma substantiva de representar o conhecimento entregue. O [roteamento e a seleção de contexto](recuperacao-e-roteamento.md) governam sua recuperação posterior.

<a id="k-r04-r04-her-p03-1"></a>

## Bases de conhecimento no escopo estudado

**Unidade `r04:R04-HER-P03-1`, revisão R04, recorte `inteiro`.** Herança funcional de R03 preservada em R04 no alcance documentado. Consolide o conhecimento suficientemente válido descoberto. A [parcela de representação](#k-r04-r04-her-p03-1-representacao) delimita a explicação ou remissão suficiente, as condições do contrato HTTP consumido e o tratamento de respostas que mude uma conclusão. [Registro R04](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-her-p03-1).

<a id="k-r04-r04-her-p03-1-representacao"></a>

## Quando explicar e quando remeter à fonte

**Unidade `r04:R04-HER-P03-1`, revisão R04, recorte `representacao`.** [Inteiro da unidade](#k-r04-r04-her-p03-1). R04 preservou a herança funcional de R03. Cada base consolida o conhecimento suficientemente válido descoberto no escopo e deixa identificados a revisão analisada, a composição e os limites. O registro precisa explicar uma regra, condição, exceção ou efeito quando omiti-los puder mudar a interpretação, uma ação, o contrato ou a segurança. A explicação situa o que é sustentado e não oculta lacunas, evidências contrárias ou a outra ponta que não pôde ser observada.

Uma remissão pode cumprir a função da explicação se o destinatário autorizado conseguir recuperar a resposta inteira por essa referência, na revisão exata, com contexto suficiente e de forma legível. Um link genérico para repositório ou pasta não basta. Um detalhe interno de implementação pode permanecer no código quando não muda efeito material e pode ser localizado pela referência. Não duplique a implementação só para produzir uma segunda cópia do mesmo fato. Se a fonte do fato estiver inacessível, aponte a limitação na afirmação dependente e conserve o que tiver suporte independente. [P03.1 e fronteira entre explicação e referência na R03](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/94b5e42960713670d1519a74fe8dd0f7b3afc03e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r03/BASE-P03-HUM.md#L21-L48) · [R04, herança de P03.1](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-her-p03-1)

Para uma chamada HTTP consumida, recupere, quando aplicáveis e sustentados, URL e verbo, inputs com tipos e exemplos permitidos quando disponíveis, saídas, cabeçalhos, parâmetros de path ou query, timeouts e códigos de status esperados. Explique caminhos, condições e efeitos de tratamento de respostas, inclusive encerrar sem publicar, quando mudarem a conclusão. Para mensageria ou banco de dados, distinga o contrato, direção, origem e destino conhecidos, dados lidos ou alterados e efeitos demonstrados de sucesso, duplicidade, vazio ou falha conforme o caso. O comportamento observado de um consumidor não comprova o que o provedor decide internamente. [Condições de P03.1 e exemplos C-P03-01/02/08](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/94b5e42960713670d1519a74fe8dd0f7b3afc03e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r03/BASE-P03-HUM.md#L93-L107) · [Limites de evidência de uma relação](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/03-onboarding-e-compreensao.md#L49-L56)

<a id="k-r04-r04-her-p03-3"></a>

## Origem e evidência de uma afirmação

**Unidade `r04:R04-HER-P03-3`, revisão R04, recorte `inteiro`.** Herança funcional de R03 preservada em R04 no alcance documentado. Recupere a origem de edição e vincule a afirmação à revisão e à evidência mais específica permitida. A [parcela de representação](#k-r04-r04-her-p03-3-representacao) conserva as duas fontes quando a conclusão depender de ambas. [Registro R04](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-her-p03-3).

<a id="k-r04-r04-her-p03-3-representacao"></a>

## Uma origem principal de edição e evidências suficientes

**Unidade `r04:R04-HER-P03-3`, revisão R04, recorte `representacao`.** [Inteiro da unidade](#k-r04-r04-her-p03-3). O proprietário editorial mantém uma origem principal por fato. Outras páginas remetem a ela no recorte aplicável. Se a afirmação depende de duas origens probatórias, preserve os vínculos com ambas e a função de cada uma. Uma vista, índice ou resumo derivado pode orientar a consulta. Sua edição não substitui a atualização da origem principal nem demonstra o significado que o leitor não recuperou.

Vincule cada afirmação ao repositório e revisão e ao localizador mais específico e permitido, como arquivo, seção, classe, método, linha, coluna, cláusula ou bloco de infraestrutura. Um documento sem linhas exatas precisa de uma coordenada material equivalente. Uma referência criada para um leitor não concede direito a outro e não transfere ao derivado a autoridade da fonte. O julgamento de [qual afirmação a evidência sustenta](memoria-e-evidencias.md#k-memoria-natureza-e-escopo) e o [ato de alterar e publicar](contribuicao-e-publicacao.md#k-contribuicao-publicar) têm seus próprios critérios. [P03.3 e origem por fato](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/94b5e42960713670d1519a74fe8dd0f7b3afc03e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r03/BASE-P03-HUM.md#L19-L28) · [R04, herança de P03.3](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-her-p03-3) · [U3, origem principal e derivados verificáveis](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/94b5e42960713670d1519a74fe8dd0f7b3afc03e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r03/P04-CONSOLIDADO.md#L44-L56)

<a id="k-r04-r04-dec-016"></a>

## Formatos e estruturas em refinamento

**`r04:R04-DEC-016`, revisão R04, recorte inteiro.** P03.22 pede legibilidade e manutenção por agentes com qualidade, precisão e profundidade, buscando menor custo em tokens, ACU, tempo e recursos. A comparação futura de agrupamentos deve preservar significado e ser feita conforme a finalidade da consulta, usando os casos previstos em P03.20/C-P03-07. Agentes devem detalhar posteriormente arquivos, formatos, índices, unidades, granularidade, descoberta gradual e instruções concretas, orientados pelas definições já existentes do Motor e da Engenharia Agêntica.

Markdown legível ligado a manifestos e registros de evidência, como a estrutura ilustrativa de F3, compõe uma alternativa. D02-CT-02 e D02-PROP-007 propõem conteúdo legível, proveniência, revisão e campos, sem determinar schema, nomes, armazenamento ou indexador. `AGENTES.MD` e `PENDENCIAS.MD` em HUM-10 são propostas de nomes para a IDE futura. Seu contrato e reconhecimento permanecem abertos e esses nomes não substituem o `AGENTS.md` operacional nem justificam criar colisão por caixa. [P03.22 no saldo R04](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-016) · [D02-CT-02 candidato](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/CONTRATOS-CANDIDATOS.md#L9-L11) · [HUM-10 e limites](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/REGISTRO.md#hum-10) · [Estrutura ilustrativa F3](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/05-evidencias-e-memoria.md#L53-L61)

<a id="k-r04-r04-dec-017"></a>

## Manter uma regra a partir de sua origem

**`r04:R04-DEC-017`, revisão R04, recorte inteiro.** O percurso funcional aceito é encontrar a regra, recuperar a origem principal, alterar no escopo autorizado, identificar referências afetadas e verificar o resultado. Uma regra citada por outra Sigla, uma vista ou um índice pode ter dependentes que não mudam de bytes. O [estado de validade](validade-e-drift.md#k-d02-hum-08) e o direito de edição continuam vinculados ao objeto efetivo. Mecanismo, formato e implementação permanecem em especificação. [R04-DEC-017](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-017)

<a id="k-r04-r04-dec-018"></a>

## Evidência a obter na comparação

**`r04:R04-DEC-018`, revisão R04, recorte inteiro.** A demonstração futura deve colocar um pequeno Micro na rota de um Meso e comparar dois usos. O primeiro é consultar rapidamente um parâmetro na revisão aplicável. O segundo é compreender e modificar uma regra dentro do escopo autorizado, preservando condições, exceções, evidência e referências afetadas. Os resultados devem fundamentar a escolha da estrutura. R04-DEC-019 mantém os exemplares, os ensaios e a execução para a etapa devida. O êxito de outro agente ao consultar essa base não é critério de conclusão do produtor. [R04-DEC-018/019](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#L288-L316)

<a id="k-d01-d01-dec-005"></a>

## Fonte canônica e auxiliares

**Unidade `d01:D01-DEC-005`, revisão r2, recorte `inteiro`.** Decisão explícita reproduzida em discovery pela declaração D01-S05/E07. O conhecimento canônico fica nos repositórios Git, versionável, portátil e reutilizável por engenheiros autorizados. Caches transitórios, índices técnicos e outros auxiliares são permitidos. A substituição da fonte canônica exige decisão posterior. A decisão preserva a escolha de armazenamento nos repositórios e deixa os mecanismos específicos para o refinamento. [Registro D01 r2](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REGISTRO.md#d01-dec-005).
