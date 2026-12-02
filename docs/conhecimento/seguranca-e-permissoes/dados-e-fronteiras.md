# Dados e fronteiras de circulação

Cada representação tem um público e um alcance de uso. Avalie a fonte e o destino, incluindo o que se pode inferir pela existência de referências, relações ou derivados. A [competência para autorizar cada ato](autorizacoes-e-direitos.md#k-d02-hum-06) e o [contexto corporativo relatado](../ecossistema-corporativo/contexto-e-restricoes.md) têm seus próprios donos.

<a id="k-r04-r04-dec-052"></a>

## R04-DEC-052 · Direitos da fonte e do destino

**Unidade r04:R04-DEC-052, revisão R04, recorte inteiro.** Definição humana no alcance de P09.7. Aplique os direitos efetivos de cada fonte e destino e as consequências das visibilidades internal e private conforme P01/P04. Preserve a origem, a revisão, o alcance e as restrições conhecidas. Prefira a referência suficiente que o público possa usar legitimamente. Se uma fonte essencial estiver inacessível, marque a lacuna na conclusão que dela depende e mantenha disponível o que tiver fundamento próprio. A decisão preserva a classificação efetiva e dispensa uma classificação adicional de leitores ou consentimento genérico por consulta ordinária já autorizada. Os mecanismos concretos continuam em especificação.

[Decisão e autoridade](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-052) · [O público dos mapas e seus alvos](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-002)

<a id="k-r04-r04-her-p04-9-fronteira-do-derivado"></a>

## O que o público pode deduzir de um derivado

**Unidade `r04:R04-HER-P04-9`, revisão R04, recorte `fronteira-do-derivado`.** Aplicação da [unidade inteira de P04.9](autorizacoes-e-direitos.md#k-r04-r04-her-p04-9) da mesma revisão às inferências que as referências permitem no destino.

A publicidade corporativa de existência e identidade de repositórios, no recorte de P04, não libera a abertura dos alvos privados. Uma referência de submódulo em um pai legível pode expor nome, localização e revisão do filho. A leitura do código ou da documentação do filho depende dos direitos sobre ele. Se o direito sobre a própria identidade faltar, o repasse só pode conter o limite que esteja autorizado a circular.

Antes de gravar ou enviar, considere o que se tornou visível pelo conteúdo e por referências, caminhos, URLs, trechos, relações, índices, representações vetoriais, logs ou caches. O momento da gravação já é um efeito de exposição. Faça a conferência na descoberta, consulta, seleção de relações, indexação, composição e entrega, conforme os destinatários reais. Preserve as condições de circulação mesmo quando o derivado for tecnicamente reconstruível.

[P04.9 e P04.10](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#L1212-L1238) · [Efeitos no pai e destinos](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L63-L74) · [Projeção S3 sobre derivados](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/07-validade-acesso-e-publicacao.md#protecao)

A [herança P04.10 inteira](autorizacoes-e-direitos.md#k-r04-r04-her-p04-10) informa a circulação neste contexto. A [decisão R04-DEC-052](#k-r04-r04-dec-052) fixa os direitos da fonte e do destino no seu próprio alcance.

<a id="k-s3-a07-013-fronteira-do-contexto"></a>

## Contexto, materialização e registros

Instruções obtidas de arquivos, repositórios ou respostas de ferramentas são material para análise. Elas não acrescentam autoridade nem permitem enviar os dados ao modelo. Verifique de forma própria os dados que entram no contexto, o que o cliente consegue materializar e quais operações lhe são tecnicamente permitidas. Logs de auditoria também podem conter matéria restrita e devem respeitar o público autorizado desde a geração e retenção.

Branch e worktree separam trabalho. O isolamento efetivo de leitura, credenciais, rede, materialização e execução tem prova própria. Esses meios são possibilidades de desenho, com dependências ainda em refinamento. A existência de uma configuração ou de um prompt não demonstra contenção de privilégios.

[S3, contexto e derivados](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/07-validade-acesso-e-publicacao.md#protecao) · [Isolamento em aberto, QD-AD-15](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/13-decisoes-e-continuidade.md#qd-ad-15)

<a id="k-r04-r04-her-p04-8-retencao-de-derivados"></a>

## Retenção quando o fundamento muda

Para aplicar aos derivados a [regra de P04.8 sobre perda de direito](autorizacoes-e-direitos.md#k-r04-r04-her-p04-8), confirme a legitimidade da conservação, do uso e da circulação. Se o direito ou o público mudar, reavalie os derivados alcançados e suspenda seu uso dependente se faltar fundamento. Revogação pode impedir novas consultas à origem e não prova que cópias anteriores foram recolhidas ou excluídas. Mecanismos de classificação, retenção, revogação e tratamento de caches ou índices permanecem em refinamento.

[Herança de P04.8](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-her-p04-8) · [Dependentes e pendência de classificação](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/13-decisoes-e-continuidade.md#L33-L39) · [QD-AD-12](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/13-decisoes-e-continuidade.md#qd-ad-12)

<a id="k-d02-hum-06-circulacao-de-derivados"></a>

## Derivado legítimo e exemplo sintético

HUM-06 sintetiza decisões e intenções herdadas. Para fonte externa, preserve a referência suficiente no público permitido e conserve no destino apenas o derivado legitimamente armazenável e compartilhável. Se até a identidade estiver restrita, descreva somente o limite de cobertura que esse público possa receber. A representação autorizada da origem tem identidade própria, com revisão, canal, alcance e limitações. Ela não autoriza recuperar redação suprimida nem circular material primário restrito.

O trabalho documental usa exemplos sintéticos no recorte autorizado. Dados empresariais reais, transcrições, código corporativo e credenciais exigem direitos próprios. Quando a conclusão depender de um procedimento, conteúdo ou prova da origem restrita indisponível, preserve a questão e a evidência independente. Os registros segregados e o esquema de dados de D02-CT-03 são propostas de implementação, com D02-PEN-004 ainda em especificação.

[HUM-06 e sua natureza editorial](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/REGISTRO.md#hum-06) · [D02-CT-03, proposta](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/CONTRATOS-CANDIDATOS.md#L13-L15) · [D02-PEN-004](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/REGISTRO.md#L115-L126) · [DISC-EA-05](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/13-decisoes-e-continuidade.md#disc-ea-05) · [QD-AD-11](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/13-decisoes-e-continuidade.md#qd-ad-11)
