# Integrações e ferramentas de engenharia

<a id="k-integracoes-capacidade-verificavel"></a>

## Avaliar a operação e a evidência que ela entrega

Identificar versão, modalidade, parâmetros, ambiente, direitos e revisão do objeto antes de avaliar uma operação. Conferir interpretação da saída, filtros, transformações, cobertura e condições de retorno. Uma análise concluída e vazia sustenta uma conclusão diferente de uma saída truncada ou de uma falha. Se o serviço retorna um caminho de artefato, o consumidor precisa obter autorização, abrir a versão certa e verificar a persistência exigida. Um resultado identificado somente por metadados é recuperável no alcance dos metadados. [Contrato, semântica e evidência][s3].

<a id="k-integracoes-estudos"></a>

## Alternativas registradas e condições de teste

Os estudos versionados registram alternativas candidatas conforme a pergunta e o resultado a demonstrar. A matriz proposta distingue capacidade documentada, adaptada, demonstrada, limitada, não avaliada ou incompatível no recorte. A escolha de combinação depende da tarefa, cobertura, modo de acesso, licença, direitos, operação, custo e comparação com uma referência nativa competente para a mesma tarefa, revisão, acesso e ambiente. Registre diferenças de qualidade, evidência, durabilidade, custo, latência, manutenção e segurança. [Estados candidatos de capacidade][abertura] · [Documentação visual](../experiencia-e-documentacao/documentacao-visual.md#k-visual-piloto) · [Condições de avaliação](../qualidade-e-riscos/avaliacao-e-riscos.md#k-avaliacao-condicoes-de-comparacao).

<a id="k-integracoes-codewiki-estudo"></a>

No FSoft-AI4Code/CodeWiki estudado, a CLI gera documentação por configuração e a atualização incremental tem o **componente** como unidade. Na modalidade MCP, o cliente fornece o raciocínio, o servidor oferece operações de análise e organização da documentação e a unidade incremental é o **módulo**. No estudo, resultados extensos do MCP retornam por um caminho na área temporária `.codewiki/sessions`, removida ao encerrar a sessão. Verifique se o cliente autorizado consegue abrir a saída enquanto ela existe. A comparação precisa registrar instalação, versão, modo, unidade atualizada e consumidor. A identidade da instalação no breve uso relatado em F1 continua sem confirmação. O catálogo descreve artefatos como a árvore de módulos, o registro de atualizações e os grafos conforme o modo e as opções do estudo. [Unidades incrementais e arquivos temporários][codewiki] · [Artefatos documentados][codewiki-saidas] · [Identidade e insumos do estudo visual](../experiencia-e-documentacao/documentacao-visual.md#k-visual-codewiki).

A síntese pública de Devin e ferramentas corporativas descreve contextos de uso. Para acesso e operação efetivos, verificar por serviço, ambiente, modalidade e direito, com a prova das pessoas autorizadas. A indicação de GitHub, gestão de demandas, nuvem ou observabilidade não assume acesso, integração existente ou ativação. [Derivado funcional público][devin] · [Contexto corporativo](../ecossistema-corporativo/contexto-e-restricoes.md).

<a id="k-integracoes-inspecao-por-pergunta"></a>

## Evidência de texto, símbolos e relações

| Pergunta | Alternativas estudadas e condição da evidência |
| --- | --- |
| Onde aparece um termo ou padrão? | ripgrep serve de referência textual simples. Zoekt acrescenta índice para a busca em muitos arquivos. ast-grep procura padrões sintáticos e retorna arquivo, intervalo e linguagem. A ocorrência localiza onde investigar o comportamento. |
| Onde está a definição e quem a referencia? | Serena depende de linguagem e ambiente LSP ou de IDE JetBrains configurada, com plugin e projeto indexado. SCIP é um formato de índice que exige produção e consumo compatíveis. A cobertura entre repositórios varia por linguagem. |
| Que dependências e trechos merecem investigação? | CodeGraphContext recupera relações, algumas heurísticas. Identifique backend, repositório, revisão e conclusão do trabalho volátil. GitNexus tem sobreposição com esse uso. Aider Repo Map é referência de seleção sob orçamento. Em Repomix, filtros, compressão e remoção de comentários alteram o que o agente recebe. |

As alternativas preservam a atribuição ao estudo. Confronte cada indício material com a evidência do comportamento na revisão devida e identifique o que ficou fora do índice ou do recorte. [Alternativas de inspeção e suas condições][inspecao].

<a id="k-integracoes-composicao-local-memoria"></a>

## Composição local e condições para comparar variantes

F3 propôs distribuir os registros legíveis em Git, usar SQLite com FTS5 e consultas recursivas para texto e relações, sqlite-vec para vetores, FastEmbed para um modelo candidato e lógica própria para recuperar e validar. O banco ativo ficaria local. Outra máquina poderia reconstruir os índices derivados a partir da revisão publicada a que tem acesso. Isso exige provar reconstrução, concorrência, volume, capacidade das máquinas, direitos e validade da resposta. Versão, compatibilidade, licença e desempenho do modelo precisam de prova, inclusive com português, siglas, identificadores, negações e exceções. LanceDB Embedded foi estudado como alternativa no processo da aplicação. Usá-lo junto de SQLite exigiria atribuir uma responsabilidade a cada base. [Hipótese local e condição de comparação][local].

| Necessidade que motivaria comparar outra opção | Exemplos de F3/F4 e pergunta a responder |
| --- | --- |
| Serviço compartilhado ou relações complexas | Qdrant e PostgreSQL com pgvector introduzem serviço, controle de acesso e atualização. Verifique a cobertura de filtros, inclusive com índice aproximado. Consultas SQL recursivas, NetworkX e Neo4j são alternativas de percurso. Relações continuam dependentes de origem, revisão e alcance. |
| Roteamento, expansão ou atualizações caras | LlamaIndex, Haystack, GraphRAG e LightRAG propõem formas distintas de recuperar referências, hierarquia, grafo ou conteúdo incremental. CocoIndex trata atualização incremental de índices. Avalie o ganho frente ao índice simples e as dependências semânticas a recalcular. |
| Temporalidade, rastreio ou recuperação rápida | Graphiti, Mem0 e Cognee foram estudados para histórico de relações ou memória persistente. Agrupar registros no motor exige autorização efetiva a cada consulta. Entire CLI associa sessões e checkpoints a commits. RedisVL e LiteLLM ilustram cache com escopo, retenção e rotas próprios. |

Uma resposta reaproveitada do cache pode economizar uma chamada. Reutilizar uma investigação exige recuperar proveniência, revisão, condições, acesso e efeito no novo recorte. A aptidão de cada composição depende dessa prova e da modalidade estudada. [Variantes, temporalidade e cache][variantes] · [Prova de utilidade da recuperação](../memoria-e-conhecimento/recuperacao-e-roteamento.md#k-recuperacao-pacote-contextual-candidato).

<a id="k-integracoes-controle-e-observacao"></a>

## Interfaces, controle e observação

MCP, API e CLI são interfaces propostas para operações como buscar memória, obter evidência e verificar validade. A modalidade efetiva precisa conseguir realizar a operação com os direitos, as versões e o acesso ao artefato exigidos. OpenFGA foi estudado para verificar autorização por relações quando os controles existentes forem insuficientes. Seu uso depende de identidade, vínculos e modelo coerentes. A revogação no controlador afeta o acesso sob seu controle. A revogação do acesso a cópias já clonadas depende de controles próprios no destino. OpenTelemetry e Arize Phoenix foram estudados para observação e avaliação. Traços cobrem os caminhos instrumentados, e o acesso a saídas de clientes fechados pode ser limitado. O traço e a nota do avaliador pedem confronto com uma referência para sustentar a correção. [Operação, observabilidade e autorização][operacao].

Começar pela coordenação nativa é a proposta de F4. Gas City, Magentic, CrewAI, Deep Agents, LangGraph, Temporal e Ray ilustram alternativas de planejamento, retomada ou distribuição. Um scheduler externo depende de deficiência mensurável na modalidade e de um responsável claro pelo estado, cancelamento e efeitos em caso de falha. Aninhamento, concorrência e controle precisam de prova por cliente, modalidade e configuração. [Coordenação no estudo][coordenacao] · [Alternativas no dono de orquestração](../agentes-e-fluxos/orquestracao-e-delegacao.md#k-s3-a08-021-alternativas-de-orquestracao).

[s3]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/04-integracoes-e-harness.md#contrato
[codewiki]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/04-integracoes-e-harness.md#a04-014
[codewiki-saidas]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/04-integracoes-e-harness.md#a04-015
[devin]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/evidencias/DEVIN-FERRAMENTAS.md
[abertura]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/10-ferramentas-e-composicoes.md#L5-L9
[inspecao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/10-ferramentas-e-composicoes.md#L11-L19
[local]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/10-ferramentas-e-composicoes.md#L21-L30
[variantes]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/10-ferramentas-e-composicoes.md#L32-L39
[operacao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/10-ferramentas-e-composicoes.md#L42-L50
[coordenacao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/10-ferramentas-e-composicoes.md#L52-L54
