# Articulações: material de ensino

Páginas interativas para ensino de anatomia, semiologia e técnica cirúrgica das articulações, além de uma ferramenta de consulta rápida para a atenção primária.

**Abrir:** https://skabite.github.io/ensino-articulacoes/ (computador ou celular, sem instalar nada).
**Estado:** ativo. A semiologia está em revisão clínica (veja abaixo).

## Conteúdo

- `index.html`: página inicial com a lista de materiais
- `joelho-atj/`: artroplastia total do joelho (eixos, cortes, gaps, partes moles, quiz)
- `semiologia/`: semiologia ortopédica na APS — consulta rápida com bandeiras vermelhas, exame dirigido, diagnósticos, conduta inicial, critérios de imagem e testes com demonstrações 3D

O **referenciamento** não está nesta versão; entra em uma fase futura.

## Status do material de semiologia

A ferramenta está em **v0.1 — em revisão clínica**. Ombro e joelho já estão disponíveis; as outras regiões entram em lotes. Nenhuma ficha deve ser publicada como revisada antes do OK clínico. O checklist está em `semiologia/REVISAO.md`.

## Publicar no GitHub Pages

1. Settings → Pages
2. Em "Build and deployment", escolha "Deploy from a branch"
3. Branch `main`, pasta `/ (root)`, salvar

O site fica em https://skabite.github.io/ensino-articulacoes/. Toda mudança na `main` vai para o ar sozinha em alguns minutos.

## Adicionar uma articulação

Crie uma pasta (ex.: `ombro-semiologia/`) com um `index.html` e acrescente o link na lista do `index.html` da raiz.

## Para quem mexe no código

As regras clínicas, a arquitetura e o que conferir antes de concluir estão no `CLAUDE.md`.

## Licença

Pode usar e adaptar, citando a fonte:

- **Semiologia (`semiologia/`):** textos sob [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt-br), a mesma do material do Ministério da Saúde/TelessaúdeRS (2022) de que foi adaptada. Uso não comercial, e a adaptação sai com a mesma licença.
- **Demais textos e figuras:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br).
- **Código:** MIT (ver `LICENSE`).

Material citado de terceiros segue a licença de cada fonte.
