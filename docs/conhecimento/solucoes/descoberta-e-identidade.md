# Descoberta e identidade da Solução

PE-08 abrange a descoberta arquitetural, a delimitação de uma Solução, sua identidade e o repositório que conserva seu conhecimento para reuso. As relações entre componentes, os estados estudados e a revalidação estão em [Composição e relações da Solução](composicao-e-relacoes.md). As seis definições funcionais pertencem ao discovery. Os mecanismos seguem em refinamento. [Saldo P08.1–6][saldo].

<a id="k-r04-r04-dec-040"></a>

## Delimitação da descoberta

**Identidade `r04:R04-DEC-040` · revisão de origem R04 · recorte inteiro.** Direção humana de P08.1. A descoberta arquitetural investiga as relações entre repositórios e as aplicações contidas neles, com suas particularidades, propriedades, efeitos e consequências. O Analista delimita o alcance e a abrangência com a ajuda do agente, que investiga, explica e sugere o recorte. A delimitação funcional e a comprovação técnica conservam suas evidências próprias. [Decisão][d040] · [Resposta a P08.1][u1].

A finalidade orienta a escolha da representação. Um mapa candidato pode apoiar a identificação e delimitação iniciais, com [condições e lacunas explícitas](composicao-e-relacoes.md#k-r04-r04-dec-041). A [base própria](#k-r04-r04-dec-042) guarda o entendimento mantido para recuperação e reuso entre Workspaces. Evidências e mapas candidatos podem preceder a confirmação pelo Analista. A comparação concreta das representações ficou para depois. [Resposta a P08.1][u1] · [Sucessão na S3][s3].

Evidenciar uma relação, incluir um repositório na atividade e obter leitura são atos distintos. O agente explica ao engenheiro o indício, a lacuna, a revisão conhecida, o direito necessário, os limites e o que ainda pode prosseguir. O engenheiro decide a inclusão na atividade. O vínculo com a Sigla tem competência própria do Analista. Um Workspace consulta a relação conforme a pertinência à atividade e o direito efetivo. [Fronteira do Workspace][workspace] · [Onboarding e repositórios relacionados][onboarding].

Mudança ou dúvida material na finalidade, na fronteira ou no comportamento funcional acordado exige encaminhamento ao Analista. Preserve o trabalho comprovadamente independente e identifique o que aguarda tratamento. [Revalidação da composição](composicao-e-relacoes.md#k-r04-r04-dec-044) · [Decisão][d044].

<a id="k-r04-r04-dec-042"></a>

## Identidade, referência e repositório próprio

**Identidade `r04:R04-DEC-042` · revisão de origem R04 · recorte inteiro.** Direção humana de P08.3 e P08.1. A Solução terá identificação e referência estáveis, será reutilizável e acessível e terá repositório próprio como camada da Plataforma. O acesso e o reuso dependem dos direitos efetivos no objeto, recorte e destinatário pertinentes. Identificadores concretos, composição de cada descoberta, organização física e ferramental permanecem em [refinamento](#k-r04-r04-pen-042). [Decisão][d042] · [Resposta a P08.3][u3].

O escopo anterior registrou alternativas de guardar evidências, sugerir mapas ou construir uma base. R04-U021 e R04-RET-08 estabelecem o repositório próprio e a delimitação pelo Analista. O selo “BASE EM DECISÃO” no diagrama histórico fala pela edição em que foi produzido. Mapas candidatos continuam úteis durante a descoberta, e procedimento, vistas e ferramentas conservam seus saldos próprios. [Escopo anterior][escopo] · [Retificações R04-RET-08/09][ret] · [Leitura histórica do diagrama][fig].

<a id="k-r04-r04-dec-045"></a>

## Autoria e competência

**Identidade `r04:R04-DEC-045` · revisão de origem R04 · recorte inteiro.** Direção humana de P08.6. A Solução não tem representante formal. Quem a identifica, inicia sua descoberta, cria o repositório ou faz seu primeiro commit conserva a autoria e a proveniência do ato, sem adquirir responsabilidade permanente. A mesma regra se aplica a contribuições diretas no repositório da Solução e indiretas em Micros ou Mesos participantes. A competência do Analista para delimitar a descoberta e os direitos de cada operação permanecem em seus escopos. Negócios conserva competência própria. R04-RET-09 registra a rejeição da proposta anterior de instituir um time mantenedor formal. [Decisão][d045] · [Retificação][ret] · [Papéis e delegação na S3][papeis].

<a id="k-r04-r04-pen-040"></a>

## Procedimento de descoberta

**Identidade `r04:R04-PEN-040` · revisão de origem R04 · recorte inteiro.** O procedimento de descoberta e sua representação concreta foram postergados para refinamento. A especificação futura deve preservar a competência do Analista, as finalidades já definidas e a [pendência de representação e demonstração](composicao-e-relacoes.md#k-r04-r04-pen-041). [Pendência][p040].

<a id="k-r04-r04-pen-042"></a>

## Próxima questão de PE-08

**Identidade `r04:R04-PEN-042` · revisão de origem R04 · recorte inteiro.** Identificadores concretos, nomes, organização física, equivalência ou duplicidade e critérios de evolução da identidade ficaram para refinamento. A próxima pergunta de B01 é **quais evidências distinguem a evolução de uma Solução da criação de outra?** A comparação de finalidades e fronteiras e a preservação do histórico constam de sugestões anteriores. A decisão sobre evidências e critérios ainda requer refinamento pela autoridade competente. A retomada D02-PEN-001/002 segue sua agenda própria de compreensão suficiente e apresentação de lacunas ao engenheiro. [Pendência][p042] · [Sugestões de A021][a021] · [Retomada B01][retomada].

<a id="k-r04-r04-pen-045"></a>

## Colaboração e recuperação

**Identidade `r04:R04-PEN-045` · revisão de origem R04 · recorte inteiro.** Os mecanismos de colaboração, conflito, continuidade, publicação e recuperação ficaram para refinamento. A discussão de A021 aborda entendimentos concorrentes, atualização parcial e reuso da Solução em outro Workspace. A021 encaminha a investigação de alcance e proveniência às frentes S1/S2/S3, P03, P04, P05 e P07. A autoria dos atos, os direitos reais e a competência para delimitar a Solução orientam o refinamento. [Pendência][p045] · [Encaminhamentos de A021][a021].

<a id="k-evidencia-historica"></a>

## Evidência histórica

O grupo P08 encerrou o levantamento e a definição funcional, com seis pontos e seus detalhamentos postergados. O recibo R04 identifica o commit de conteúdo `0254a33357c16f5843c248d369b72d93267c2e7c` e sua releitura documental na publicação revisável. A S3 preserva a sucessão entre alternativas e decisões. B01 registra quais representações foram integradas e quais foram ajustadas para circulação. Implementação, comportamento no ambiente e aplicação nativa de Fontes têm provas próprias. [Fechamento de P08][fechamento] · [Recibo R04][recibo] · [Integração documental][integracao] · [Sucessões da S3][sucessoes].

[saldo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/SALDO-P01-P09.md#L73-L78
[d040]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-040
[d042]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-042
[d044]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-044
[d045]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-045
[u1]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/fontes/CADERNO-P08.md#L205-L211
[u3]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/fontes/CADERNO-P08.md#L234
[a021]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/fontes/CADERNO-P08.md#L335-L352
[p040]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REFINAMENTOS-POSTERGADOS.md#L229-L233
[p042]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REFINAMENTOS-POSTERGADOS.md#L241-L245
[p045]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REFINAMENTOS-POSTERGADOS.md#L259-L263
[ret]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/HISTORICO-E-RETIFICACOES.md#L14-L15
[fechamento]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/HISTORICO-E-RETIFICACOES.md#L20
[escopo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L146-L152
[s3]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/7385e67f64a8cf5725b5ee8f2f8a0e928651183a/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/01-visao-e-autoridade.md#pe08
[papeis]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/7385e67f64a8cf5725b5ee8f2f8a0e928651183a/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/08-papeis-e-delegacao.md#L1-L3
[workspace]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/02-camadas-e-workspaces.md#fronteira
[onboarding]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/03-onboarding-e-compreensao.md#L47-L53
[fig]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/7385e67f64a8cf5725b5ee8f2f8a0e928651183a/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/09-documentacao-visual.md#figura-historica
[retomada]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/RETOMADA.md#L3-L6
[recibo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/auditorias/consolidacao-sessao-r04/RECIBO-PUBLICACAO.json
[integracao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/continuidade/INTEGRACAO-DOCUMENTAL.md
[sucessoes]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/7385e67f64a8cf5725b5ee8f2f8a0e928651183a/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/sucessoes.md#L24-L26
