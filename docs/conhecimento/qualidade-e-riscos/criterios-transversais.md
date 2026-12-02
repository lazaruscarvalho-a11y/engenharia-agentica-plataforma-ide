# Critérios transversais de qualidade

<a id="k-qualidade-adequacao-da-prova"></a>
## Avaliar a propriedade que interessa à tarefa

A saída de uma integração precisa preservar campos, revisão, efeito e estados de erro e ser acessível pelo cliente pertinente. Uma referência transportada pode apontar para um caminho ilegível. No exemplo de CodeWiki via MCP, devolver um caminho, abri-lo no Devin e entender o arquivo demandam evidências próprias. Para uma vista arquitetural, confronte o modelo e o resultado renderizado com as relações do sistema. Validade sintática, legibilidade, fidelidade, conversão e capacidade de regenerar a vista são resultados distintos. [S3, alcance da verificação][alcance]

A compreensão compara afirmações com os trechos, revisões, condições, exceções e contraevidências pertinentes. Informe as áreas lidas e as fontes excluídas ou inacessíveis. Uma aresta pode faltar porque o grafo cobre outro recorte. Duas respostas derivadas do mesmo grafo não oferecem duas origens independentes. Um código tem evidência da revisão lida, um teste tem evidência da execução observada e uma prova de implantação depende do ambiente e versão pertinentes. Metadados e hashes identificam objetos no alcance observado. Autoria e competência dependem do ato e da fonte. [S3, fundamentação da explicação][alcance] · [Protocolo candidato D02][d02]

<a id="k-qualidade-uso-e-validade"></a>
## Utilidade, lacunas e validade

Avalie o resultado em relação ao pedido do Engenheiro, incluindo revisão, cobertura, custo, tempo e contexto. Uma conclusão que muda de canal, condição ou exceção pode exigir revalidação. Em F3-CA22, a avaliação distingue o que ainda se sustenta, o que exigiu nova verificação e o que continua pendente. O sucesso da consulta futura tem prova própria. O [DoD do produtor de conhecimento](../onboarding/investigacao-e-compreensao.md#k-p03-dod) incide sobre composição, autoridade, cobertura, comportamentos, rastreabilidade, tratamento de lacunas e entrega da base. [S3, produção e consumo][alcance]

Uma pendência delimitada pode admitir conclusão com ressalva onde a base e os critérios aplicáveis se sustentam. A falta de uma dependência indispensável afeta a conclusão que a usa. Se a investigação autorizada ainda deixar dúvida sobre criticidade material, cabe esclarecimento pelo Engenheiro. Uma explicação útil permite recuperar sua evidência e deixa a questão pendente disponível a quem dependa dela. [S3, qualificação de lacunas][alcance]

<a id="k-qualidade-permissoes-e-efeitos"></a>
## Permissões e efeitos da avaliação

Verifique direitos no objeto, cliente, operação e destino examinados. Metadados, armazenamento, cache e conteúdo derivado podem expor material conforme os leitores do destino. Os casos candidatos de autorização avaliam divulgação indevida em cada uma dessas superfícies. Um relatório de leitura não prova redistribuição permitida, um mock não demonstra um recurso corporativo e detecção de drift não restaura atualidade. Casos autorizados, prova observada e aprovação de adoção conservam responsabilidades próprias. [S3, prova e denominadores][permissoes] · [D02, alcance das fontes e oráculos][d02]

Essas propriedades orientam a avaliação do produto. A [metodologia candidata e os riscos](avaliacao-e-riscos.md#k-avaliacao-protocolo-candidato) conservam critérios, denominadores e margens no alcance das propostas. Os critérios de reestruturação documental e as verificações normativas de governança possuem seus próprios universos.

[alcance]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/12-avaliacao-riscos-e-provas.md#L12-L23
[permissoes]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/12-avaliacao-riscos-e-provas.md#L40-L46
[d02]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/AVALIACAO.md#L5-L28
