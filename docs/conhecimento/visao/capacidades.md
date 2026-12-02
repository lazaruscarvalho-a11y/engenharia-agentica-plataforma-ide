# Catálogo de capacidades e maturidade

<a id="k-leitura-de-maturidade"></a>

A edição 0.1.0, de 30/10/2026, consolida intenções e comportamentos desejados a partir de SRC-001 e SRC-002, com recuperação parcial da conversa de origem. Cada capacidade conserva seu ID e revisão. O catálogo dá a cobertura da visão maior. Priorização, recorte de MVP e requisitos detalhados têm decisões próprias. [Como ler o catálogo de origem](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L3-L11) · [Escopo da primeira entrega](escopo-e-primeira-entrega.md).

| Estado | Evidência requerida |
| --- | --- |
| Documentado | Comportamento desejado ou intenção registrados com fonte. |
| Refinado | Critérios, estados e exceções especificados e revisados no recorte indicado. |
| Aprovado | Decisão humana explícita vinculada à revisão e ao alcance. |
| Implementado | Componente executável identificável. |
| Verificado | Teste executado com resultado e evidência na versão indicada. |
| Integrado internamente | Adaptador real validado no ambiente corporativo pela autoridade competente. |

Nesta edição da visão, nenhuma CAP está marcada como implementada, verificada ou integrada. Um ensaio do harness, um teste com simulador, uma demonstração visual, um arquivo de configuração ou um PR aberto comprova a propriedade que foi de fato observada. Os estados empregados na auditoria da fundação se referem aos entregáveis e provas daquela missão. O piloto C1 mantém seu aceite próprio. [Alcance e critério de atualização](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L46-L52) · [Fundação e IDE](visao-e-objetivos.md#k-estagio-e-alcance-da-fundacao).

As dependências PEN abreviadas neste catálogo seguem a edição 0.1.0 do [registro de pendências da fundação](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/registro-conhecimento.md#L67-L85).

<a id="k-fundacao-cap-001"></a>

## CAP-001 · Workspaces com múltiplos repositórios e escopo autorizado

**Identidade `fundacao:CAP-001` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-001/002. Dependências indicadas: PEN-001, PEN-002. [Origem CAP-001](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L15).

Verificação a especificar: definir criação, seleção, remoção, permissões, identidade e estados vazios; demonstrar jornada com repositórios sintéticos.

<a id="k-fundacao-cap-002"></a>

## CAP-002 · Análise e indexação de linguagens, frameworks, estruturas, dependências e propósito

**Identidade `fundacao:CAP-002` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-002. Dependências indicadas: CAP-001; dados permitidos. [Origem CAP-002](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L16).

Verificação a especificar: explicitar cobertura e revisão-base, localizar evidência de cada inferência e detectar índice obsoleto.

<a id="k-fundacao-cap-003"></a>

## CAP-003 · Contexto recuperável e roteamento por assunto, incluindo `AGENTS.md`

**Identidade `fundacao:CAP-003` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-002. Dependências indicadas: CAP-002/008. [Origem CAP-003](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L17).

Verificação a especificar: definir contexto mínimo suficiente, prioridades, conflitos e limites; recuperar fontes corretas sem depender do histórico do chat.

<a id="k-fundacao-cap-004"></a>

## CAP-004 · Ingestão autorizada de reuniões, gravações, transcrições e anotações

**Identidade `fundacao:CAP-004` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002 e OBJ-001/002. A origem indica o adaptador Teams e duas pendências da fundação: [`fundacao:PEN-008`, dados e acessos por ambiente e conector](../ecossistema-corporativo/contexto-e-restricoes.md#k-fundacao-pen-008) e [`fundacao:PEN-009`, autorização, retenção e interpretação de reuniões e transcrições](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/registro-conhecimento.md#L79). [Origem CAP-004](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L18).

A verificação por especificar deve explicitar finalidade, consentimento, classificação, retenção, critérios de interpretação, qualidade e atribuição. Use fontes sintéticas com proveniência. Dados reais exigem autorização própria. Na revisão de D01, [`D01-PEN-009`](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-01/REVISAO.md#L27) trata da continuidade em nova sessão e da distribuição das Fontes e Instruções nativas.

<a id="k-fundacao-cap-005"></a>

## CAP-005 · Descoberta de requisitos, decisões, contradições, dúvidas e pendências

**Identidade `fundacao:CAP-005` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-002/004. Dependências indicadas: CAP-003/004/008. [Origem CAP-005](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L19).

Verificação a especificar: distinguir fala, hipótese e decisão; evitar promoção de brainstorm; comparar extração com fontes e revisão independente.

<a id="k-fundacao-cap-006"></a>

## CAP-006 · Correlação da demanda com arquitetura, APIs, serviços, AWS e equipes

**Identidade `fundacao:CAP-006` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-002/006. Dependências indicadas: CAP-002/005; PEN-003/008. [Origem CAP-006](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L20).

Verificação a especificar: definir mapa de impacto com evidências, confiança, lacunas e revisão; testar relações falsas e dependências ausentes.

<a id="k-fundacao-cap-007"></a>

## CAP-007 · Refinamento e especificação de requisitos de negócio, funcionais e não funcionais

**Identidade `fundacao:CAP-007` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-004. Dependências indicadas: Método de sete etapas; CAP-005. [Origem CAP-007](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L21).

Verificação a especificar: cobrir regra, estado, exceção, dependência, fonte e critério de aceite; revisar ambiguidades e impactos.

<a id="k-fundacao-cap-008"></a>

## CAP-008 · Gestão de conhecimento, IDs, estados, proveniência, decisões e histórico

**Identidade `fundacao:CAP-008` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado para a IDE. Fonte e objetivos: SRC-001/002; OBJ-002/004. Dependências indicadas: Modelo do domínio; políticas aprovadas. [Origem CAP-008](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L22).

Verificação a especificar: especificar transições e autoria; preservar revisões e resolver divergências; não equiparar piloto C1 à capacidade final.

<a id="k-fundacao-cap-009"></a>

## CAP-009 · Planejamento de implementação, testes e validações com dependências e oráculos

**Identidade `fundacao:CAP-009` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-003/004. Dependências indicadas: CAP-007/008. [Origem CAP-009](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L23).

Verificação a especificar: mapear requisito→tarefa→teste e definir limite de tentativas, saída e escalonamento.

<a id="k-fundacao-cap-010"></a>

## CAP-010 · Orquestração de agentes/subagentes com paralelismo útil e isolamento

**Identidade `fundacao:CAP-010` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-003. Dependências indicadas: CAP-003/009/013. [Origem CAP-010](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L24).

Verificação a especificar: especificar tarefa, arquivos, contexto, permissões, dependências, cancelamento e integração; testar colisões e recuperação.

<a id="k-fundacao-cap-011"></a>

## CAP-011 · Devin CLI como executor especializado, sob coordenação da plataforma

**Identidade `fundacao:CAP-011` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado; viabilidade não demonstrada. Fonte e objetivos: SRC-001/002; OBJ-003. Dependências indicadas: [fundacao:PEN-010, disponibilidade e adequação de Devin CLI](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/registro-conhecimento.md#L80) e CAP-010/019. [Origem CAP-011](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L25).

Verificação a especificar: confirmar contrato e disponibilidade e testar sucesso, erro, timeout, resultado incerto e troca por simulador. A preparação da interface abstrata e dos simuladores propostos pode continuar enquanto essa verificação estiver em aberto. Os avisos, estados e evidências de UX seguem a questão própria [D01-PEN-010](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-01/REVISAO.md#L28).

<a id="k-fundacao-cap-012"></a>

## CAP-012 · Implementação de código em mudanças isoladas, revisão e integração com GitHub/CI/CD

**Identidade `fundacao:CAP-012` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-003/004. Dependências indicadas: CAP-009/010/015. [Origem CAP-012](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L26).

Verificação a especificar: definir branches, PRs, status e limites por ambiente; conferir diff e revisão-base sem promover para produção.

<a id="k-fundacao-cap-013"></a>

## CAP-013 · Supervisão humana com visibilidade, aprovação, redirecionamento e interrupção

**Identidade `fundacao:CAP-013` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-003. Dependências indicadas: PEN-002; CAP-010/014. [Origem CAP-013](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L27).

Verificação a especificar: definir autoridade, escopo e expiração de aprovação; distinguir cancelamento solicitado e confirmado; testar permissões.

<a id="k-fundacao-cap-014"></a>

## CAP-014 · Experiência visual da IDE, navegação, componentes, estados e acessibilidade

**Identidade `fundacao:CAP-014` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado; layout em aberto. Fonte e objetivos: SRC-001/002; OBJ-001/003. Dependências indicadas: PEN-001/002/011. [Origem CAP-014](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L28).

Verificação a especificar: refinar jornadas e protótipos, incluindo erro, conflito, ausência de dados e recuperação; validar compreensão do usuário.

<a id="k-fundacao-cap-015"></a>

## CAP-015 · Qualidade, revisão e testes independentes, regressões e efeitos colaterais

**Identidade `fundacao:CAP-015` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-004. Dependências indicadas: CAP-007/009/012. [Origem CAP-015](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L29).

Verificação a especificar: definir independência, cobertura, ambientes e oráculos; registrar falha e não executado sem falso sucesso.

<a id="k-fundacao-cap-016"></a>

## CAP-016 · Rastreabilidade integral necessidade→decisão→requisito→mudança→teste→evidência

**Identidade `fundacao:CAP-016` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-002/004. Dependências indicadas: CAP-008/012/015. [Origem CAP-016](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L30).

Verificação a especificar: consultar cadeia em ambas as direções e detectar elos ausentes ou revisão incompatível.

<a id="k-fundacao-cap-017"></a>

## CAP-017 · Diagnóstico de incidentes correlacionando ServiceNow, Datadog, AWS e repositórios

**Identidade `fundacao:CAP-017` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado; integrações reais ausentes. Fonte e objetivos: SRC-001/002; OBJ-006. Dependências indicadas: PEN-007/008; CAP-006/019. [Origem CAP-017](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L31).

Verificação a especificar: separar sintoma, hipótese e causa comprovada; testar dados incompletos, cronologia e acesso somente leitura.

<a id="k-fundacao-cap-018"></a>

## CAP-018 · Preparação de correção/hotfix com testes e autorização produtiva explícita

**Identidade `fundacao:CAP-018` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado; produção não autorizada. Fonte e objetivos: SRC-001/002; OBJ-006. Dependências indicadas: CAP-013/015/017; PEN-007. [Origem CAP-018](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L32).

Verificação a especificar: especificar plano, evidência, rollback, GMUD, janela e aprovação; bloquear execução sem condições corporativas.

<a id="k-fundacao-cap-019"></a>

## CAP-019 · Conectores desacoplados e substituíveis por simuladores

**Identidade `fundacao:CAP-019` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado. Fonte e objetivos: SRC-001/002; OBJ-005. Dependências indicadas: PEN-005/006/008 e [fundacao:PEN-010, viabilidade do executor](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/registro-conhecimento.md#L80). [Origem CAP-019](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L33).

Verificação a especificar: definir portas, schemas, erros, identidade, idempotência e versionamento; rodar testes de contrato por adaptador.

<a id="k-fundacao-cap-020"></a>

## CAP-020 · Plataforma externa real, portátil, empacotada e pronta para internalização progressiva

**Identidade `fundacao:CAP-020` · revisão de origem 0.1.0 · recorte inteiro.** Maturidade na edição de origem: Documentado; produto final não iniciado. Fonte e objetivos: SRC-001/002; OBJ-005. Dependências indicadas: Requisitos/arquitetura aprovados; CAP-001..019. [Origem CAP-020](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L34).

Verificação a especificar: validar frontend/backend/persistência/motor/agentes/conectores com jornada completa; depois homologar internamente.

<a id="k-cobertura-de-jornadas"></a>

## Cobertura de jornadas

| Jornada da visão | Capacidades principais | Áreas de especificação |
|---|---|---|
| JOR-001 — Workspace e compreensão técnica | CAP-001/002/003/006 | Descoberta técnica, arquitetura, contexto e UX |
| JOR-002 — Reunião/história para demanda compreendida | CAP-004/005/007/008/016/019 | Negócio, requisitos, fontes, conectores e dados |
| JOR-003 — Requisito para execução supervisionada | CAP-009/010/011/012/015/016 | Plano, execução, testes e integração |
| JOR-004 — Supervisão visual | CAP-013/014/016 | UX, permissões, estados e evidências |
| JOR-005 — Incidente/hotfix | CAP-006/017/018/019 | Operação, segurança, qualidade e internalização |

Essas relações organizam cobertura. BAN-001 a BAN-018 oferecem insumo para investigar contratos e restrições, com identificação do que foi relatado e do que puder ser verificado. A obrigação de integrar cada sistema e sua prioridade devem ser decididas no escopo competente. [Cobertura e limites](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L36-L46).

Para mudar um estado, registre a revisão, o escopo, a autoridade e o ato de aprovação quando devidos. Identifique o artefato executável e a versão da implementação, e, para teste, o método, ambiente, dados, oráculo, resultado e evidência. Integração interna exige autorização e prova no ambiente correspondente. Mantenha o histórico se mudar escopo ou dividir a capacidade. [Evolução do catálogo](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/capacidades.md#L48-L52).
