# Manifesto de integração das Fontes — pós-R15 r3

Este manifesto descreve a composição **proposta** para as entradas nativas do Projeto. Não é recibo de instalação. Ele sucede o roteiro dos cinco arquivos D02 no alcance da entrada operacional; preserva o manifesto D02-doc-2 como prova de seu snapshot. O núcleo versionado das regras fica em [Trabalho e autoridade](../governanca/trabalho-e-autoridade.md), e a manutenção em [Manutenção da base](../governanca/manutencao-da-base.md).

## Identidades e alcance

- Base Git observada para a proposta: R15, `e0e3ac8995292c5698fca4a4d12c963411a3bb6f`, árvore `40038f5b035fc73c14687d2090bc78587c5f492d`. Antes de aplicar, reobservar `main` e reconciliar diferenças incidentes.
- Competência D02: branch `proposta/discovery-02-consolidacao`, pin `8bbd93151640865995fa8a8dfe3d2d5db15da6ec`. Outra edição só a sucede no objeto e alcance comprovados.
- D02-doc-2 referencia o snapshot `93af0d7a570d0390d32c01c0a423a27903519e80`. As cópias antecedentes de 00, 01 e 04 da edição S1 incorporam os corpos históricos e acrescentam uma abertura com proveniência própria. A 00 sucessora conserva o antecedente integral em N00-H01. Preserve as edições de 01 e 04 com seus qualificadores.
- Edição desta composição: `EA-INT-PROJ-REPO-001 r3`. A revisão r3 sucede a r2 no recorte de preservação da entrada 00 e das referências à sua edição. A projeção R04 conserva seu nome, bytes e origem r2. O procedimento [Configuração](CONFIGURACAO.md) da r2 continua aplicável. O manifesto processável identifica cada seção, origem, seleção, transformação, tamanho e SHA-256. A publicação futura adiciona seu commit no recibo, sem inventar previamente um SHA nem reescrever a prova histórica.

## Disposição por objeto

| Objeto nativo | Disposição proposta | Conteúdo e condição de uso |
| --- | --- | --- |
| `00-ENTRADA-E-CONFIGURACAO.md` | Emitir sucessor de entrada; preservar o anterior integralmente e com identidade própria | Mapa de uso, estado R15 e rotas, regras operacionais e manutenção integrais, procedimentos de continuidade; bloco histórico literal da Fonte00 anterior marcado como histórico. A qualificação inicial precede os textos antigos. |
| `01-DISCOVERY-02.md` | Manter o corpo | HUM, retificações, axiomas e propostas no snapshot próprio. Aplicar a ponte atual de D02 e a distinção R04 por parcela; não transformar a síntese substituta do blueprint em original recuperado. |
| `02-DISCOVERY-01-HISTORICO.md` | Manter integralmente como histórico identificado | Interpretar com retificações D02 e decisões posteriores pertinentes; ausência de original integral não reabre automaticamente decisões suficientemente reproduzidas. |
| `03-FUNDACAO-E-CANDIDATOS.md` | Manter o corpo e qualificar seu consumo na entrada | Fundação e PGC/CT conservam versões e estados candidatos. Aceite C1 não se amplia; 49 CA operacionais não foram executados por esta integração. |
| `04-PROVENIENCIA-E-PROVAS.md` | Manter integralmente | Identidades D02 continuam D02. O recibo R15-r6 tem rota e competência próprias; não editar o manifesto antigo para fazê-lo parecer atual. |
| `D02-ESP-001-Motor-e-Workspaces.md` | Manter integralmente | Especificação funcional r1 em Discovery; não certifica execução, arquitetura técnica definitiva ou resposta às questões ainda abertas. |
| `R04-DEFINICOES-E-RETOMADAS-pos-R15-r2.md` | Acrescentar nova Fonte, sem atribuir-lhe um número antigo inexistente | Registro R04, saldo, refinamentos, fontes/limites e retificações completos; definições e recortes de retomada indicados na composição. Supre a ausência de R04 nas cinco Fontes D02 antigas sem exigir acesso externo para o conteúdo nuclear. |
| `RECIBO-INTEGRACAO-PROJETO.md` | Acrescentar Fonte de eventos, separada dos corpos de orientação | Projeta o registro público `RECIBO-INTEGRACAO.md` e acrescenta apenas os localizadores privados legitimamente necessários. Preparo contém zero efeitos; recibos futuros têm revisão e prova próprias. Não contém gabaritos. |
| Outros objetos inventariados pelo operador, incluindo material de acesso restrito | Preservar e respeitar os direitos próprios | Inventário privado tem evidência própria. Não copiar conteúdo ou identificadores privados para este repositório público. Ausência da lista pública não significa autorização para remover a Fonte. |
| Campo separado de Instruções | Substituir somente após aprovação e verificação das Fontes dependentes | Texto integral de [INSTRUCOES-PERMANENTES.md](INSTRUCOES-PERMANENTES.md); nenhuma aplicação automática decorre da publicação Git. |

O inventário antecedente do operador distingue sete Fontes e um campo. A composição r3 mantém a proposta de nove Fontes: as sete antecedentes com 00 sucedido, mais R04 e o recibo; NI continua campo separado. Isso não descreve a instalação atual. A nova Fonte R04 é acréscimo proposto, não prova de presença anterior. O inventário completo e a conferência de eventuais respostas salvas/conversas continuam no canal privado; não se publica o corpo de fonte restrita para completar o inventário.

## Composição e suficiência nativa

O sucessor de 00 incorpora, na edição preparada e identificada: `AGENTS.md`, `ESTADO-ATUAL.md`, `RETOMADA.md`, `docs/conhecimento/README.md`, `docs/governanca/trabalho-e-autoridade.md`, `docs/governanca/manutencao-da-base.md` `docs/continuidade/OPERACAO.md`, `docs/governanca/metodologia-e-fases.md`, este manifesto e `docs/chatgpt/CONFIGURACAO.md`. Os três últimos corpos dão acesso nativo ao método, composição e procedimento quando a tarefa for manutenção ou aplicação; o procedimento é fonte de consulta do operador, não uma ordem de execução nem autorização de efeitos. Mantém a Fonte00 antecedente como bloco histórico literal, não como instrução concorrente. O cabeçalho identifica a origem na base Git ou na edição editorial preparada. Esse rótulo permanece após eventual adoção: o recibo, separado das projeções 00/R04, demonstra publicação e aplicação no recorte. Uma seção histórica conserva o corte da origem, mesmo quando seu corpo integra uma revisão Git posterior. Links relativos dos originais são recuperáveis pelo seletor de caminho ou pela raiz Git indicada; sua presença não substitui os corpos nucleares.

A nova Fonte R04 incorpora integralmente `REGISTRO-DECISOES.md`, `SALDO-P01-P09.md`, `REFINAMENTOS-POSTERGADOS.md`, `FONTES-E-LIMITES.md`, `HISTORICO-E-RETIFICACOES.md` e `CONTINUIDADE.md` de `docs/01-discovery/discovery-02/primeira-entrega/consolidacao-r04/`, além dos donos das duas rotas e da ponte D02 discriminados no manifesto processável. Se a seleção exceder a capacidade real do ambiente, dividir por seções identificadas com mapa e continuidade completos; não suprimir condições ou trocar conteúdo indispensável por um link inacessível.

Esta é uma mudança **expressa e delimitada** do alcance instrutivo do manifesto D02: as cinco Fontes continuam preservadas, 00 ganha sucessor, e R04 passa a estar disponível integralmente em uma Fonte complementar. A exclusão histórica dos roteiros de aplicação das Fontes D02 é ampliada expressamente apenas para disponibilizar o procedimento desta integração como consulta dirigida; roteiros de avaliação, gabaritos e evidências reservadas continuam fora das Fontes. Não há promessa de igualdade entre todas as superfícies. Os arquivos não precisam ser carregados integralmente a cada tarefa; o seletor da tarefa determina a recuperação suficiente.

## Direitos, avaliação e atualização

O campo de Instruções é orientação de entrada. Fontes são acervo de consulta com estatutos próprios. O procedimento de integração incluído em00 é consulta, condicionado a mandato próprio. Backups, gabaritos, achados de teste e evidências detalhadas ficam no pacote do operador/avaliador. A exceção expressa é o recibo de adoção desta integração: sua projeção é Fonte de consulta para demonstrar efeitos por objeto, sem conter oráculos ou provas privadas indevidas. Casos candidatos históricos de produto que já integram o acervo não são os gabaritos da avaliação desta integração.

Não transportar ao Git público conteúdo restrito do Projeto, identificadores sensíveis, dados pessoais, credenciais, transcrições ou fontes sem direito de circulação. Os arquivos públicos propostos contêm apenas regras, caminhos Git e informações permitidas. O operador compara o inventário privado no destino.

Após mudança material em um dono, o responsável editorial identifica as projeções afetadas, prepara nova revisão e registra os eventos distintos: proposta, aprovação devida, publicação Git, aplicação nativa e verificação no destino. Commit alheio ao conteúdo projetado não obriga republicar todas as Fontes. O [procedimento](CONFIGURACAO.md) rege concorrência, janela parcial e recuperação; o recibo identifica a edição efetivamente aplicada.

## Recibo separado e recuperação por parcela

O dono dos eventos é [RECIBO-INTEGRACAO.md](RECIBO-INTEGRACAO.md); o contrato de emissão e comparação está em [Configuração](CONFIGURACAO.md#k-chatgpt-adocao). Ele fica fora dos corpos projetados em 00/R04 para que registrar um efeito não altere o próprio conteúdo atestado. O recibo nativo possui edição própria, nome estável e campos comuns comparáveis ao público; identificadores privados não são copiados ao Git. O resumo de um evento não substitui sua prova.

Recuperação parcial deve preservar identidade, dono, corte e estatuto do corpo, além das condições da parcela. Se o mecanismo devolver somente um título ou parágrafo, recuperar a abertura da seção e as adjacências antes do uso dependente. O histórico literal de 00 e os registros originais R04 não são reescritos para eliminar seus termos temporais.
