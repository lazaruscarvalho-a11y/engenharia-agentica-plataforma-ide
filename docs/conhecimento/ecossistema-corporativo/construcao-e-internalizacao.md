# Construção externa e internalização

<a id="k-construcao-direcao"></a>

## Direção: construir externamente e integrar internamente

O objetivo declarado da fundação 0.1.0 é construir uma plataforma real e portátil em ambiente externo e integrar no banco, depois, os serviços específicos por profissionais autorizados. O Projeto está em discovery e especificação. Construção produtiva depende da especificação validada e das aprovações aplicáveis. A fundação e o harness assistido têm demonstrações de alcance próprio. [Origem da direção][direcao] · [Axioma SDD](../visao/axiomas-arquiteturais.md#k-d02-ax-04).

<a id="k-construcao-entrega-externa"></a>

## O que uma entrega externa teria de demonstrar

A direção pede capacidade funcional, além da apresentação visual. A especificação futura detalhará cada responsabilidade e suas provas. O catálogo de componentes é uma proposta de engenharia.

| Responsabilidade | Evidência proposta |
| --- | --- |
| IDE e jornadas | Workspaces, demanda, contexto de código, supervisão, estados, acessibilidade, falhas e recuperação. |
| Domínio e APIs | Requisitos, fontes, revisões, decisões, permissões e rastreabilidade recuperáveis por comportamento. |
| Persistência | Escrita, releitura, conflitos, retenção, migração e recuperação, com dados sintéticos no estágio externo. |
| Orquestração e agentes | Planos, tarefas, dependências, isolamento, concorrência, tempo, interrupção, retomada e verificação independente. |
| Conectores | Adaptação por versão de contrato, limites explícitos e simuladores. |
| Empacotamento e documentação | Instalação reproduzível, inventário de dependências, referência ao comportamento e à versão observados. |

[Responsabilidades e evidências propostas][componentes]

<a id="k-construcao-fronteira-conectores"></a>

## Separar domínio, simuladores e integrações reais

A proposta usa fronteiras de contrato para repositório, gestão de demanda, reunião, observabilidade, infraestrutura e executor. O domínio trabalha com resultados e erros documentados. Adaptadores reais e simuladores usam a versão de contrato correspondente, com diferenças e limitações registradas. A execução de um cenário contra um simulador comprova sua observação no recorte e ainda exige cotejo com o contrato e o acesso reais antes de integração. Preserve divergências, impactos sobre produto e UX e testes do ambiente devido.

É possível explorar comportamentos externos com dados sintéticos e evidência pública ou expressamente autorizada. As famílias abaixo mantêm a distinção do escopo da prova.

| Família | Exemplo de preparo externo | Dependência interna prevista |
| --- | --- | --- |
| Repositórios e CI | Contratos propostos, repositórios sintéticos e testes autorizados. | Templates, políticas, esquemas e identidades corporativas. |
| Demanda | Itens, identificadores e estados sintéticos. | APIs reais, taxonomia, permissões e transições vigentes. |
| Reuniões | Fixtures sintéticas para extrair informação com proveniência. | Consentimento, classificação, retenção, APIs e escopo legítimo. |
| Qualidade e arquitetura | Interfaces e cenários genéricos marcados como hipóteses. | Responsabilidades, contratos e gates institucionais. |
| Infraestrutura | Simulação isolada de planos e ambiente. | Contas, serviços, redes, políticas e identidades autorizadas. |
| Observabilidade e incidentes | Registros sintéticos de telemetria e incidentes. | Acesso autorizado a dados, severidade e processo aplicável. |
| Executor | Contrato e simulador, com prova isolada se disponível e autorizada. | Licença, credencial, política, acesso e capacidade comprovados. |

[Fronteiras e dependências][contratos] · [Dados e fronteiras](../seguranca-e-permissoes/dados-e-fronteiras.md).

<a id="k-construcao-gates-futuros"></a>

## Propostas de passagem de construção e internalização

| Estágio proposto | Entrada e prova | Decisão ou acesso pendente quando aplicável |
| --- | --- | --- |
| EXT-01 | Discovery e prioridade explícita fundamentam o recorte, jornadas, perfis, limites e valor. | Ambiguidade material de escopo ou prioridade. |
| EXT-02 | Requisitos, UX e restrições revisados sustentam estados, comportamento, falha, contratos e aceite. | Regra de negócio ou permissão indefinida. |
| EXT-03 | Arquitetura e qualidade aprovadas no recorte sustentam tarefas isoladas, testes, dependências e limites do plano. | Escolha material de arquitetura pendente. |
| EXT-04 | Plano autorizado permite demonstrar produto externo executável, com simuladores e provas independentes. | Falha crítica ou evidência insuficiente. |
| INT-01 | Pacote externo documentado passa por revisão corporativa de segurança, dados, licença, dependências e implantação. | Autorização e regras internas. |
| INT-02 | Contratos e acessos autorizados permitem reconciliar e testar conectores no ambiente aplicável. | Acesso ou contrato real indispensável ausente. |
| INT-03 | Integração e requisitos corporativos sustentam homologação de jornadas e falhas com rastreabilidade. | Aceite dos responsáveis competentes. |
| INT-04 | Homologação e processos aplicáveis fundamentam evidências de autorização, GMUD e janela, recuperação e aprovação final. | Confirmação explícita do engenheiro e aprovações corporativas. |

Essas passagens têm estatuto de proposta para desenvolvimento futuro. A entrevista de Discovery conserva sua regra de prontidão. Operação produtiva, mudança de infraestrutura, break-glass e implantação de hotfix permanecem fora do mandato desta migração. [Gates em sua edição de origem][gates].

<a id="k-construcao-dados-portabilidade"></a>

## Preservar isolamento e portabilidade

A demonstração externa usa dados sintéticos, com configurações, segredos e identidades reais separados do pacote distribuível. A internalização exige novo exame de acessos, políticas, dados, licenças e riscos. Os critérios propostos incluem configuração por ambiente, contratos versionados, migração, backup, observabilidade, limites de custo e recursos, falha de conector, instalação reproduzível, substituição de executor sem alterar a aprovação, e funcionamento com simulador isolado. PEN-012 mantém plataforma, distribuição, hospedagem, formato de instalação e outras escolhas de arquitetura em especificação. [Dados permitidos e portabilidade][dados].

[direcao]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/construcao-internalizacao.md#L1-L9
[componentes]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/construcao-internalizacao.md#L9-L22
[contratos]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/construcao-internalizacao.md#L24-L38
[gates]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/construcao-internalizacao.md#L40-L53
[dados]: https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/construcao-internalizacao.md#L55-L67

<a id="k-d01-d01-dec-009"></a>

## Reprodução controlada e integração real

**Unidade `d01:D01-DEC-009`, revisão r2, recorte `inteiro`.** Decisão explícita reproduzida em discovery pela declaração D01-S05/E19. A Plataforma deve contemplar as duas modalidades no escopo decidido em discovery. A reprodução controlada usa simulações ou mocks de contratos e comportamentos. A integração real depende de acesso e autorização apropriados no recurso efetivo, inclusive para acesso interno, homologação, produção e serviços de outras equipes. Os detalhamentos posteriores conservam seu estado e autoridade próprios. [Registro D01 r2](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REGISTRO.md#d01-dec-009).
