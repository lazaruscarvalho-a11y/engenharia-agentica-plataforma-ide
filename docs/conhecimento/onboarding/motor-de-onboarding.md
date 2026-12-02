# Motor de Onboarding

<a id="k-pe-03-finalidade-do-motor"></a>

## O que o Motor produz

No recorte inicial, o Motor funciona na máquina de trabalho e parte do escopo de investigação autorizado pelo Engenheiro. Produz conhecimento reutilizável sobre o repositório, sobre a revisão examinada e sobre as relações efetivamente estudadas na Sigla. Examina as fontes aplicáveis a cada aplicação, incluindo finalidade, regras, responsabilidades, fluxos, código, contratos, configurações, integrações, testes, infraestrutura e procedimentos documentados. O onboarding preserva a aplicação. Alterações posteriores, inclusive refatoração, têm escopo e autorização próprios. [PE-03][escopo] · [P03.2][p03].

<a id="k-pe-03-estado-de-entrada"></a>

## Identificar a entrada e o estado examinado

O Engenheiro pode indicar repositórios em um diretório local, colocá-los na pasta da Plataforma, informar links GitHub ou pedir busca por fontes acessíveis de uma Sigla. Em cópia local, usar a branch existente por padrão, salvo indicação do Engenheiro, e registrar o commit-base, a branch efetiva e as alterações locais pertinentes. Em links GitHub, usar a branch específica indicada ou main quando o link identifica a raiz. Fixar a revisão observada e os direitos. Distinga o material localizado, obtido e efetivamente lido, as fontes inacessíveis e as regiões excluídas pelo escopo. [P03.7 e estado de entrada][p03].

<a id="k-r04-r04-her-p03-5"></a>

### Buscar os repositórios da Sigla

**Unidade `r04:R04-HER-P03-5`, revisão R04, recorte inteiro.** Quando a entrada pedir busca por Sigla, procure todos os repositórios encontráveis dentro do acesso autorizado. Registre a busca e a seleção efetivas, o que foi obtido e analisado e as falhas encontradas. O DoD dispensa a prova do total de repositórios da Sigla. A ausência na seleção não demonstra inexistência. R04 preserva a definição funcional de P03 da R03. [Herança de P03.5](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-her-p03-5)

<a id="k-r04-r04-her-p03-8"></a>

### Identificar o pertencimento do repositório

**Unidade `r04:R04-HER-P03-8`, revisão R04, recorte inteiro.** No ambiente relatado, o nome do repositório identifica obrigatoriamente sua Sigla. Nesse recorte o Motor identifica o pertencimento e organiza a cópia na Sigla de origem. O uso por uma atividade de outra Sigla conserva esse pertencimento. R04 preserva a definição funcional de P03 da R03 e a natureza contextual do relato. [Herança de P03.8](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-her-p03-8)

<a id="k-pe-03-saidas"></a>

## Entregar Micro e Meso

Micro explica ou aponta ao conhecimento sustentado no repositório e no estado examinados. Meso torna recuperáveis as responsabilidades, os commits dos Micros efetivamente examinados, os vínculos e os limites do conjunto. Uma nova execução ou um entendimento validado sobre um Micro deve enriquecer o conteúdo pertinente do Meso, preservando a revisão conhecida dos demais repositórios e a cobertura desta rodada. Ao observar somente um lado de uma integração, qualificar a conclusão com o contrato, o sentido, a revisão, o efeito observado ou documentado e a evidência faltante. O acesso e a inclusão de outro repositório mantêm seus próprios requisitos. [Camadas](../camadas-e-workspaces/micro-meso-macro.md) · [P03.1 a P03.10][p03].

<a id="k-pe-03-estado-da-entrega"></a>

## Concluir e relatar o estado real da entrega

A conclusão no recorte exige que os sete critérios aplicáveis de [produção](investigacao-e-compreensao.md#k-p03-dod) tenham evidência na entrada identificada. Com ressalvas delimitadas, o resultado pode ser concluído se ainda for fiel no alcance declarado. Se faltar condição indispensável, indicar a parte parcial ou impedida, preservar a entrega independente e explicitar quando aguarda esclarecimento do Engenheiro. Indicar onde os artefatos Micro/Meso efetivamente chegaram, as revisões, a cobertura, as ressalvas e os consumidores. A forma de apresentação tem refinamento próprio. [P03, condição de conclusão][p03].

<a id="k-pe-03-uso-posterior"></a>

## Relacionar o resultado ao uso posterior

Uma consulta posterior parte da pergunta, da composição e das permissões pertinentes. Seu êxito pode evidenciar a utilidade da base para aquele consumidor. O DoD do produtor conserva as condições de cobertura, fidelidade, rastreabilidade e entrega da produção própria. Um objetivo particular do Engenheiro e o sucesso dessa consulta posterior ficaram fora das condições de fechamento da produção. A [exceção futura de execução local](procedimentos-e-execucao-local.md#k-d02-hum-03) tem condições próprias. Os contratos de representação, os mecanismos e a avaliação formal têm estado e comprovação específicos. [Adendo Motor e Workspaces][adendo] · [Separação produtor e consumidor][tema].

[escopo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L84-L93
[p03]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/refinamentos/P03-CONHECIMENTO.md
[adendo]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/MOTOR-E-WORKSPACES-DE-ATIVIDADE.md#L13-L30
[tema]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/03-onboarding-e-compreensao.md#produtor
