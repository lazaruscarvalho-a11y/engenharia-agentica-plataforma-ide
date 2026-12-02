# Workspaces de atividade

O Workspace guarda o estado de uma atividade, a composição escolhida e o material necessário para retomá-la. Esta página descreve seleção, direitos, papéis, ciclo e continuidade de PE-05. As referências das [camadas Micro, Meso e Macro](micro-meso-macro.md) e da [composição Git](../distribuicao-e-acesso/composicao-git.md) têm escopos próprios.

<a id="k-workspaces-contexto-r06"></a>

## Atividade, estado e localização

Na referência funcional R06, Negócios, Tech Lead e analistas técnicos usam o Workspace para refinar a atividade, composta de histórias e tasks. Ele conserva as fontes e hipóteses estudadas, os requisitos e decisões e as pendências. O estado da atividade, a revisão do código da aplicação e o status da história no portal corporativo podem evoluir separadamente. Uma feature pode participar de vários Workspaces. Cada história, task, subtask ou bug pertence a um único Workspace.

Os Workspaces ficam em `workspaces/` na raiz da área local. No Git, há um repositório de Workspaces por Sigla. O agente pergunta ao Engenheiro pela Sigla do time ou do analista executor, inclusive quando a atividade envolve aplicações de outras Siglas. Nesse repositório, a branch de cada atividade contém uma única pasta de Workspace na raiz. A hipótese histórica de um repositório por Workspace foi substituída por essa organização. A localização interna dos recursos e o layout dos dados continuam em refinamento. [Workspace R06, referência funcional](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/evidencias/WORKSPACE-R06.md#L5-L14) · [ESCOPO PE-05](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L108-L124)

<a id="k-r04-r04-dec-001"></a>

## Visibilidade do Workspace

**Unidade `r04:R04-DEC-001`, revisão R04, recorte `inteiro`.** Definição humana no escopo de Discovery, com manifestações R04-U004, R04-U006 e R04-U008. A visibilidade `internal` ou `private` aplica-se ao repositório compartilhado. O time responsável pelo repositório de Workspaces da Sigla decide, inclusive diante de divergência entre times. Branches em atividade e conteúdo arquivado acompanham o público do repositório. Uma branch organiza a atividade e não oferece segregação de leitores. Repositórios separados por visibilidade e segregação por participante ficaram como alternativas sem aceite. [R04-DEC-001 e fonte humana](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-001)

<a id="k-r04-r04-dec-022"></a>

## Consulta de fontes e histórico de outra atividade

**Unidade `r04:R04-DEC-022`, revisão R04, recorte `inteiro`.** Aplicação editorial de regra herdada de R06, P01 e P04 para P05.3. O agente consulta primeiro o material associado à atividade. Se for insuficiente, segue as pistas até as bases, índices da Sigla e repositórios pertinentes, dentro dos direitos efetivos. Persistindo uma lacuna, pede um esclarecimento objetivo à pessoa solicitante e retoma a investigação.

Uma fonte pode ser consultada sem ser associada ao Workspace. Consultar outro Workspace para recuperar histórico ou compreender uma decisão conserva os itens na atividade original, sua origem, contexto e alcance. A leitura depende dos direitos efetivos no repositório e sobre o conteúdo. No alcance de R04-DEC-022, essa consulta não cria controle adicional de leitores. O mecanismo de descoberta e recuperação desse histórico segue postergado. [R04-DEC-022](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-022) · [R06, consulta e vínculo](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/evidencias/WORKSPACE-R06.md#L16-L24)

<a id="k-r04-r04-dec-025"></a>

## Inclusão de repositório

**Unidade `r04:R04-DEC-025`, revisão R04, recorte `inteiro`.** Definição humana por aceite de R04-U015 no alcance de P05.6. Se o agente identificar um repositório mapeado e pertinente, pode sugerir sua inclusão. Apresenta repositório e Sigla, justificativa e evidência, lacuna ou tarefa atendida, branch ou commit quando conhecido, direitos ou condições faltantes, limitações restantes e qual trabalho pode prosseguir de forma independente.

O Engenheiro decide. O agente registra a decisão e efetiva a inclusão como submódulo somente quando autorizado. Uma relação observada em outro repositório não autoriza consultá-lo, vinculá-lo ou alterar seu código. A apresentação, armazenamento e inclusão concreta ainda exigem refinamento. [R04-DEC-025](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-025) · [D02-ESP-001 r1, limites da evidência](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/MOTOR-E-WORKSPACES-DE-ATIVIDADE.md#L23-L30)

<a id="k-r04-r04-dec-021"></a>

## Vínculo de Sigla

**Unidade `r04:R04-DEC-021`, revisão R04, recorte `inteiro`.** Definição humana no recorte de P05.2. O agente sugere a Sigla. O Analista autoriza o vínculo e o agente o concretiza com os direitos disponíveis, informando o resultado ou impedimento. O efeito é tornar consultáveis os índices permitidos daquela Sigla. Cada inclusão de repositório continua sujeita à decisão e aos direitos próprios.

A decisão define quem efetiva o vínculo, aspecto que a referência R06 deixava para detalhamento. Ainda serão definidos os arquivos e mecanismos para obter os índices e registrar a operação. [R04-DEC-021](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-021)

<a id="k-r04-r04-dec-020"></a>

## Aceite do refinamento e encerramento da atividade

**Unidade `r04:R04-DEC-020`, revisão R04, recorte `inteiro`.** Definição humana de P05.1 que preserva a destinação prevista em R06. O Analista responsável aprova a conclusão do refinamento no escopo, por iniciativa própria ou depois de uma pergunta do agente. A criação e associação de histórias às features vêm depois e dependem dos direitos e contratos da integração. Mudanças de status no portal corporativo também exigem permissão própria.

O time declara expressamente o término da atividade, o alcance e o destino do saldo. O agente pode reunir informações e indicar pendências antes da declaração. A opção funcional descrita em R06 é excluir a branch da atividade ou arquivar a pasta em `workspaces/` na main do repositório da Sigla. As operações futuras dependem dos direitos e mecanismos específicos. A declaração de término, o aceite do refinamento e a autorização de remoção têm atos distintos. [R04-DEC-020](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-020) · [Workspace R06, refinamento e passos seguintes](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/evidencias/WORKSPACE-R06.md#L26-L32)

<a id="k-r04-r04-dec-023"></a>

## O que recuperar na retomada

**Unidade `r04:R04-DEC-023`, revisão R04, recorte `inteiro`.** Requisito funcional aceito em R04-U015 para P05.4. O Analista e o agente devem conseguir recuperar objetivo e alcance da atividade, fontes e evidências, requisitos e decisões vigentes, hipóteses descartadas ou substituídas e os motivos, pendências, impedimentos, dependências, estado do trabalho, branches, commits, composição e próxima ação ou escolha devida. Layout, formato, método de recuperação e ensaio por agentes permanecem em refinamento. [R04-DEC-023](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-023)

<a id="k-r04-r04-dec-024"></a>

## Roteamento do conteúdo e relação física com o Meso

**Unidade `r04:R04-DEC-024`, revisão R04, recorte `inteiro`.** P05.5 reúne a [definição funcional](#k-r04-r04-dec-024-roteamento) aceita em R04-U015 e uma [escolha física postergada](#k-r04-r04-dec-024-identidade-fisica). Os dois efeitos governam a continuidade. [Registro da decisão](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-024)

<a id="k-r04-r04-dec-024-roteamento"></a>

### Roteamento e continuidade entre pessoas, máquinas e sessões

**Parcela `roteamento`.** O repositório de Workspaces organiza, indexa e roteia seu conteúdo e as relações entre Micros, Mesos, tarefas, atividades e refinamentos. Outros analistas e agentes devem conseguir aproveitar o entendimento válido sem repetir o mapeamento integral. O reaproveitamento comprova-se para a composição e revisão recuperáveis e requer revalidar mudanças relevantes. Formatos dos índices, atualização, recuperação e manutenção seguem para refinamento. [Resposta e delimitação editorial em R04](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/fontes/CADERNO-P05.md#L202-L268)

<a id="k-r04-r04-dec-024-identidade-fisica"></a>

### Identidade física Workspace/Meso

**Parcela `identidade-fisica`.** Segue postergada a escolha entre um repositório físico para ambos os papéis e repositórios distintos. A função de roteamento foi definida, e a escolha física depende de refinamento sobre responsabilidades, recuperação e públicos válidos. A decisão que identifica a raiz de instalação com o Macro não resolve esta questão. O saldo afeta a composição, o destino de armazenamento e a recuperação. A próxima decisão deve fixar o modelo sem alterar a topologia nem os papéis de autorização já estabelecidos. [Saldo P05.5](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/SALDO-P01-P09.md#p05-5) · [R04-RET-06](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/HISTORICO-E-RETIFICACOES.md#L12)
