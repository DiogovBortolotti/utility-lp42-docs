# Elgin L42PRO FULL — Documentação

> **Projeto independente:** este repositório não é oficial da Elgin e não possui vínculo com a Elgin S.A. As marcas Elgin e L42PRO FULL pertencem aos seus titulares.

Aplicativo para **detectar, calibrar, testar, imprimir e diagnosticar** a
impressora térmica de etiquetas **Elgin L42PRO FULL** (`USB 20d1:0700`),
com interface gráfica (tkinter), linha de comando e integração de rede para
uso também no **Windows**.

![Demonstração do aplicativo](images/demo.gif)

*Telas do aplicativo `elgin` (ELGIN Label Designer): Principal, Calibrar,
Etiqueta de teste, Status e Firmware.*

## Passo a passo

Escolha o que você quer fazer e siga a página correspondente, do começo ao
fim, sem pular etapas:

**Vídeos passo a passo:** [instalação e compartilhamento (gravações reais)](manual-instalacao.md#videos-passo-a-passo-gravacoes-reais) · [desinstalação](manual-desinstalacao.md#video-passo-a-passo-gravacao-real) · [aplicativo](aplicacao.md#video-passo-a-passo-do-aplicativo).

1. **Instalar no Linux (Mint/Debian)** →
   [Instalação no Linux](instalacao-linux.md).
2. **Abrir e usar o aplicativo** (calibrar, imprimir etiqueta de teste,
   usar o designer) → [Aplicação](aplicacao.md).
3. **Imprimir pelo Windows ou por outra máquina Linux** →
   [Manual de rede (3 máquinas)](manual-rede.md) e
   [Instalação no Windows](instalacao-windows.md).
4. **Atualizar firmware / entender o protocolo** →
   [Firmware e protocolo](protocol.md).

## Conteúdo

Documentação organizada no padrão [Diátaxis](https://diataxis.fr/)
(tutoriais, guias e referência):

- **Apresentação**
  - [Apresentação do projeto](apresentacao.md) — visão geral, demo em GIF,
    principais recursos e arquitetura.
- **Primeiros passos**
  - [Manual de instalação](manual-instalacao.md) — guia único para as 3
    máquinas: Linux instala e compartilha, Windows cliente e outra máquina
    Linux, com capturas de tela, vídeos e checklist final.
  - [Manual de desinstalação](manual-desinstalacao.md) — como desligar o
    compartilhamento (`l42-rede off`), remover os clientes e desinstalar
    aplicativo, driver e utilitário sem deixar filas/portas abertas.
  - [Instalação no Linux](instalacao-linux.md) — instalador offline no
    Mint/Debian, `.deb` manual, comandos e desinstalação.
  - [Manual de instalação e compartilhamento entre máquinas](manual-rede.md)
    — Linux com a impressora instala e compartilha, Windows cliente e outra
    máquina Linux acessando pela rede.
  - [Instalação no Windows](instalacao-windows.md) — compartilhar no Linux
    e instalar, testar e imprimir no Windows, com solução de problemas.
- **Guia do usuário**
  - [Aplicação](aplicacao.md) — passo a passo de cada tela (com fotos),
    CLI, ajustes e configurações locais.
- **Referência**
  - [Firmware e protocolo](protocol.md) — protocolo de manutenção e
    atualização de firmware.
  - [Referência completa](referencia.md) — histórico e detalhes técnicos
    do projeto.
- **Suporte técnico**
  - [Guia rápido de suporte](suporte.md) — atendimento em 3 minutos,
    problemas comuns, comandos e checklist. Documento separado e
    simplificado, pensado para o time de suporte.

## Visão geral

| Componente | Descrição |
|---|---|
| `elgin` (pacote Python) | Geração de comandos ZPL/EPL2/TSPL, backends (CUPS, `/dev/usb/lp0`, pyusb), detecção, fila, IPP, USB e diagnóstico. |
| `elgin/l42fw` | Cliente do protocolo de manutenção: leitura de versão/configuração e atualização de firmware. |
| `l42-gui` / `python3 gui.py` | Interface gráfica do ELGIN Label Designer + painel de diagnóstico. |
| `l42` / `python3 main.py` | Interface de linha de comando. |
| `l42-firmware` | Tela de firmware separada. |
| `l42-rede` | Liga/desliga/consulta o compartilhamento Linux → Windows (CUPS/IPP, Samba, RAW 9100, WSD). |
| `l42-servico` | Instala/reinicia o serviço de fundo (watcher) da calibração agendada. |
| `platform/windows/` | Scripts PowerShell prontos para o cliente Windows. |

## Requisitos

- **Linux**: Python 3.10+, CUPS, `python3-tk`, `python3-usb`
  (no instalador offline já vão embutidos).
- **Windows (cliente)**: Windows 10/11, PowerShell como administrador; não
  é necessário instalar o aplicativo Linux no Windows.
- **Impressora**: Elgin L42PRO FULL conectada por USB na máquina Linux,
  com luz verde acesa.

## Início rápido

### Linux

```bash
# Instalar (uma vez)
bash instalar_l42pro_mint.sh

# Abrir a interface gráfica
l42-gui

# Linha de comando
l42 detect
l42 --help

# Compartilhar a impressora na rede (para o Windows)
sudo l42-rede on
l42-rede status
```

### Windows

Copie a pasta `platform/windows/` para o Windows, abra o **PowerShell como
administrador**, entre na pasta e rode:

```powershell
powershell -ExecutionPolicy Bypass -File .\instalar_impressora_rede.ps1 -Servidor 192.168.1.22
```

Troque `192.168.1.22` pelo IP da máquina Linux (veja o passo a passo
completo em [Instalação no Windows](instalacao-windows.md)).

## Fotos das telas

| Layout (designer) | Calibrar |
|---|---|
| ![Layout](images/tela-layout.png) | ![Calibrar](images/tela-calibrar.png) |
| **Etiqueta de teste** | **Status** |
| ![Etiqueta de teste](images/tela-teste.png) | ![Status](images/tela-status.png) |
| **Fila de impressão** | **Firmware** |
| ![Fila de impressão](images/tela-fila.png) | ![Firmware](images/tela-firmware.png) |

Cada tela tem explicação passo a passo em [Aplicação](aplicacao.md).

## Estrutura do projeto

```
elgin/                 Pacote Python (interface, linguagens, transporte, servicos)
elgin/l42fw/           Protocolo de firmware (backup, flash, CLI)
platform/windows/      Scripts PowerShell para o cliente Windows
platform/wsd/          Serviço WSD para descoberta no Windows
scripts/instalacao/    Instaladores, desinstalador e atalhos .desktop
scripts/rede/          Scripts auxiliares de compartilhamento
scripts/servico/       Serviço de fundo (watcher, unit systemd e instalador)
docs/                  Documentação MkDocs Material (esta pasta)
docs/images/           Capturas de tela usadas na documentação
mkdocs.yml             Configuração do site (tema, extensões, navegação)
requirements-docs.txt  Dependências para gerar a documentação
dist/                  Pacotes .deb, .tar.gz e instalador autocontido
packaging/             Scripts de build dos pacotes
tests/                 Testes pytest
main.py / gui.py       Pontos de entrada da CLI e da interface gráfica
```

## Gerar a documentação localmente

O site usa [MkDocs Material](https://squidfunk.github.io/mkdocs-material/):

```bash
pip install -r requirements-docs.txt
mkdocs serve
```

Depois abra `http://127.0.0.1:8000/` no navegador. Para gerar o site
estático em `site/`: `mkdocs build`.

## Referências

- Manual do Usuário Elgin L42 PRO FULL (calibração pelo botão FEED,
  tipos de etiqueta, linguagens).
- Zebra ZPL II / EPL Programming Guides; TSC TSPL/TSPL2.
- [Referência completa do projeto](referencia.md).
