# Distribuição e atualização

<a id="k-pe-01-raiz"></a>

## Receber a raiz comum

Na primeira utilização, o usuário clona do GitHub o repositório Macro que serve de raiz comum de distribuição e instalação local. Ao iniciar, recebe as atualizações da raiz. A publicação pelos mantenedores na branch principal, a obtenção da revisão e seu uso na máquina são eventos distintos. A atualização comum permanece disponível mesmo quando o usuário não tem acesso a um repositório privado de outra atividade.

A raiz distribui configurações, instruções, documentação e recursos comuns. A área local pode mostrar Workspaces, Siglas e aplicações guardados em repositórios distintos. A decisão sobre a raiz conserva a topologia de submódulos e deixa a identidade física Workspace/Meso em aberto. [PE-01][pe01] · [R04-DEC-003][dec003] · [Composição Git](composicao-git.md).

<a id="k-pe-01-carga-da-atividade"></a>

## Obter o contexto pertinente à atividade

Ao abrir um Workspace, buscar as dependências pertinentes com a credencial e os direitos efetivos do usuário. Obter para um submódulo a revisão indicada pelo pai. O resultado mostra repositórios carregados, revisões e partes inacessíveis. Em falha total ou parcial, apresentar aviso, último estado ou commit confirmado, trabalho independente que pode prosseguir e ação dependente que aguarda recuperação. Mecanismo e ensaio de recuperação ainda precisam de definição. [Escopo de carga][pe01] · [R04-DEC-005][dec005].

<a id="k-pe-01-catalogo-de-siglas"></a>
<a id="k-r04-r04-dec-002"></a>

## Consultar o catálogo da raiz

**Unidade r04:R04-DEC-002, revisão R04, recorte inteiro.** O catálogo identifica responsabilidades, escopo e domínio das Siglas, com leitura independente da Sigla do leitor, conforme o acesso à raiz. Uma atribuição declarada pode orientar consulta se conservar revisão, origem e estado. O Meso encaminha para o Micro pela responsabilidade do repositório. A descoberta e a leitura dos mapas seguem a visibilidade internal ou private do repositório em que forem publicados. Um mapa legível pode apontar para um destino privado. A leitura do conteúdo desse destino depende dos direitos no próprio destino, conforme a [fronteira de circulação das referências](../seguranca-e-permissoes/dados-e-fronteiras.md#k-r04-r04-her-p04-9-fronteira-do-derivado). A classificação padrão de publicação, o destino e a organização concreta dos mapas na camada arquitetural permanecem para refinamento. [Catálogo no escopo][pe01] · [R04-DEC-002][dec002].

<a id="k-pe-01-autenticacao"></a>
<a id="k-r04-r04-dec-006"></a>

## Usar o acesso existente

**Unidade r04:R04-DEC-006, revisão R04, recorte inteiro.** O desenho reaproveita o acesso existente do usuário à conta corporativa GitHub, limitado pela operação e pelo destino. No modelo relatado para PE-01, o acesso é concedido por Sigla e por serviço. A concessão GitHub da Sigla abrange seus repositórios e a concessão AWS da mesma Sigla é independente. A impressão de que a autenticação costuma estar disponível é uma expectativa baseada no relato registrado. O ambiente efetivo ainda requer verificação. Credenciais, direito efetivo em cada serviço e permissões de escrita, execução ou circulação têm provas próprias. Procedimentos corporativos, operações concretas e outros serviços permanecem para refinamento. [Modelo relatado em PE-01](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L65) [R04-DEC-006][dec006] · [R04-PEN-006][pen006] · [Alçada e efeito por ato](../seguranca-e-permissoes/autorizacoes-e-direitos.md#k-d02-hum-06).

<a id="k-pe-01-preparacao-diaria"></a>

## Definir o ciclo de atualização

A preparação conjunta de Macro, MCPs, skills e outros recursos no primeiro uso diário permaneceu sugestão. O gatilho diário aceito para atualização das modalidades de IA se aplica no seu recorte. Mecanismo da raiz, alterações locais, carga parcial e recuperação de falhas continuam em refinamento. Exemplos de cache, atualização incremental e materialização seletiva são opções de estudo. [R04-DEC-004][dec004] · [Propostas de carga seletiva][bootstrap].

[pe01]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L55-L74
[dec002]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-002
[dec003]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-003
[dec004]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-004
[dec005]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-005
[dec006]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-006
[pen006]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REFINAMENTOS-POSTERGADOS.md#L31-L36
[bootstrap]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/02-camadas-e-workspaces.md#bootstrap
