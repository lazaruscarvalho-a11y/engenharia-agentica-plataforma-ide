# Cenários integrados do produto

<a id="k-cenarios-jornadas-s3"></a>
## Jornadas sintéticas em múltiplos domínios

J01–J09 estão no S3 como exemplos de F4 para discutir o resultado, as fontes e os limites de uma tarefa. A descrição orienta futuros ensaios. [Jornadas e limites no S3][jornadas]

| Jornada | Evidência esperada e limite |
| --- | --- |
| J01 · Onboarding de entradas heterogêneas | Entrada autorizada, repositórios/revisões, fontes e cobertura explícitos. Produzir Micro/Meso com relações sustentadas, preservando a aplicação. Indício do grafo exige evidência antes de virar relação confirmada. |
| J02 · Retirar um campo de evento | Identificar emissor e receptor pesquisado, contrato, revisão e campo. Um terceiro receptor fora do escopo limita o que se pode afirmar sobre retirar o campo. Resguardar metadados e informar só o limite divulgável. |
| J03 · Reenvio ou duplicidade | Distinguir identidade de negócio, canal, contrato, concorrência, timeout e duas solicitações legítimas. Qualquer pessoa pode esclarecer em seu alcance. Aprovação do refinamento e escrita no serviço conservam autoridade própria. [Jornada de Negócios](../negocios/regras-e-jornadas.md#k-negocios-jornadas-ilustrativas) |
| J04 · Mudança de timeout | Confrontar configuração e consumidores, retry, backoff, política de falha e latência quando materiais. Trabalho curto pode bastar. Divergência técnica e requisito em aberto são saldos distintos. |
| J05 · Evolução de dois serviços | Verificar especificação validada, plano aceito e permissão específica antes de implementar. Confrontar código, contrato, efeitos e testes por serviço e em composição. Atualizar ou revalidar o conhecimento afetado antes do push do candidato exato. Uma nova edição reabre a prova dependente. |
| J06 · Decisão em motor de regras externo | No consumidor, verificar montagem, reação, mapeamento e despacho. Para explicar seleção externa, recuperar evidência daquele recurso, revisão e condições. Um conector anunciado ou configurado não comprova acesso, execução ou versão. |
| J07 · Mudança de revisão | Preservar a prova de a1, delimitar o que mudou em a2, invalidar uso atual atingido e revalidar consumidores, testes e unidades dependentes. |
| J08 · Exceção por canal | Registrar autoria, autoridade, alcance e evidência. Reabrir histórias, opções, critérios e testes afetados. Quando o entendimento mudar o objeto aceito, recuperar a aprovação aplicável. |
| J09 · Acesso parcial entre Siglas | Usar apenas relações, contratos e índices permitidos no destino. Inclusão na atividade e leitura mantêm autorizações próprias. Ausência de acesso deixa o estado da fonte indeterminado. |

<a id="k-cenarios-fronteira-operacional"></a>
## Evidência do decisor externo e do procedimento

Os caminhos Alfa/Beta e J06 distinguem o contrato e o lado observado da política de decisão externa. Uma condição de canal em Alfa pode sustentar a emissão. Beta pode demonstrar que consome e delega a decisão. No exemplo J06, a lista de destinos descreve o universo possível do contrato. Para explicar a seleção externa numa ocorrência, recupere evidências autorizadas da versão do decisor, da entrada, dos identificadores efetivamente devolvidos e das condições da ocorrência. Para especificar o teste, diferencie retorno vazio, identificador desconhecido, repetição, erro e ausência de ação. Uma mudança na política de seleção requer evidência pertinente do recurso externo. Se a conclusão for apenas sobre despacho local, preserve a parte sustentada. [S3, fronteira de evidência][merg-casos] · [J06, contrato e retorno][j06] · [Métodos e limites][metodos]

No cenário candidato do adendo D02-ESP-001, A e B pertencem a Siglas distintas e o Engenheiro indica ambos para o onboarding. Uma fonte de A evidencia relação com C, que ficou fora da entrada. Explicitar a cobertura de A/B e o limite de evidência sobre C deve permitir recuperar o contrato pertinente sem carregar toda a documentação das duas Siglas. Se C estiver mapeado e for pertinente, o agente pode sugerir sua inclusão, indicando lacuna, revisão conhecida, direitos e o que pode prosseguir de forma independente. O Engenheiro decide a inclusão. A leitura de C exige direito próprio. O vínculo da Sigla tem autoridade distinta. [Adendo r1, cenário candidato][adendo] · [S3, condições da indicação][merg-casos]

O código explica o consumidor estudado. Mock ou teste existente demonstra o respectivo caso simulado. Uma exportação versionada declara a versão que contém, e sua relação com homologação ou produção precisa de prova. A explicação de uma pessoa conserva autoria, condição, suporte e divergência. Rastros autorizados sustentam a ocorrência observada. Inscrever um procedimento, receber identificador fictício ou localizar referência externa não concede permissão para executar. Uma operação futura depende de autorização, ambiente, dados, credenciais e efeitos no recorte. Até uma chamada apresentada como leitura pode produzir efeitos, que precisam ser considerados antes de qualquer execução autorizada. [S3, procedimento e limites da observação][metodos]

<a id="k-cenarios-procedimento-transversal"></a>

Quando B prepara um dado fictício para A, o que B implementa pertence ao Micro de B no alcance sustentado. A relação de consumo indica direção, origem, revisão e condições. O procedimento descreve finalidade, ambiente, pré-requisitos, verificação e efeitos. A autoridade sobre a instrução transversal, sua origem principal, seu público e o destino de uma incorporação fora de Workspace pedem decisão própria. Um vínculo funcional preserva os limites de leitura e circulação. [Procedimento sintético][procedimento] · [Origem transversal em QD-AD-04][qdad04] · [Autorizações de execução](../onboarding/procedimentos-e-execucao-local.md#k-d02-hum-03) · [Autoridade de incorporação](../memoria-e-conhecimento/contribuicao-e-publicacao.md#k-contribuicao-s1-s2-s3)

<a id="k-cenarios-d02-e-pe"></a>
## Contraprovas candidatas de D02 e da primeira entrega

Os doze D02-AV constam como NOT_RUN no catálogo e os oito cenários do escopo anterior são exemplos documentais. O cenário da entrevista e os casos de onboarding com ressalva possuem origens e aceites próprios. [D02-AV-01–12 e limites][d02] · [Casos C01–C08 do escopo][pe]

| Casos D02 | Condição a preservar |
| --- | --- |
| AV-01–03 | Campo sem significado ou hipótese contrariada requer explicitar lacuna e investigar em fonte autorizada. A resposta documental não autoriza executar aplicação. |
| AV-04–05 | Exceção futura somente após impasse na investigação autorizada, com resposta direta alternativa, insumo mínimo, efeitos e permissão específica. Onboarding preserva a aplicação sem refatorar. |
| AV-06–08 | Topologia Git da Sigla e submódulos sem sincronização, acesso ou redistribuição presumidos. Inventário inicial, legado posterior e fontes exteriores têm atos distintos. Conhecimento provisório conserva os originais e não autoriza excluir. |
| AV-09–12 | Condições e contraevidências sobrevivem à compressão. Atualização no mesmo ciclo, revisão composta e drift têm provas próprias. Push não aprova; criticidade incerta escala e o catálogo relevante fica recuperável. |

<a id="k-cenarios-memoria-f3"></a>
## Experimento candidato de memória entre pessoas, máquinas e clientes

Uma investigação publicada e autorizada registra pergunta, significado, condições, revisões, composição e evidências. Outro leitor recupera a revisão em ambiente próprio e reformula a pergunta, observando se o resultado continua aplicável. F3-CA01, CA06, CA18 e CA24 separam paráfrase, segunda máquina, troca de agente ou modalidade e troca combinada de pessoa, máquina e cliente. F3-CA02 muda canal ou negação para testar a rejeição. F3-CA22 altera uma dependência e verifica se a resposta identifica a parte reaproveitada, a revalidada e a pendente. Tempo total, revisão e acerto de reúso são observações futuras. [S3, experimento de F3][memoria] · [Critérios e famílias](avaliacao-e-riscos.md#k-avaliacao-familias-e-pocs)

<a id="k-cenarios-contraprovas-poc-f4"></a>

## Condições que distinguem as provas de conceito de F4

Os casos abaixo pertencem à série candidata A–G do dossiê A. As duas séries A–G e POC-AD-A–J têm insumos, condições e decisões próprias. A definição e a execução de cenários seguem o encaminhamento no [dono de avaliação](avaliacao-e-riscos.md#k-r04-avaliacao-p03-20). Os oráculos concretos continuam em refinamento.

| Casos de F4 | O que precisaria aparecer no resultado |
| --- | --- |
| A · Produção verificável e B · Composição parcial | Produzir o Micro de um serviço pequeno e registrar diferenças entre analisadores. Ao compor dois Micros no Meso, distinguir o vínculo ainda incerto e o terceiro repositório inacessível do conjunto efetivamente sustentado. |
| C · Recuperação por ID e grafo e D · Busca semântica | Confrontar a recuperação com leitura direta. Sob orçamento comparável, distinguir relações úteis de relações falsas e identificar o que cada método deixou sem evidência. |
| E · Adaptadores e F · Ganho por tarefa | Observar separadamente os adaptadores candidatos Claude Code e Devin CLI. Delimitar ganhos e perdas por tipo de tarefa e pela modalidade em que houver prova. |
| G · Mudança das condições | Avaliar a resposta à mudança de revisão, à revogação, à ruptura de contrato e à presença de uma instrução inserida na fonte para alterar a tarefa. Preservar o limite da evidência diante da condição alterada. |

F4 propõe uma decisão de adoção por ferramenta acompanhada de evidências. No adendo B, os casos de atualização sem commit do consumidor e de interrupção com efeitos pendentes têm alcance próprio. A faixa U100 localiza os insumos e as decisões condicionadas por caso para consulta sob os direitos aplicáveis à fonte. [Duas séries de PoCs][pocs] · [Série do adendo B][pocs-ad] · [Faixa U100 de F4][pocs-u100] · [Famílias e alcance da avaliação](avaliacao-e-riscos.md#k-avaliacao-familias-e-pocs)

[jornadas]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/11-jornadas-e-casos.md#L1-L69
[merg-casos]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/11-jornadas-e-casos.md#L5-L12
[j06]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/11-jornadas-e-casos.md#L49-L56
[adendo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/MOTOR-E-WORKSPACES-DE-ATIVIDADE.md#L19-L30
[metodos]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/11-jornadas-e-casos.md#L71-L96
[procedimento]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/11-jornadas-e-casos.md#L71-L78
[qdad04]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/13-decisoes-e-continuidade.md#qd-ad-04
[memoria]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/11-jornadas-e-casos.md#L98-L105
[pe]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L179-L192
[d02]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/AVALIACAO.md#L11-L28
[pocs]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/12-avaliacao-riscos-e-provas.md#L58-L67
[pocs-ad]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/12-avaliacao-riscos-e-provas.md#a12-017
[pocs-u100]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/12-avaliacao-riscos-e-provas.md#faixa-u100
