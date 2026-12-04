# Manutenção da base

Este documento é o dono do procedimento editorial de manutenção da base temática. A orientação das sessões e a interpretação de autoridade ficam em [Trabalho e autoridade](trabalho-e-autoridade.md); o estado e a agenda têm entradas próprias. A organização conserva as edições, os direitos e os atos das origens. Os complementos de procedimento desta integração são propostas editoriais para adoção autorizada, sem vigência normativa PGC/CT ou alteração automática do produto.

## Famílias de identificação

| Namespace | Autoridade ou origem | Escopo |
| --- | --- | --- |
| d02 | Discovery 02, registro, retificações e axiomas de sua edição | HUM, D02-PEN, D02-RET e AX |
| fundacao | documentos publicados da fundação, em sua edição | OBJ, CAP, BAN e PEN na origem correspondente |
| pgc | família candidata de governança e controles | PGC, CT e atos da sua própria família identificados na origem |
| r04 | Refinamento R04 e seus registros de decisões/pendências | R04-DEC, R04-PEN, R04-RET e R04-HER |

A curadoria de EA-REEST atribui essas famílias à composição local no recorte dos documentos presentes. A mesma identidade mantém sua revisão e seu qualificador de origem. O índice cobre as seções que declaram a unidade inteira e sua revisão. As demais identidades continuam localizáveis pelos donos e pela referência imutável pertinente.

## Editar e revalidar

Confirme o commit e as [instruções operacionais](../../AGENTS.md) da edição em uso. Verifique quais instruções incidem no cliente, na tarefa e no caminho. Escolha o dono pelo assunto ou pela identidade, recupere as parcelas e consulte fontes e direitos relacionados. Registre os consumidores cujo sentido, autoridade ou caminho depende da edição, inclusive aqueles fora do diff. Revalide as projeções afetadas junto do conteúdo alterado no mesmo ciclo. Para fontes ativas, respeite a configuração, os direitos e a prova de incidência da revisão consumida.

[Instruções históricas em B01](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/AGENTS.md) · [Manifesto da integração B01](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/fb00d89b5a0ee06034db5c3a7d01ac51bd56198e/docs/continuidade/MANIFESTO.json) · [Índice deste recorte](../conhecimento/indice-ids.tsv)

### Família `d01`

O namespace `d01` identifica os registros D01 r2 reproduzidos no [Registro D01 r2](https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/blob/e37af725a162c577cfa9ffde286d0fcf69294429/docs/01-discovery/discovery-01/REGISTRO.md), com a grafia publicada `D01-DEC-001`, `D01-DEC-003`, `D01-DEC-005`, `D01-DEC-007`, `D01-DEC-009`, `D01-DEC-010`, `D01-DEC-011` a `D01-DEC-017`, `D01-REL-005`, `D01-REL-006`, `D01-REL-007`, `D01-REL-008` e `D01-RST-002` neste recorte. A curadoria de EA-REEST registra a atribuição editorial durante a migração documental autorizada pelos atos AT-06 a AT-08. A natureza, a autoridade, a revisão e o alcance de discovery permanecem conforme a fonte de cada registro.

<a id="k-manutencao-invariantes"></a>

## Invariantes de manutenção

- **Dono e parcela:** dê à regra substantiva um dono temático. Outros arquivos oferecem projeção ou remissão identificada, conservando o alcance; operação do projeto e conhecimento da futura IDE mantêm fronteiras distintas.
- **Identidade:** preserve namespace, ID, revisão, recorte e âncora. Não reutilize um ID para objeto diferente. Desdobramento ou consolidação mantém linhagem, destinos e parcelas recuperáveis nos dois sentidos. Um índice parcial não é inventário universal do conteúdo.
- **Significado:** conserve afirmação, negativa, condição, exceção, autoridade, origem, maturidade e dependências. Uma mudança de sentido não é tornada editorial por trocar o título da tarefa.
- **Origem e tempo:** referências fixadas continuam apontando à edição que provam. Manifestos, recibos, snapshots e relatórios históricos não são regenerados para parecer que sempre descreveram os bytes novos. Use sucessor identificado para estado ou procedimento corrente.
- **Retenção e direito:** preserve B01, D02, a cadeia de recuperação e as ocorrências históricas protegidas de `README.md`, `ESTADO-ATUAL.md` e `docs/fundacao/axiomas-arquiteturais.md` em suas revisões. A retirada autorizada de uma cópia de entrada não exclui a origem nem autoriza reescrever história. Prova e dados restritos ficam em canal próprio; publicidade do destino não amplia circulação.
- **Consumidores:** inclua os leitores fora do diff: índice, pendências, origens, projeções ChatGPT, entradas externas, links pinados, instruções por caminho e ferramentas incidentes. Disponibilidade de uma referência e recuperação legítima pelo destinatário são propriedades distintas.

A [rota de origens](../historico/origens.md) fornece os pins públicos pertinentes. Custódia suficiente não exige novas tags, branches de arquivo, hooks ou regras de proteção por preferência metodológica. Se uma rota ficar insuficiente, prepare a menor alternativa capaz de conservar a recuperação, com a autoridade necessária, antes de descontinuar a anterior.

<a id="k-manutencao-classes"></a>

## Classes de alteração e evidência de saída

A tabela é um procedimento editorial proposto, aplicado no escopo autorizado; não é um gate novo para conversar ou ler. Toda instância identifica tarefa, base imutável, dono, parcelas, paths de escrita, consumidores, direitos e resultado esperado.

| Classe | Entrada e base | Escrita e autoridade | Verificações e consumidor |
| --- | --- | --- | --- |
| Correção de forma/remissão sem mudança de sentido | Texto e links da revisão em uso; contraprova do defeito. | Dono e remissões incidentes, no escopo editorial autorizado; preservar texto probatório. | Equivalência semântica, path/caixa/âncora e navegação de ida/volta; consumidores do link. |
| Esclarecimento ou correção factual | Fonte competente e trecho incorreto; distinguir erro de registro de decisão de mérito. | Dono da afirmação e projeções dependentes; correção sustentada, sem inventar aceite ou fato novo. | Prova recuperável, estatuto anterior/sucessor e impacto nos leitores. |
| Detalhe, hipótese ou nova proposta | Definições preservadas, pergunta residual, alternativas e evidências. | Parcela qualificada no dono; novo arquivo só se o dono existente não comportar a função. | Não promover hipótese; não alterar decisão por inferência; atualizar saldo e relações realmente afetados. |
| Decisão ou alteração de requisito | Ato competente, revisão e condições; objeto preparado e consumidores identificados. | Revisão/retificação na parcela decidida; não ampliar o ato a propostas vizinhas. | Vínculo ao ato; coerência com consumidores; pendência encerrada apenas no escopo respondido. |
| Novo arquivo, divisão ou consolidação | Necessidade de dono/função e mapa das parcelas antes/depois. | Caminhos e IDs dentro do mandato; reserva de identidade sem colisão. | Cobertura da união das parcelas, relações/qualificadores, índice, origens, rotas e ausência de canônicas concorrentes. |
| Renomeação ou movimento | Path/caixa/modo, leitores, referências, instruções incidentes e prova anterior. | Ato que abranja o movimento; origem recuperável; interface anterior preservada quando necessária. | Todos os consumidores materiais no destino, inclusive descoberta de instruções; links e seletores pinados conservados na origem. |
| Retirada de cópia ativa | Sucessor suficiente, retenção, destinatários e recuperação comprováveis. | Somente cópia e alcance autorizados; não excluir original, branch ou história por consequência. | Recuperação antes/depois, natureza histórica visível, remissões e ausência de perda de autoridade. |
| Atualização de projeção ou configuração | Dono e edição da regra; inventário e base do destino; mapa das diferenças. | Texto/arquivos concretos aprovados para aquela superfície; edição Git não autoriza aplicação nativa. | Conteúdo, disponibilidade e leitura no destino; recibos distintos e consumidores afetados. |

<a id="k-manutencao-verificacao"></a>

## Preparar, verificar e entregar uma edição

1. **Fixar o objeto.** Recupere a base por commit; identifique a afirmação, o dono, a motivação e a classe acima. Confira autorização já concedida e direitos de leitura, escrita, retenção e circulação. Prepare alternativas de mérito antes de solicitar a decisão que realmente faltar.
2. **Mapear impacto.** Procure IDs, âncoras, links e nomes por caminho; examine também dependência de sentido, regra, interface e público. Uma busca textual é auxílio e não demonstra cobertura semântica. Registre consumidores e parcelas a preservar.
3. **Preparar a mudança.** Mantenha diff legível no escopo de escrita; preserve pins históricos; use revisão/sucessão para estado corrente. Atualize o dono e revalide as projeções necessárias no mesmo ciclo lógico. Não copie todo o acervo para compensar uma rota ruim.
4. **Conferir conteúdo e rotas.** Compare antes/depois, negativas, condições, exceções, estatutos e autoridade; valide path/caixa, âncoras, relações, IDs e índice quando afetados. Faça ida do leitor ao dono/origem e volta ao consumidor. Escolha cenários de erro a partir do risco da mudança. Um hash prova identidade, não equivalência de significado.
5. **Conferir direitos e fronteiras.** O diff só contém paths e objetos autorizados; nenhuma credencial, dado pessoal restrito, transcrição reservada ou conteúdo sem direito de circulação é introduzido. Não abra uma fonte de leitura limitada para preencher inventário ou hash. O manifesto do canal determina o que pode ser incluído.
6. **Preparar o ato.** Identifique edição, destino, método, pré-condição de concorrência, autorização e recuperação. Revisão ou autorização faltante recai apenas sobre o efeito dependente. A minuta continua minuta enquanto esse ato não ocorrer.
7. **Após publicação autorizada.** Recupere a edição efetivamente publicada; compare os objetos e os consumidores afetados; registre resultado, revisão, limitações e próxima ação. Publicação Git, aplicação nativa e teste de compreensão têm provas próprias. A atualização de um índice não demonstra que o assunto foi resolvido.

Use três camadas de proteção com nomes corretos: **orientação textual** é o que o documento exige; **verificação executada** é o exame registrado por agente/revisor; **mecanismo instalado** é proteção técnica demonstrada no ambiente. Não chame a primeira de enforcement. Para esta manutenção, conferência focada de links, IDs, remissões e fronteiras é proporcional. Uma futura CI/hook só deve ser proposta quando houver propriedade verificável, incidência recorrente, custo justificável, dono e autoridade de instalação; análise semântica e direito de circulação não são substituídos por esse automatismo.

<a id="k-manutencao-concorrencia"></a>

## Concorrência, falha e recuperação

Antes da persistência, reobserve a base e as edições dos consumidores mutáveis. Se houver avanço, compare somente o delta incidente: mudança alheia à parcela não exige republicar todas as Fontes; alteração de significado, autoridade, entrada, path ou revisão consumida exige reconciliar o recorte. Um patch testado na base antiga não ganha aplicabilidade à nova só porque ainda encaixa textualmente.

No Git, use a guarda de revisão que o método efetivo oferece e confira o commit resultante. No destino sem compare-and-swap, não prometa atomicidade: compare o conteúdo completo imediatamente antes, assegure um único operador para o objeto, execute apenas o delta autorizado e releia depois. Isso reduz risco, mas não prova ausência de concorrência invisível. Se houver edição divergente ou evidência insuficiente, interrompa a substituição e prepare a reconciliação preservando ambas as versões.

Para aplicação ou recuperação do Projeto ChatGPT, transporte ao plano a [atribuição da conferência final](../chatgpt/CONFIGURACAO.md#k-chatgpt-preparo-verificacao), com observador distinto do aplicador ou declaração expressa de ausência. O operador único coordena a escrita; a conferência conserva o papel e o limite registrados.

Timeout, upload parcial ou efeito incerto requerem observar o destino antes de repetir, segundo [os limites de tentativa](trabalho-e-autoridade.md#k-trabalho-persistencia). Preserve os objetos anteriores e o progresso posterior legítimo. Recuperação é novo efeito controlado: confira o estado atual, a autoridade e o diff de compensação; não restaure cegamente um backup sobre trabalho alheio. O recibo delimita `NÃO PERSISTIDO`, `PERSISTIDO NÃO VERIFICADO` ou `VERIFICADO` conforme a prova, sem converter ausência de acesso em ausência de efeito.

<a id="k-manutencao-paralelo"></a>

## Paralelismo, integração e revisão

Escolha unidades disjuntas e semanticamente fechadas: cada uma recebe tarefa, base exata, fontes/qualificadores necessários, direitos, paths de escrita, interfaces, consumidores, verificador, integrador e resultado. Recortes com uma mesma regra, identidade ou interface têm dependência explícita mesmo se os paths diferirem. Não entregue apenas um resumo quando a exceção ou a fonte competente é necessária ao julgamento.

No próprio repasse, atribua separadamente quem consome o resultado, quem integra e quem verifica, identificando a sessão/papel responsável e o objeto da conferência. Citar a regra ou nomear só o integrador não designa verificador. Se a revisão independente for exigida e ainda não houver revisor elegível, registre essa pendência e limite a conclusão; o repasse não pode inventar uma revisão já executada. O destinatário confirma o contexto efetivamente recebido/lido e devolve o resultado identificado para os responsáveis indicados.

Reserve capacidade para integrar e revisar. O integrador reconcilia significado, autoridade, relações e projeções antes de produzir a edição congelada. O revisor elegível examina trabalho que não escreveu e recebe requisitos/fontes suficientes, com oráculos reservados quando o teste exigir. Autorrevisão, revisão independente, simulação documental, sessão nova e instalação nativa são modalidades distintas. As correções voltam ao autor/integrador; o revisor julga a edição corrigida e identifica seus bytes. Outro ciclo só é devido por achado material, delta ou critério ainda não satisfeito.

<a id="k-manutencao-projecoes"></a>

## Manter projeções entre ambientes

O dono temático mantém o sentido da regra; o responsável pela projeção registra origem, edição, alcance e consumidores. `AGENTS.md` oferece entrada portátil; `docs/chatgpt/` prepara a projeção e seu procedimento; campo e Fontes do Projeto têm instalação própria. A [configuração ChatGPT](../chatgpt/CONFIGURACAO.md) e o [manifesto de Fontes](../chatgpt/MANIFESTO-FONTES.md) são donos da composição e da aplicação nessa superfície.

Trate como eventos separados: **proposto**, **aprovado no alcance declarado**, **publicado no Git**, **aplicado ao Projeto** e **verificado no destino**. Não use um evento como prova do seguinte. Uma Fonte identifica seu snapshot; um avanço da `main` só exige nova projeção quando afeta uma dependência material. A sessão confere compatibilidade na entrada e antes dos efeitos relevantes; não há monitoramento contínuo sem mecanismo demonstrado.

Quando a instrução nova depender de Fontes novas, disponibilize e verifique as entradas antes de ativar a instrução dependente. Git e Projeto não formam transação atômica. Na janela parcial, use a edição verificada explicitamente, restrinja somente o consumo que exige a projeção ainda não confirmada e registre o saldo. Havendo divergência, preserve a leitura da origem e a rota Git; isso permite trabalho independente, mas não declara integração nativa concluída. A sequência concreta, evidência por objeto e recuperação seguem o procedimento da composição efetivamente aprovada.

## Efeitos de adoção sem alterar o conteúdo aprovado

O registro de eventos desta integração tem dono separado em [RECIBO-INTEGRACAO.md](../chatgpt/RECIBO-INTEGRACAO.md), fora das projeções 00/R04. A [Configuração](../chatgpt/CONFIGURACAO.md#k-chatgpt-adocao) fixa campos, variantes pública/nativa, sequência, comparação e recuperação. Acrescentar um efeito observado não transforma uma proposta de produto em decisão. A alteração exclusiva desse recibo não dispara recomposição dos corpos de orientação; se o conteúdo mudar, exige nova edição e revalidação antes do efeito correspondente.
