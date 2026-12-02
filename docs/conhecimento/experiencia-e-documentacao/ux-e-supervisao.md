# UX e supervisão da investigação

O Engenheiro precisa reconhecer o conhecimento que sustenta sua atividade, saber em que revisão e condições ele vale e identificar a próxima ação diante de uma lacuna. A apresentação recebe o resultado da [avaliação de suficiência](../onboarding/investigacao-e-compreensao.md#k-p03-dod), conserva seu escopo e mostra o efeito para a decisão atual. [P03.11 e P03.15–19][p03] · [D02, modelo de UX candidato][d02-ux]

<a id="k-p03-aviso-de-lacuna"></a>
## Aviso ao perceber uma lacuna

Catalogar e apresentar a dúvida, lacuna, insuficiência ou incoerência assim que detectada. Localize a fonte e revisão, diga o que a evidência sustenta, descreva a parte ainda incerta e indique o que permitiria prosseguir. O primeiro aviso antecede o levantamento completo das atividades afetadas. Informe se a investigação autorizada pode prosseguir e que decisão exige intervenção humana agora, se houver. Se a criticidade permanecer incerta após as tentativas legítimas, leve ao Engenheiro a menor pergunta útil com fontes, hipóteses ainda compatíveis, verificações feitas e decisão afetada. Dúvida factual sobre a revisão e escolha de produto pedem respostas próprias. [P03.13 e P03.15–18][p03] · [Esclarecimentos aceitos de onboarding][pe04] · [D01-DEC-016 r2][d01-cat]

<a id="k-p03-reapresentacao-de-ressalva"></a>
## Dependência direta ou indireta

Ao identificar uma história dependente, sinalize o vínculo no Workspace. Ao responder a pergunta ou trabalhar em atividade que dependa da conclusão, reapresente a ressalva, inclusive fora do Workspace original. Explicite a relação e a consequência concreta para a ação presente. Uma dependência hipotética conserva o que falta provar. O catálogo estruturado, hierarquizado e instrutivo precisa ser recuperável pelos leitores autorizados a cada leitura ou ciclo conforme relevância. A apresentação seletiva preserva as ressalvas que alteram a decisão. [P03.16–17][p03] · [PE-04, comunicação e reapresentação][pe04] · [HUM-09 r1, síntese editorial][hum09]

No caso aceito de `codigoSegmento`, retirar o campo depende diretamente da evidência sobre o consumidor C. Uma alteração de tarifa cujo valor depende do segmento é exemplo de efeito indireto. Use a ressalva para explicar o risco próprio da tarefa, mantendo destacada a parte do conhecimento que continua sustentada. [Casos aceitos e condições de produção](../onboarding/investigacao-e-compreensao.md#k-pe04-casos-ressalva) · [PE-04, fonte dos dois vínculos][pe04]

<a id="k-d01-d01-dec-016"></a>

### D01-DEC-016 r2 · Pendências estruturadas e contínuas

**Unidade `d01:D01-DEC-016`, revisão r2, recorte `inteiro`.** Determinação de produto reproduzida, em discovery. Catalogue dúvidas, conflitos, impedimentos e lacunas da importação em registros estruturados, hierarquizados, instrutivos, detalhados e rastreáveis para agentes e engenheiros autorizados. A cada leitura ou ciclo de execução, recupere as pendências relevantes e informe seu estado ao Engenheiro. Preserve o [aviso ao detectar](#k-p03-aviso-de-lacuna), a [reapresentação conforme a dependência](#k-p03-reapresentacao-de-ressalva) e as [condições dos casos de onboarding com ressalva](../onboarding/investigacao-e-compreensao.md#k-pe04-casos-ressalva). O catálogo fica recuperável sem carregar todos os registros a cada ciclo. Índices e roteamento permanecem em especificação. [D01-DEC-016, direção reproduzida][d01-cat]

<a id="k-p03-apresentacao-da-primeira-entrega"></a>
## Apresentação na primeira entrega

P03.18 direciona a primeira entrega ao Motor, sem interface gráfica própria construída pela equipe. O agente apresenta diretamente a afirmação afetada, sua fonte, o limite e a próxima ação, com o detalhe recuperável por assunto. Os clientes, a navegação e a experiência final ainda dependem de refinamento próprio. Quando um esclarecimento chega depois do onboarding, registre a origem, a revisão e seu efeito. Ele retroalimenta os níveis pertinentes mediante autorização e validação, com publicação controlada. A entrega local, a verificação do conteúdo, a publicação e a validade da afirmação têm estados distintos. Ao detectar mudança material, identifique os consumidores afetados e impeça uso como atual até reconciliar e verificar. Sem monitoramento comprovado, essa detecção ocorre na próxima leitura ou no próximo ciclo. [P03.18][p03] · [D01-DEC-017 r2][d01-esclarece] · [HUM-08/09 r1][hum08] · [Projeção S3, aviso e atualização][s3]

<a id="k-d02-pen-002"></a>
## D02-PEN-002 r1 · Clareza para o Engenheiro

**Unidade `d02:D02-PEN-002`, revisão r1, recorte `inteiro`.** A questão aberta é como tornar evidência, incerteza e dependências compreensíveis ao Engenheiro, incluindo acessibilidade e recuperação de detalhe nos clientes pertinentes. Relaciona-se a D01-PEN-010, à colaboração e às pendências de HUM-09 e ao limite de maturidade de HUM-11. Em conjunto com [D02-PEN-001](../onboarding/investigacao-e-compreensao.md#k-d02-pen-001), a pergunta de D02 examina como mostrar a evidência que distingue compreensão suficiente de lacuna que torna insegura a alteração. O critério de suficiência fica com o objeto investigado. A apresentação precisa permitir ao Engenheiro localizar a evidência e entender qual decisão a ressalva condiciona. [D02, registro e pendências][d02-reg] · [D01, saldo de UX][d01-pen] · [Retomada D02][d02-ret] · [ONB-PEN-04 no S3][s3-q]

A proposta funcional D02-PROP-006 inclui escopo e revisão, origem e estado da afirmação, evidência navegável e contraevidência, áreas não lidas ou inacessíveis, dependências, impacto, bloqueio e ações possíveis. Os estados de interface estudados incluem vazio, carregando, parcial, obsoleto, conflito, bloqueado, falha e recuperação. A representação deve permitir examinar motivo e dependência atingida, indicando objeto e escopo de uma permissão e alternativa de resposta direta quando pertinente. São propostas de apresentação. Layout, acessibilidade detalhada, notificações e máquina de estados continuam abertos. Nenhum desses exemplos estabelece licença para execução ou escrita. [D02-PROP-006, modelo candidato][d02-ux] · [Procedimentos HUM-03 e retificação][d02-exec]

Comparar futuramente se o Engenheiro distingue o fato na revisão efetivamente observada, a hipótese ainda não confirmada, o efeito para o pedido e o próximo esclarecimento. O cenário de D02 e os encaminhamentos de P03.20/22 oferecem rotas para a avaliação, sujeitas à definição de método, oráculo e critério de compreensão. [Avaliação candidata][d02-av] · [Encaminhamentos de avaliação em R04](../onboarding/investigacao-e-compreensao.md#k-r04-r04-dec-014)

[p03]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/refinamentos/P03-CONHECIMENTO.md#L45-L56
[d02-ux]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/MODELO-FUNCIONAL.md#L37-L41
[pe04]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/evidencias/ESCLARECIMENTOS-ONBOARDING.md#L14-L24
[d01-cat]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REGISTRO.md#d01-dec-016
[d01-esclarece]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REGISTRO.md#d01-dec-017
[hum08]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/REGISTRO.md#L69-L83
[hum09]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/REGISTRO.md#hum-09
[s3]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/03-onboarding-e-compreensao.md#aviso
[d02-reg]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/REGISTRO.md#L115-L126
[d01-pen]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REVISAO.md#L28
[d02-ret]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/RETOMADA.md#L11-L15
[s3-q]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/13-decisoes-e-continuidade.md#onb-pen-04
[d02-exec]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/RETIFICACOES.md#L7
[d02-av]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/AVALIACAO.md#L5-L32
