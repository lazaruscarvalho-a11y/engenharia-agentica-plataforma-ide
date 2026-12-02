# Harness e contratos da futura Plataforma

<a id="k-harness-fronteiras"></a>

## Composição candidata e responsabilidade

O núcleo interpreta os contratos, o contexto e os efeitos da operação. O adaptador de ferramenta preserva parâmetros, respostas, falhas e artefatos no contrato pertinente. O adaptador de cliente usa as modalidades realmente disponíveis, com carregamento, contexto e permissões demonstráveis. Registro de capacidades, tratamento de artefatos, rastreabilidade e avaliação dão suporte à seleção e verificação. Uma interface declarada, configuração ou instrução representa capacidade documentada até que a operação e seu resultado tenham prova no ambiente devido. [Modelo candidato de integração][modelo] · [Modalidades](clientes-e-modalidades.md).

<a id="k-harness-contratos-d02"></a>

## Contratos candidatos de D02

| Proposta | Propriedade a especificar |
| --- | --- |
| [D02-CT-01](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/CONTRATOS-CANDIDATOS.md#L5-L7) | Tarefa de compreensão com identidade da entrada, dependências, direitos por efeito, oráculo, perspectivas lida e inacessível, evidências, contraevidências e falhas. |
| [D02-CT-02](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/CONTRATOS-CANDIDATOS.md#L9-L11) | Unidade de conhecimento sustentada por fontes com proveniência, revisão, categoria, suporte, autoridade e dependências. |
| [D02-CT-03](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/CONTRATOS-CANDIDATOS.md#L13-L15) | Ato sob competência, destinatário, finalidade, objeto, revisão, operação e direitos efetivos próprios. |
| [D02-CT-04](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/CONTRATOS-CANDIDATOS.md#L17-L19) | Preparar contribuição na base identificada, comparar, auditar, obter autorização, publicar quando permitido e reler o destino. |
| [D02-CT-05](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/CONTRATOS-CANDIDATOS.md#L21-L23) | Atualizar ou revalidar a relação código, contrato, conhecimento e validação no mesmo ciclo de commit ou PR, antes de fechar. Recuperar as dependências, demonstrar os estágios de drift e manter aberto o trabalho dependente enquanto a consistência não estiver demonstrada. [Dono de validade](../memoria-e-conhecimento/validade-e-drift.md#k-d02-hum-08). |
| [D02-CT-06](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/CONTRATOS-CANDIDATOS.md#L25-L27) | Responder e retomar pela fonte e pelo estado efetivamente recuperados, com correções atribuíveis e tratamento de lacunas. |

Os contratos acima conservam estatuto candidato de produto. Campos, tecnologias, formatos de interoperabilidade e operação real seguem em refinamento. A família CT-001 a CT-008 tem origem e status normativo próprios. [Contratos D02][d02] · [Candidatos normativos](../../governanca/candidatos.md).

<a id="k-d02-d02-pen-005"></a>

## D02-PEN-005 · Representação, reconhecimento e adaptação

**Unidade `d02:D02-PEN-005`, revisão r1, recorte `inteiro`.** D01-PEN-006 e HUM-07/10 dão origem a este refinamento. Permanecem em aberto os schemas, os índices, o reconhecimento dos nomes candidatos `AGENTES.MD` e `PENDENCIAS.MD` e a adaptação a clientes com capacidades distintas. As convenções da futura IDE e os [adaptadores por modalidade](clientes-e-modalidades.md#k-d02-d02-pen-005-adaptadores) requerem especificação e prova próprias. O `AGENTS.md` de operação conserva sua identidade. Stack, protocolos e forma definitiva seguem sem decisão. [Registro da pendência e proposta relacionada](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/REGISTRO.md#L111-L123)

<a id="k-harness-falhas-e-retomada"></a>

## Operar limites e retomar com prova

A proposta de execução registra a edição de instruções, filtros, mecanismos, operações, saídas e direitos. Diante de possível escrita após timeout, o operador precisa recuperar o estado no destino antes de repetir. Se faltar prova de efeito, preservar o independente e suspender a parte cujo estado depende da confirmação. Falhas de uma opção não necessária podem ter alternativa autorizada, enquanto uma condição obrigatória exige que seu efeito seja observado. Verificar portabilidade usando estado e evidência suficientes ao consumidor em outra sessão, registrando o que muda por cliente ou modalidade. [Falhas e evolução][falha] · [Limites de contribuição e publicação](../memoria-e-conhecimento/contribuicao-e-publicacao.md).

[modelo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/04-integracoes-e-harness.md#contrato
[d02]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/CONTRATOS-CANDIDATOS.md
[falha]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/04-integracoes-e-harness.md#falha
