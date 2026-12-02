# Contexto e restrições do ecossistema corporativo

Os relatos abaixo orientam perguntas do Discovery. A revisão documental 0.1.0 da fundação, de 30/10/2026, trabalha com fontes reproduzidas ou curadas e registra ausência de validação institucional. Nenhum dos sistemas, repositórios empresariais, procedimentos ou direitos atuais foi verificado por esta migração. Cada BAN mantém o identificador, o estado de relato contextual e o escopo original. A fronteira de onde e para quem um dado pode circular está em [Dados e fronteiras](../seguranca-e-permissoes/dados-e-fronteiras.md).

[Proveniência e estatuto do relato](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/ecossistema-atual.md#L1-L7)

<a id="k-fundacao-ban-001"></a>

## Organização e demanda

Os registros BAN desta tabela têm revisão documental 0.1.0 e alcance inteiro na síntese de origem do ambiente relatado. As perguntas de confirmação não são procedimentos correntes.

| Identidade | Relato recuperável | Limite |
| --- | --- | --- |
| fundacao:BAN-001 | A organização descrita agrupa squads em níveis sucessivos de coordenação, gerência, superintendência e diretoria, até a liderança executiva. | Escopo no relato. O organograma oficial e a aplicação a outras unidades não foram confirmados. |
| <a id="k-fundacao-ban-002"></a> fundacao:BAN-002 | Analistas, lideranças técnicas, responsáveis de produto, especialistas e desenvolvedores participam das demandas. | Atribuição formal por artefato, decisão e aprovação continua a apurar. |
| <a id="k-fundacao-ban-003"></a> fundacao:BAN-003 | A demanda envolve esclarecimentos, alinhamento entre equipes, impedimentos e planejamento. | Os tempos, cerimônias e condições de entrada e saída variam ou ainda precisam ser confirmados. |
| <a id="k-fundacao-ban-004"></a> fundacao:BAN-004 | O relato cita ServiceNow ou o portal corporativo correspondente para acompanhar features, histórias, bugs e tarefas. | Tipos, campos, estados e contratos técnicos continuam a confirmar. |
| <a id="k-fundacao-ban-005"></a> fundacao:BAN-005 | Reuniões em Teams e a possibilidade de gravação ou transcrição apareceram no contexto de Discovery. | Não há presunção de gravação, direito de acesso, retenção ou API. |

[Organização e demanda, BAN-001 a BAN-005](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/ecossistema-atual.md#L9-L19)

<a id="k-fundacao-ban-006"></a>

## Repositórios e preparação das aplicações

| Identidade | Relato recuperável | Limite |
| --- | --- | --- |
| fundacao:BAN-006 | GitHub foi citado como hospedagem de repositórios. | Organização, permissões e integrações empresariais precisam de prova própria. |
| <a id="k-fundacao-ban-007"></a> fundacao:BAN-007 | No relato, a criação de repositórios é solicitada por issue em um repositório de provisionamento e realizada por automação. | Modelo da solicitação, aprovadores e validação não foram recuperados. |
| <a id="k-fundacao-ban-008"></a> fundacao:BAN-008 | O relato descreve parâmetros declarativos de tecnologias, infraestrutura, contas e equipes em modelos de aplicação. | A estrutura corporativa, obrigatoriedade e política de alteração continuam desconhecidas. |
| <a id="k-fundacao-ban-009"></a> fundacao:BAN-009 | Terraform aparece no contexto de infraestrutura. | Não há confirmação de módulos, runners, estado ou políticas. |
| <a id="k-fundacao-ban-010"></a> fundacao:BAN-010 | O relato associa o cadastro da aplicação no Defect Dojo à identificação por Sigla app e a uma etapa de aprovação arquitetural. | Fluxos, taxonomia, autoridade e integração permanecem sem confirmação. Conserve o termo de origem somente no seu âmbito documentado. |
| <a id="k-fundacao-ban-011"></a> fundacao:BAN-011 | Há referências a outras ferramentas corporativas de qualidade, apoio e testes. | Nomes ou detalhes omitidos na fonte não são reconstruídos. Responsabilidades e relações permanecem pouco conhecidas. |

[Preparação de aplicações, BAN-006 a BAN-011](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/ecossistema-atual.md#L21-L32)

<a id="k-fundacao-ban-012"></a>

## Qualidade, promoção e produção

| Identidade | Relato recuperável | Limite |
| --- | --- | --- |
| fundacao:BAN-012 | O relato situa a contribuição em branch de trabalho, seguida de automação GitHub Actions, PR e verificações/aprovações em develop, promoção por release para HOM e, após as condições correspondentes, promoção em main para PROD. | O relato não é configuração de pipeline nem regra que se possa aplicar a toda aplicação. Commit, PR e branch não comprovam implantação. |
| <a id="k-fundacao-ban-013"></a> fundacao:BAN-013 | A promoção produtiva relatada se relaciona com histórias no ServiceNow e GMUD, com aprovações e uma janela prevista. | Autoridades, condições, comprovação e exceções exigem fonte ou observação autorizada. |
| <a id="k-fundacao-ban-014"></a> fundacao:BAN-014 | Ocorrências de incidentes e correções emergenciais têm um fluxo relatado. | As conexões entre registros, mudanças de código e implantação continuam a verificar. O relato não habilita hotfix ou produção. |
| <a id="k-fundacao-ban-015"></a> fundacao:BAN-015 | Sonar foi citado como uma das verificações de qualidade e análise estática. | Nome de ferramenta ou integração não demonstra cobertura, execução, aprovação de critério ou política de exceção. |

[Desenvolvimento e promoção, BAN-012 a BAN-015](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/ecossistema-atual.md#L34-L46) · [R04, evidência por ambiente em P03.14](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#L1002-L1014)

<a id="k-contexto-ci-cd-d01"></a>

Em D01, o usuário relatou que naquele momento e ambiente não tinha autonomia para criar novas pipelines corporativas no GitHub Actions. A competência vigente exige confirmação no contexto da ação. A validação pela própria IDE era recomendação arquitetural. A verificação local cobre o percurso observado e bloquear pushes por outros percursos exige controle demonstrado no servidor. [D01-CTX-001 r2, redação de circulação em B01](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-01/REGISTRO.md#d01-ctx-001).

O fluxo relatado em D01 variava por repositório. A fonte detalha a sequência de aprovações, a pausa programada e a janela de GMUD, além do vínculo relatado entre hotfix e bug ou incidente. Um ensaio sintético serve para examinar o comportamento simulado. Uma conclusão sobre implantação exige evidência da revisão efetivamente implantada e do ambiente. Cada operação produtiva depende de autorização específica. [D01-CTX-002 r2, redação de circulação em B01](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-01/REGISTRO.md#d01-ctx-002) · [D01-DEC-008 r2, código e implantação](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-01/REGISTRO.md#d01-dec-008).

<a id="k-fundacao-ban-016"></a>

## Ambiente, acesso e operação

| Identidade | Relato recuperável | Limite |
| --- | --- | --- |
| fundacao:BAN-016 | O relato menciona AWS e ambientes DEV, HOM e PROD, com escopo por aplicação ainda a verificar. | Aplicações, contas, redes, serviços e limites precisam de confirmação no objeto concreto. |
| <a id="k-fundacao-ban-017"></a> fundacao:BAN-017 | O relato menciona controles de acesso produtivo e break-glass como condição excepcional de operação. | A condição do profissional, da aplicação, do ambiente e da operação deve ser demonstrada. O relato não habilita usar acesso produtivo ou excepcional. |
| <a id="k-fundacao-ban-018"></a> fundacao:BAN-018 | Datadog aparece como a referência principal de observabilidade no relato. | Monitores, logs, dados, retenção e vínculos com outros sistemas precisam de prova na revisão e no ambiente em questão. |

O acesso GitHub, de nuvem ou de outro serviço tem escopo efetivo próprio. A opção R04 de usar a conta corporativa GitHub existente não comprova autenticação presente, direito em outro serviço nem possibilidade de operar um ambiente. Uma implantação específica precisa de evidência da aplicação, revisão, ambiente e ato. O interesse em correlacionar demandas, código, infraestrutura e observabilidade descreve objetivo de Discovery. Uma correlação real ainda depende de contratos, acesso e validação.

[Ambientes e limites, BAN-016 a BAN-018](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/ecossistema-atual.md#L48-L56) · [Acesso específico em R04-DEC-006](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/0254a33357c16f5843c248d369b72d93267c2e7c/docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/REGISTRO-DECISOES.md#r04-dec-006) · [Visibilidades e alcance do relato](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/ESCOPO.md#L63-L74)

<a id="k-s3-referencia-funcional-corporativa"></a>

## O que a referência funcional permite estudar

O derivado público da referência sobre Devin e ferramentas corporativas preserva uma experiência específica do ambiente. Ele situa perguntas sobre trabalho e mudanças, configuração, conteúdo, Git, nuvem e observabilidade. Skill, interface que expõe uma capacidade e autoridade para executar têm funções diferentes. Uma pessoa autorizada precisaria comprovar, por operação, modalidade, ambiente e revisão, a disponibilidade efetiva de integração e de credenciais. A relação de ferramentas referida continua subsídio de investigação para PE-02, PE-06 e PE-07, sem aprovação integral como catálogo.

O original operacional permanece no seu canal habilitado. Este recorte usa somente o derivado autorizado e conserva como lacuna qualquer conclusão que dependa de procedimento, detalhe ou prova exclusiva da origem.

[Derivado funcional permitido](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/evidencias/DEVIN-FERRAMENTAS.md#L1-L9) · [Preparação e responsabilidades por modalidade](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/01-discovery/discovery-02/primeira-entrega/merge-documental/temas/04-integracoes-e-harness.md#entrada)

<a id="k-fundacao-pen-003"></a>

## Perguntas que exigem confirmação no contexto corporativo

Cada PEN desta tabela mantém revisão documental 0.1.0 da origem e recorte inteiro da pergunta contextual. Metadados ou exemplos internos só entram se o profissional competente conceder o uso específico.

| Identidade | Próxima confirmação pertinente |
| --- | --- |
| fundacao:PEN-003 | Identificar variações do processo por equipe e aplicação por meio de uma descrição autorizada e situada. |
| <a id="k-fundacao-pen-004"></a> fundacao:PEN-004 | Determinar responsabilidades e relações das ferramentas de apoio mediante documentação autorizada ou explicação do responsável. |
| <a id="k-fundacao-pen-005"></a> fundacao:PEN-005 | Confirmar tipos, estados, campos, IDs, schemas e APIs de ServiceNow/portal corporativo de demandas. Um cenário sintético serve para a especificação. A afirmação de que o contrato real funciona exige documentação ou evidência corporativa sanitizada e autorizada no recorte da operação. |
| <a id="k-fundacao-pen-006"></a> fundacao:PEN-006 | Confirmar os contratos de provisionamento por issue, os parâmetros do arquivo de configuração e os cadastros de sigla da aplicação e de Defect Dojo. Conferir modelos e esquemas sanitizados e aprovados no recorte. |
| <a id="k-fundacao-pen-007"></a> fundacao:PEN-007 | Confirmar responsáveis, aprovações, janelas e exceções de GMUD, hotfix, produção, rollback e break-glass por fonte vigente e autorizada. O desenho futuro de recuperação não concede acesso ou permissão produtiva. |
| <a id="k-fundacao-pen-008"></a> fundacao:PEN-008 | Verificar quais dados e atos cada futuro adaptador poderá usar com os direitos e a classificação aplicáveis ao ambiente. |

Ao atualizar, registre fonte, revisão, data e alcance organizacional. Uma correção institucional exige evidência competente; versões divergentes preservam antecedente, limites e a pendência necessária. A ausência dessa confirmação restringe alegações de fidelidade corporativa e ativação de integrações. O trabalho conceitual pode seguir com dados sintéticos e contratos explicitamente candidatos.

[Pendências e atualização da fundação](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/ecossistema-atual.md#L58-L73) · [PEN-007 e condições de operação](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/fundacao/registro-conhecimento.md#L73-L81) · [D02, maturidade e limites](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/8bbd93151640865995fa8a8dfe3d2d5db15da6ec/docs/01-discovery/discovery-02/REGISTRO.md#hum-11)
