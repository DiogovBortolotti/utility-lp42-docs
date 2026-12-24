# Documentação — Elgin L42PRO FULL

Documentação pública do projeto de aplicativo e utilitários para a impressora **Elgin L42PRO FULL** no Linux, com compartilhamento para Windows e outras máquinas Linux.

**Site publicado:** <https://diogovbortolotti.github.io/utility-lp42-docs/>

<img src="docs/images/demo.gif" alt="Demonstração do ELGIN Label Designer" width="820">

*Demonstração do ELGIN Label Designer: Layout, Calibrar, Etiqueta de teste, Status, Fila de impressão e Firmware.*

Este repositório contém **apenas a documentação** (MkDocs Material). O código-fonte, os instaladores e os pacotes ficam no repositório principal do projeto.

> **Projeto independente:** este repositório e o projeto não são oficiais da Elgin e não possuem vínculo com a Elgin S.A. As marcas Elgin e L42PRO FULL pertencem aos seus respectivos titulares. Veja [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Capturas de tela

| Layout | Calibrar |
|---|---|
| ![Layout](docs/images/tela-layout.png) | ![Calibrar](docs/images/tela-calibrar.png) |
| **Etiqueta de teste** | **Status e diagnóstico** |
| ![Etiqueta de teste](docs/images/tela-teste.png) | ![Status](docs/images/tela-status.png) |
| **Status — Desinstalação** | **Fila de impressão** |
| ![Desinstalação](docs/images/status-desinstalacao.png) | ![Fila de impressão](docs/images/tela-fila.png) |
| **Firmware** | **Cliente Windows** |
| ![Firmware](docs/images/tela-firmware.png) | ![Impressoras no Windows](docs/images/windows-impressoras.png) |

## Publicação

O site é gerado com MkDocs Material e publicado no GitHub Pages pelo workflow
`.github/workflows/pages.yml` a cada push na branch `main`.

## Rodar localmente

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements-docs.txt
mkdocs serve
```

Abra `http://127.0.0.1:8000/`. Para gerar o site estático:

```bash
mkdocs build --strict
```

O resultado fica em `site/`.

## Estrutura

```text
docs/                  Páginas, imagens e vídeos da documentação
mkdocs.yml             Configuração do site (tema, navegação e extensões)
requirements-docs.txt  Dependências do MkDocs Material
.github/workflows/     Workflow de publicação no GitHub Pages
LICENSE                Licença MIT da documentação própria
THIRD_PARTY_NOTICES.md Avisos de direitos e marcas de terceiros
```

## Licença e direitos

A documentação própria deste repositório está sob a licença MIT — veja [`LICENSE`](LICENSE). Marcas, imagens de equipamentos e conteúdos de terceiros seguem seus próprios direitos, descritos em [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
