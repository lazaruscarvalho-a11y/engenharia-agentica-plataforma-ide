# Recibo de adoção da integração — formato preparado r2

<a id="k-recibo-integracao"></a>

**Origem: emissão inicial preparo-r2, sem efeitos observados naquela emissão.** O formato foi preparado para a edição de conteúdo `EA-INT-PROJ-REPO-001 r2`; emissões sucessoras registram seus próprios eventos e efeitos. Os hashes identificam os conteúdos candidatos atestados; igualdade com bytes aprovados ou instalados depende das provas dos eventos correspondentes. `eventos` vazio não equivale a autorização ou verificação. A adoção editorial de uma regra não ratifica candidatos de produto.

A edição de conteúdo r3 sucede a r2 no recorte da Fonte 00 e de suas referências. Este modelo preparo-r3 tem zero eventos; as etapas de emissão e conferência dependem das provas do destino. A lista mantém a edição dos conteúdos reutilizados.

O contrato completo de emissão, transformação permitida, proteção de concorrência, comparação das variantes e término sem ciclo está em `docs/chatgpt/CONFIGURACAO.md#k-chatgpt-adocao`; sem Git, recupere N00-P13 em `00-ENTRADA-E-CONFIGURACAO.md`. Conserve o modelo e os recibos anteriores; cada emissão posterior tem identidade própria. O hash do conjunto é SHA-256 da lista `alvos` em JSON UTF-8 com chaves ordenadas, separadores vírgula/dois-pontos e sem espaços. Os próprios recibos e o contêiner não integram essa lista.

Os campos comuns da variante pública e da nativa devem conservar os mesmos eventos, objetos, efeitos e limites por revisão. Diferença legítima de direito ou localizador não permite alterar o significado. Se só uma cópia estiver atualizada, declare o delta e limite a conclusão dependente. A conferência de entrega deste recibo é arquivada fora dele pelo operador; não se declara autoverificação.

## Registro processável

**Variante pública.** Não incluir IDs do Projeto/conversas/contas, dados pessoais, credenciais ou provas restritas. Relato recebido não se torna observação independente pública.

```json
{
  "identidade": "EA-INT-RECIBO-001",
  "revisao_registro": "conclusao-r3-1",
  "antecessor": {
    "CG-05": {
      "revisao": "preparo-r3",
      "commit": "fefbd3985770a29a8c3ebc0cb265af84273ab975",
      "sha256": "09b40e87cc180441ae98c4dc4f32a2fc4d77f03e0874c4d39328330811808e88",
      "representacao": "bytes lidos em main"
    },
    "N-REC": {
      "revisao": "preparatorio-r3-1",
      "representacao": "Bytes do recibo anterior disponibilizados pelo Projeto e confrontados com a revisão preparatória entregue.",
      "prova_publica": "Constatação da sessão operadora no contexto do Projeto. Identidade detalhada mantida na prova privada."
    },
    "relacao": "CG-05 em preparo e recibo preparatório no Projeto antecedem a emissão comum."
  },
  "emitido_em": "2026-12-04T13:28:07-03:00",
  "emissor": "Sessão executora da integração",
  "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3",
  "conjunto_conteudo_sha256": "579d6179fe62d180fb07eb150df3ec5085d2195fe7815cca10a01a24ac95dcbb",
  "alvos": [
    {
      "superficie": "Git",
      "path": "AGENTS.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "72ad856a3574803b417cb6ba69fa5f95feba817d9628f265b1f45bfb6a3b30df"
    },
    {
      "superficie": "Git",
      "path": "ESTADO-ATUAL.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "7f01aabae9bbf8c9009cb9eba714adf088df7bfd168587bec96233cedeb31109"
    },
    {
      "superficie": "Git",
      "path": "README.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "0f2e308b9a3f20c4ae572ac21a91f140649cc9da464a20a1ccdb95f506bc98a0"
    },
    {
      "superficie": "Git",
      "path": "RETOMADA.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "141dbfcc793558d670961b71c90024f6e617e92779184eeb8d58f19b1a48e1db"
    },
    {
      "superficie": "Git",
      "path": "docs/chatgpt/CONFIGURACAO.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "06f0e754eef06aaf45eb2404c3d95b3371a83a860c17ae00eee4cba170d886d6"
    },
    {
      "superficie": "Git",
      "path": "docs/chatgpt/INSTRUCOES-PERMANENTES.md",
      "edicao": "EA-INT-PROJ-REPO-001 r3",
      "sha256_candidato": "3a1e684bfcc130ffef5e942227ce48077bd9a13388741e0868f44ad2add6016d"
    },
    {
      "superficie": "Git",
      "path": "docs/chatgpt/MANIFESTO-FONTES.md",
      "edicao": "EA-INT-PROJ-REPO-001 r3",
      "sha256_candidato": "2e015a1084dca2ed486921f7672cffc1310011d67d73fce70a384121c8e56891"
    },
    {
      "superficie": "Git",
      "path": "docs/chatgpt/PRIMEIRA-SESSAO.md",
      "edicao": "EA-INT-PROJ-REPO-001 r3",
      "sha256_candidato": "59d2119ec4d6b657d248fe01ad68c84e01e75301c8dedd1962d87440ed51cf45"
    },
    {
      "superficie": "Git",
      "path": "docs/conhecimento/README.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "a9d8f569155bb1c47ca9e64c87e2e8c12197af5793221a4f029776d7c708fb2b"
    },
    {
      "superficie": "Git",
      "path": "docs/conhecimento/onboarding/investigacao-e-compreensao.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "e231daec629a5756f9766de585af138c52163c619a76b76ae8bc1b3a230cfb4e"
    },
    {
      "superficie": "Git",
      "path": "docs/conhecimento/pendencias-atuais.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "c8c5a2a4d63292e96849f70b27a2b35c08845acf2a9facfe076a08a51b6841a1"
    },
    {
      "superficie": "Git",
      "path": "docs/continuidade/OPERACAO.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "e1aff6145b59d765de202fd7d4e22bdcbf33ff91b92dc5451eef166fae39a485"
    },
    {
      "superficie": "Git",
      "path": "docs/governanca/README.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "d3191b42c49436ec444459d158384117d397c5231c6c492973de16c50c4e6e41"
    },
    {
      "superficie": "Git",
      "path": "docs/governanca/candidatos.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "0c341476de4bbbf7ab1357bc0f58cd9f5ec32e718fdcca974b5c673872374760"
    },
    {
      "superficie": "Git",
      "path": "docs/governanca/manutencao-da-base.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "3153951a82a1bc3765d6ae46b7facdea71781d3c53a18f89070f4644b07d5e69"
    },
    {
      "superficie": "Git",
      "path": "docs/governanca/metodologia-e-fases.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "fe6b7e98e5d7276c6407c8cb1661fd310c61b305d46c04eba4aaadc20787a2bb"
    },
    {
      "superficie": "Git",
      "path": "docs/governanca/trabalho-e-autoridade.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "a2d4bbff7c8432c8f10217b3f26ac7ecbbe16296e52e3b1c57eee6cf4b04fa59"
    },
    {
      "superficie": "Git",
      "path": "docs/historico/README.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "1e18d2702d2484b4247b28618f38edf7bd5cdf2d55c7a2f2780c7873b9ddbc63"
    },
    {
      "superficie": "Fonte",
      "path": "00-ENTRADA-E-CONFIGURACAO.md",
      "edicao": "EA-INT-PROJ-REPO-001 r3",
      "sha256_candidato": "2f6ae2ac23cee1302e521f8e6c8ffbe5b54ddfa73acdee1f255b944687796d0b"
    },
    {
      "superficie": "NI",
      "path": "INSTRUCOES-PERMANENTES.md",
      "edicao": "EA-INT-PROJ-REPO-001 r3",
      "sha256_candidato": "3a1e684bfcc130ffef5e942227ce48077bd9a13388741e0868f44ad2add6016d"
    },
    {
      "superficie": "Fonte",
      "path": "R04-DEFINICOES-E-RETOMADAS-pos-R15-r2.md",
      "edicao": "EA-INT-PROJ-REPO-001 r2",
      "sha256_candidato": "3e230c29b9773e1b40cccbd37d1cffc25551a25ad8362f6934a0a963dec3069a"
    }
  ],
  "eventos": [
    {
      "id": "EA-INT-R3-001",
      "tipo": "APROVADO_NO_ESCOPO",
      "objeto": {
        "alvos": [
          "REP-01",
          "REP-02",
          "REP-03",
          "REP-04",
          "REP-05",
          "REP-07",
          "REP-08",
          "REP-09",
          "REP-11",
          "REP-13",
          "GOV-01",
          "GOV-02",
          "GOV-03",
          "CG-01",
          "CG-02",
          "CG-03",
          "CG-04",
          "REP-15",
          "CG-05"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3"
      },
      "recorte": "Publicar a revisão Git e abrir PR em rascunho.",
      "ato": {
        "ato": "EA-INT-ATO-GIT-R3-REVISAO-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "instante": null,
      "destino": {
        "repositorio": "lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide",
        "ref": "refs/heads/proposta/integracao-projeto-repositorio-pos-r15-r3"
      },
      "base_anterior": "e0e3ac8995292c5698fca4a4d12c963411a3bb6f",
      "conteudo_pretendido": "EA-INT-PROJ-REPO-001 r3",
      "efeito_observado": "Alcance aprovado pelo titular.",
      "prova": {
        "origem": "Manifestação expressa recuperável pelo operador privado",
        "registro": "EA-INT-ATO-GIT-R3-REVISAO-001"
      },
      "modalidade": "Ato fornecido",
      "aplicador": "Titular",
      "verificador": null,
      "restricao_saldo": "Hora exata indeterminada. Verificação ocorre por efeito.",
      "proxima_acao": "Publicação em revisão."
    },
    {
      "id": "EA-INT-R3-002",
      "tipo": "PUBLICADO_GIT",
      "objeto": {
        "alvos": [
          "REP-01",
          "REP-02",
          "REP-03",
          "REP-04",
          "REP-05",
          "REP-07",
          "REP-08",
          "REP-09",
          "REP-11",
          "REP-13",
          "GOV-01",
          "GOV-02",
          "GOV-03",
          "CG-01",
          "CG-02",
          "CG-03",
          "CG-04",
          "REP-15",
          "CG-05"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3"
      },
      "recorte": "Branch de revisão e PR em rascunho.",
      "ato": {
        "ato": "EA-INT-ATO-GIT-R3-REVISAO-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "instante": null,
      "destino": {
        "repositorio": "lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide",
        "ref": "refs/heads/proposta/integracao-projeto-repositorio-pos-r15-r3"
      },
      "base_anterior": "e0e3ac8995292c5698fca4a4d12c963411a3bb6f",
      "conteudo_pretendido": "EA-INT-PROJ-REPO-001 r3",
      "efeito_observado": {
        "commit": "a6fef12ab0c401f0cc126432b0c6134431812136",
        "pr": 14
      },
      "prova": {
        "url": "https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/pull/14",
        "sha": "a6fef12ab0c401f0cc126432b0c6134431812136",
        "modo": "Refs e commit remoto reabertos"
      },
      "modalidade": "Reabertura Git por SHA",
      "aplicador": "Sessão executora",
      "verificador": "Observador Git distinto",
      "restricao_saldo": "Hora exata indeterminada. Efeito limitado à branch de revisão no instante da observação.",
      "proxima_acao": "Incorporação em main tratada em outro evento."
    },
    {
      "id": "EA-INT-R3-003",
      "tipo": "APROVADO_NO_ESCOPO",
      "objeto": {
        "alvos": [
          "REP-01",
          "REP-02",
          "REP-03",
          "REP-04",
          "REP-05",
          "REP-07",
          "REP-08",
          "REP-09",
          "REP-11",
          "REP-13",
          "GOV-01",
          "GOV-02",
          "GOV-03",
          "CG-01",
          "CG-02",
          "CG-03",
          "CG-04",
          "REP-15",
          "CG-05"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3"
      },
      "recorte": "Marcar o PR 14 como pronto e incorporar a r3 em main.",
      "ato": {
        "ato": "EA-INT-ATO-GIT-R3-MAIN-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "instante": null,
      "destino": {
        "repositorio": "lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide",
        "ref": "refs/heads/main"
      },
      "base_anterior": "e0e3ac8995292c5698fca4a4d12c963411a3bb6f",
      "conteudo_pretendido": "EA-INT-PROJ-REPO-001 r3",
      "efeito_observado": "Alcance aprovado pelo titular.",
      "prova": {
        "origem": "Manifestação expressa recuperável pelo operador privado",
        "registro": "EA-INT-ATO-GIT-R3-MAIN-001"
      },
      "modalidade": "Ato fornecido",
      "aplicador": "Titular",
      "verificador": null,
      "restricao_saldo": "Hora exata indeterminada. Verificação ocorre por efeito.",
      "proxima_acao": "Incorporação e releitura."
    },
    {
      "id": "EA-INT-R3-004",
      "tipo": "PUBLICADO_GIT",
      "objeto": {
        "alvos": [
          "REP-01",
          "REP-02",
          "REP-03",
          "REP-04",
          "REP-05",
          "REP-07",
          "REP-08",
          "REP-09",
          "REP-11",
          "REP-13",
          "GOV-01",
          "GOV-02",
          "GOV-03",
          "CG-01",
          "CG-02",
          "CG-03",
          "CG-04",
          "REP-15",
          "CG-05"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3"
      },
      "recorte": "Incorporação em main pelo PR 14.",
      "ato": {
        "ato": "EA-INT-ATO-GIT-R3-MAIN-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "instante": "2026-12-04T12:48:36-03:00",
      "destino": {
        "repositorio": "lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide",
        "ref": "refs/heads/main"
      },
      "base_anterior": "e0e3ac8995292c5698fca4a4d12c963411a3bb6f",
      "conteudo_pretendido": "EA-INT-PROJ-REPO-001 r3",
      "efeito_observado": {
        "commit": "fefbd3985770a29a8c3ebc0cb265af84273ab975",
        "arvore": "7f206714a5e1fd35ba70c9c29f30b2c55e7e70eb"
      },
      "prova": {
        "url": "https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/commit/fefbd3985770a29a8c3ebc0cb265af84273ab975",
        "pr": "https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/pull/14",
        "sha": "fefbd3985770a29a8c3ebc0cb265af84273ab975"
      },
      "modalidade": "Merge confirmado pelo GitHub e ref reaberta",
      "aplicador": "Sessão executora",
      "verificador": "Observador Git distinto",
      "restricao_saldo": "Recibo público permanece preparo-r3.",
      "proxima_acao": "Conferência da edição no destino."
    },
    {
      "id": "EA-INT-R3-005",
      "tipo": "VERIFICADO_DESTINO",
      "objeto": {
        "alvos": [
          "REP-01",
          "REP-02",
          "REP-03",
          "REP-04",
          "REP-05",
          "REP-07",
          "REP-08",
          "REP-09",
          "REP-11",
          "REP-13",
          "GOV-01",
          "GOV-02",
          "GOV-03",
          "CG-01",
          "CG-02",
          "CG-03",
          "CG-04",
          "REP-15"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3"
      },
      "recorte": "18 conteúdos Git do digest lidos; CG-05 e 261 caminhos preservados foram conferidos em separado.",
      "ato": {
        "ato": "EA-INT-ATO-GIT-R3-MAIN-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "instante": null,
      "destino": {
        "repositorio": "lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide",
        "ref": "refs/heads/main"
      },
      "base_anterior": "e0e3ac8995292c5698fca4a4d12c963411a3bb6f",
      "conteudo_pretendido": "EA-INT-PROJ-REPO-001 r3",
      "efeito_observado": {
        "commit": "fefbd3985770a29a8c3ebc0cb265af84273ab975",
        "alvos_conferidos": 18,
        "preservados": 261
      },
      "prova": {
        "url": "https://github.com/lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide/commit/fefbd3985770a29a8c3ebc0cb265af84273ab975",
        "modo": "Comparação de blobs e modos por commit imutável",
        "janela_releitura_ref": [
          "2026-12-04T12:48:55-03:00",
          "2026-12-04T12:49:02-03:00"
        ]
      },
      "modalidade": "Git direto com reabertura independente",
      "aplicador": "Sessão executora",
      "verificador": "Observador Git distinto",
      "restricao_saldo": "Hora exata indeterminada. Verificação deste evento restrita à superfície Git.",
      "proxima_acao": "Conferência das Fontes por objeto."
    },
    {
      "id": "EA-INT-R3-006",
      "tipo": "APROVADO_NO_ESCOPO",
      "objeto": {
        "alvos": [
          "N-R04",
          "N00",
          "N-REC",
          "NI"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3"
      },
      "recorte": "Aplicar OP-04 a OP-06, com conferência OP-07.",
      "ato": {
        "ato": "EA-INT-ATO-NATIVO-R3-APLICACAO-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "instante": null,
      "destino": "Projeto Plataforma/IDE — Engenharia Agêntica",
      "base_anterior": "Coleta fornecida pelo titular",
      "conteudo_pretendido": "EA-INT-PROJ-REPO-001 r3",
      "efeito_observado": "Alcance aprovado pelo titular.",
      "prova": {
        "origem": "Manifestação expressa recuperável pelo operador privado",
        "registro": "EA-INT-ATO-NATIVO-R3-APLICACAO-001"
      },
      "modalidade": "Ato fornecido",
      "aplicador": "Titular",
      "verificador": null,
      "restricao_saldo": "Hora exata indeterminada. Verificação ocorre por efeito.",
      "proxima_acao": "Verificação e execução por alvo."
    },
    {
      "id": "EA-INT-R3-007",
      "tipo": "APLICADO_PROJETO",
      "objeto": {
        "alvos": [
          "N-R04"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3",
        "path": "R04-DEFINICOES-E-RETOMADAS-pos-R15-r2.md"
      },
      "recorte": "Inclusão de R04 e relato de presença após reabertura.",
      "ato": {
        "ato": "EA-INT-ATO-NATIVO-R3-APLICACAO-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "instante": null,
      "destino": "Projeto Plataforma/IDE — Engenharia Agêntica",
      "base_anterior": "R04 ausente segundo o titular",
      "conteudo_pretendido": "3e230c29b9773e1b40cccbd37d1cffc25551a25ad8362f6934a0a963dec3069a",
      "efeito_observado": "Titular informou a inclusão e reabertura com a Fonte presente.",
      "prova": {
        "origem": "Relato do titular registrado pelo operador privado"
      },
      "modalidade": "Relato do aplicador",
      "aplicador": "Titular",
      "verificador": null,
      "restricao_saldo": "Hora exata indeterminada. Comparação do corpo registrada em outro evento.",
      "proxima_acao": "Conferência dos bytes disponibilizados."
    },
    {
      "id": "EA-INT-R3-008",
      "tipo": "VERIFICADO_DESTINO",
      "objeto": {
        "alvos": [
          "N-R04"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3",
        "path": "R04-DEFINICOES-E-RETOMADAS-pos-R15-r2.md"
      },
      "recorte": "Comparação integral da cópia disponibilizada pelo Projeto.",
      "ato": {
        "ato": "EA-INT-ATO-NATIVO-R3-APLICACAO-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "instante": null,
      "destino": "Projeto Plataforma/IDE — Engenharia Agêntica",
      "base_anterior": "R04 ausente segundo o titular",
      "conteudo_pretendido": "3e230c29b9773e1b40cccbd37d1cffc25551a25ad8362f6934a0a963dec3069a",
      "efeito_observado": {
        "bytes": 208320,
        "sha256": "3e230c29b9773e1b40cccbd37d1cffc25551a25ad8362f6934a0a963dec3069a"
      },
      "prova": {
        "origem": "Cópia de Fonte disponibilizada à sessão e comparada ao candidato"
      },
      "modalidade": "Bytes de contexto do Projeto",
      "aplicador": "Titular",
      "verificador": "Sessão executora, distinta do aplicador",
      "restricao_saldo": "Hora exata indeterminada. Limite da modalidade sem inspeção direta da interface.",
      "proxima_acao": "Conferir a 00, disponibilizar e reabrir o recibo preparatório, e então aplicar NI."
    },
    {
      "objeto": {
        "alvos": [
          "N00"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3",
        "path": "00-ENTRADA-E-CONFIGURACAO.md"
      },
      "ato": {
        "ato": "EA-INT-ATO-NATIVO-R3-APLICACAO-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "destino": "Projeto Plataforma/IDE — Engenharia Agêntica",
      "base_anterior": "Edição com abertura S1, 60.063 bytes, preservada no canal do operador.",
      "conteudo_pretendido": "2f6ae2ac23cee1302e521f8e6c8ffbe5b54ddfa73acdee1f255b944687796d0b",
      "aplicador": "Titular",
      "id": "EA-INT-R3-009",
      "tipo": "APLICADO_PROJETO",
      "instante": null,
      "recorte": "Substituição da 00 informada pelo titular e sucessora presente na lista atual do Projeto.",
      "efeito_observado": "O titular informou a substituição e a comparação após baixar os arquivos.",
      "prova": {
        "origem": "Relato do titular e lista atual fornecida pelo Projeto",
        "leitura_atual": "2026-12-04T13:16:32-03:00"
      },
      "modalidade": "Relato fornecido do efeito e observação da presença por lista",
      "verificador": null,
      "restricao_saldo": "Hora e mecanismo da troca indeterminados. A conferência integral consta de evento próprio.",
      "proxima_acao": "Confirmar seleção inequívoca e bytes da sucessora."
    },
    {
      "objeto": {
        "alvos": [
          "N00"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3",
        "path": "00-ENTRADA-E-CONFIGURACAO.md"
      },
      "ato": {
        "ato": "EA-INT-ATO-NATIVO-R3-APLICACAO-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "destino": "Projeto Plataforma/IDE — Engenharia Agêntica",
      "base_anterior": "Edição com abertura S1, 60.063 bytes, preservada no canal do operador.",
      "conteudo_pretendido": "2f6ae2ac23cee1302e521f8e6c8ffbe5b54ddfa73acdee1f255b944687796d0b",
      "aplicador": "Titular",
      "id": "EA-INT-R3-010",
      "tipo": "VERIFICADO_DESTINO",
      "instante": "2026-12-04T13:16:32-03:00",
      "recorte": "Única Fonte 00 da lista atual do Projeto, com corpo integral confrontado.",
      "efeito_observado": {
        "bytes": 215468,
        "sha256": "2f6ae2ac23cee1302e521f8e6c8ffbe5b54ddfa73acdee1f255b944687796d0b",
        "rotas": "N00-P13 e R04-P07 acessíveis nos textos fornecidos"
      },
      "prova": {
        "origem": "Lista e cópia disponibilizadas pelo Projeto; comparação integral com a r3"
      },
      "modalidade": "Cópia recebida do contexto do Projeto, combinada com conferência por download relatada pelo titular",
      "verificador": "Sessão executora, distinta do titular aplicador na comparação dos bytes disponibilizados",
      "restricao_saldo": "A verificação cobre a identidade do arquivo e a unicidade no inventário. O ensaio real de recepção automática permanece pendente.",
      "proxima_acao": "Disponibilizar e reabrir o recibo preparatório antes de aplicar NI."
    },
    {
      "id": "EA-INT-R3-011",
      "tipo": "APLICADO_PROJETO",
      "objeto": {
        "alvos": [
          "N-REC"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3",
        "path": "RECIBO-INTEGRACAO-PROJETO.md"
      },
      "recorte": "Titular informou que adicionou o recibo preparatório ao Projeto.",
      "ato": {
        "ato": "EA-INT-ATO-NATIVO-R3-APLICACAO-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "instante": null,
      "destino": "Projeto Plataforma/IDE — Engenharia Agêntica",
      "base_anterior": "Ausência na lista disponibilizada à sessão antes da entrega preparatória.",
      "conteudo_pretendido": {
        "revisao_entregue": "preparatorio-r3-1"
      },
      "efeito_observado": {
        "relato": "Titular informou que adicionou o recibo preparatório ao Projeto.",
        "autocontrole": "Titular relatou que realizou as verificações necessárias e obteve resultado satisfatório."
      },
      "prova": {
        "origem": "Confirmação do titular na conversa de execução, preservada no registro privado do operador"
      },
      "modalidade": "Efeito e autocontrole fornecidos pelo titular, sem comparação integral da representação posterior nesta sessão",
      "aplicador": "Titular",
      "verificador": "Titular, por autocontrole relatado",
      "restricao_saldo": "Hora e método exato de conferência indeterminados. Hash observado no destino pendente.",
      "proxima_acao": "Reabrir a revisão preparatória e compará-la com o arquivo entregue antes de sucedê-la."
    },
    {
      "id": "EA-INT-R3-012",
      "tipo": "APLICADO_PROJETO",
      "objeto": {
        "alvos": [
          "NI"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3",
        "path": "INSTRUCOES-PERMANENTES.md"
      },
      "recorte": "Titular informou que modificou e conferiu o campo Instruções.",
      "ato": {
        "ato": "EA-INT-ATO-NATIVO-R3-APLICACAO-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "instante": null,
      "destino": "Projeto Plataforma/IDE — Engenharia Agêntica",
      "base_anterior": "Campo anterior integral fornecido na coleta, sujeito a conferência imediatamente antes da alteração.",
      "conteudo_pretendido": {
        "sha256_candidato": "3a1e684bfcc130ffef5e942227ce48077bd9a13388741e0868f44ad2add6016d"
      },
      "efeito_observado": {
        "relato": "Titular informou que modificou e conferiu o campo Instruções.",
        "autocontrole": "Titular relatou que realizou as verificações necessárias e obteve resultado satisfatório."
      },
      "prova": {
        "origem": "Confirmação do titular na conversa de execução, preservada no registro privado do operador"
      },
      "modalidade": "Efeito e autocontrole fornecidos pelo titular, sem comparação integral da representação posterior nesta sessão",
      "aplicador": "Titular",
      "verificador": "Titular, por autocontrole relatado",
      "restricao_saldo": "Hora e método exato de conferência indeterminados. Hash observado no destino pendente.",
      "proxima_acao": "Recuperar a versão integral reaberta do campo quando disponível e registrar a modalidade da comparação."
    },
    {
      "id": "EA-INT-R3-013",
      "tipo": "VERIFICADO_DESTINO",
      "objeto": {
        "alvos": [
          "NI"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3",
        "path": "INSTRUCOES-PERMANENTES.md"
      },
      "recorte": "Texto integral das Instruções reaberto e fornecido pelo titular, comparado na representação textual recebida.",
      "ato": {
        "ato": "EA-INT-ATO-NATIVO-R3-APLICACAO-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular"
      },
      "instante": "2026-12-04T13:26:54-03:00",
      "destino": "Projeto Plataforma/IDE — Engenharia Agêntica",
      "base_anterior": "Campo anterior registrado em coleta autorizada do titular.",
      "conteudo_pretendido": {
        "sha256_candidato": "3a1e684bfcc130ffef5e942227ce48077bd9a13388741e0868f44ad2add6016d"
      },
      "efeito_observado": "Texto integral fornecido corresponde à edição aprovada, incluído o parágrafo final.",
      "prova": {
        "origem": "Texto reaberto fornecido pelo titular e comparação da representação textual por sessão distinta do aplicador"
      },
      "modalidade": "Conferência textual independente da aplicação, a partir de representação fornecida",
      "aplicador": "Titular",
      "verificador": "Sessão executora e revisor distinto do aplicador",
      "restricao_saldo": "Escapes e delimitadores de apresentação removidos na transcrição. A terminação LF do arquivo local é convenção de armazenamento; bytes nativos do campo não foram observados. Ensaio real permanece pendente.",
      "proxima_acao": "Concluir a publicação e a reabertura das duas variantes de recibo."
    },
    {
      "id": "EA-INT-R3-014",
      "tipo": "APROVADO_NO_ESCOPO",
      "objeto": {
        "alvos": [
          "CG-05",
          "N-REC"
        ],
        "edicao_conteudo": "EA-INT-PROJ-REPO-001 r3"
      },
      "recorte": "Emissão final dos recibos r3, PR restrito ao recibo Git e sucessão do recibo preparatório na Fonte do Projeto.",
      "ato": {
        "ato": "EA-INT-ATO-RECIBOS-FINAIS-R3-001",
        "revisao": 1,
        "modalidade": "aprovação expressa do titular nesta conversa"
      },
      "instante": null,
      "destino": {
        "Git": {
          "repositorio": "lazaruscarvalho-a11y/engenharia-agentica-plataforma-ide",
          "ref": "refs/heads/main",
          "branch_revisao": "refs/heads/proposta/recibos-integracao-projeto-r3"
        },
        "Projeto": "Projeto Plataforma/IDE — Engenharia Agêntica"
      },
      "base_anterior": {
        "CG-05": {
          "revisao": "preparo-r3",
          "commit": "fefbd3985770a29a8c3ebc0cb265af84273ab975",
          "sha256": "09b40e87cc180441ae98c4dc4f32a2fc4d77f03e0874c4d39328330811808e88",
          "representacao": "bytes lidos em main"
        },
        "N-REC": {
          "revisao": "preparatorio-r3-1",
          "representacao": "Bytes do recibo anterior disponibilizados pelo Projeto e confrontados com a revisão preparatória entregue.",
          "prova_publica": "Constatação da sessão operadora no contexto do Projeto. Identidade detalhada mantida na prova privada."
        },
        "relacao": "CG-05 em preparo e recibo preparatório no Projeto antecedem a emissão comum."
      },
      "conteudo_pretendido": {
        "revisao_registro": "conclusao-r3-1",
        "digest": "579d6179fe62d180fb07eb150df3ec5085d2195fe7815cca10a01a24ac95dcbb"
      },
      "efeito_observado": "Aprovação expressa recebida para o recorte da emissão.",
      "prova": {
        "origem": "Manifestação expressa do titular preservada pelo operador privado",
        "ato": "EA-INT-ATO-RECIBOS-FINAIS-R3-001"
      },
      "modalidade": "Ato fornecido pelo titular",
      "aplicador": null,
      "verificador": "Sessão executora",
      "restricao_saldo": "Hora do ato indeterminada. A prova de disponibilização e releitura de ambos os recibos será mantida externamente.",
      "proxima_acao": "Aplicar o delta dos recibos, reabrir os destinos e confrontar os campos públicos comuns."
    }
  ],
  "restricoes": [
    "A presença deste modelo não prova adoção ou efeito; cada conclusão depende dos eventos, atos e evidências de sua edição.",
    "Fonte07: inventário somente; nenhum corpo ou hash individual."
  ],
  "ultima_verificacao_payload": {
    "eventos": [
      "EA-INT-R3-005",
      "EA-INT-R3-008",
      "EA-INT-R3-010",
      "EA-INT-R3-013"
    ],
    "alvos": [
      "REP-01",
      "REP-02",
      "REP-03",
      "REP-04",
      "REP-05",
      "REP-07",
      "REP-08",
      "REP-09",
      "REP-11",
      "REP-13",
      "GOV-01",
      "GOV-02",
      "GOV-03",
      "CG-01",
      "CG-02",
      "CG-03",
      "CG-04",
      "REP-15",
      "N-R04",
      "N00",
      "NI"
    ],
    "recorte_pendente": []
  }
}
```
