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
  "revisao_registro": "preparo-r3",
  "antecessor": null,
  "emitido_em": null,
  "emissor": null,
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
  "eventos": [],
  "restricoes": [
    "A presença deste modelo não prova adoção ou efeito; cada conclusão depende dos eventos, atos e evidências de sua edição.",
    "Fonte07: inventário somente; nenhum corpo ou hash individual."
  ],
  "ultima_verificacao_payload": null
}
```
