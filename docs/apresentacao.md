# Apresentação

Aplicativo e utilitários para a impressora **Elgin L42PRO FULL** no Linux, com compartilhamento para computadores Windows e outras máquinas Linux.

![Demonstração do aplicativo](images/demo.gif)

*Navegação pelas telas do aplicativo com a impressora L42PRO FULL conectada.*

## Vídeo

<video controls preload="metadata" poster="../images/apresentacao-poster.png" width="100%">
  <source src="../media/apresentacao.mp4" type="video/mp4">
  Seu navegador não reproduz vídeo MP4 — <a href="../media/apresentacao.mp4">baixe o vídeo (34 s, 1280×720)</a>.
</video>

*Vídeo de 34 s em 1280×720, com legendas e destaques nos campos e botões: designer de etiquetas com edição de texto, Etiqueta de teste (comando ZPL e impressão), Status com detecção da impressora, Fila de impressão e Firmware.*

## O que é

O **elgin** (L42PRO Tools 4.0.0) reúne interface gráfica, linha de comando, driver oficial, compartilhamento Linux → Windows e atualização de firmware em um pacote que pode ser instalado sem internet.

- **Interface gráfica** (`l42-gui` / ELGIN Label Designer) com editor de etiquetas, calibração, ajustes, fila de impressão, diagnóstico e firmware.
- **Linha de comando** (`l42`) para automação e scripts.
- **Driver oficial da Elgin** (PPD `l42profull.ppd` + filtro `raster-zpl`) instalável junto com o aplicativo.
- **Compartilhamento em rede** por RAW 9100, IPP/CUPS, Samba e WSD.
- **Firmware** com leitura de versão, validação, atualização e backup automático em `~/.local/state/elgin/backups/`.
- **Impressão em ZPL, EPL2 e TSPL**, em 203 ou 300 dpi.

## Recursos

|  |  |
|---|---|
| **Designer de etiquetas** — texto, Code 128, QR Code, formas e data | **Calibração e ajustes** — automática, manual, posição e intensidade |
| <img src="images/tela-layout.png" alt="Layout"> | <img src="images/tela-calibrar.png" alt="Calibrar"> |
| **Etiqueta de teste** — prévia do comando, impressão e envio de arquivo | **Status e diagnóstico** — USB, fila, CUPS, driver e rede |
| <img src="images/tela-teste.png" alt="Etiqueta de teste"> | <img src="images/tela-status.png" alt="Status"> |
| **Fila de impressão** — congelar, segurar, liberar e excluir jobs | **Firmware** — versão instalada, validação, envio e backup |
| <img src="images/tela-fila.png" alt="Fila de impressão"> | <img src="images/tela-firmware.png" alt="Firmware"> |

## Como funciona

1. **Instalação** — o instalador offline `instalar_l42pro_mint.sh` (ou o `.deb`) inclui dependências, driver oficial e aplicativo.
2. **Calibração e testes** — calibração automática ou manual, ajustes de intensidade e posição, e etiqueta de teste com prévia.
3. **Impressão** — pelo designer, pela CLI (`l42`) ou por qualquer programa pela fila `l42pro`.
4. **Compartilhamento** — `sudo l42-rede on` publica a impressora para Windows e outras máquinas Linux na rede local.
5. **Firmware** — validação do pacote `.ext4`, teste de envio e aplicação com backup automático.

## Estrutura

```text
                    Máquina Linux (servidor da impressora)
                 ┌──────────────────────────────────────────┐
                 │  ELGIN Label Designer  ·  CLI l42  ·  l42fw │
                 │  Driver oficial (PPD + raster-zpl) · CUPS   │
                 └───────────────┬──────────────────────────┘
                                 │ USB (20d1:0700)
                        Elgin L42PRO FULL
                                 │
     Rede local ─────────────────┼───────────────────────────
     RAW 9100 · IPP/CUPS 631 · Samba 445 · WSD
           │                                      │
     Windows (cliente)                   Outra máquina Linux
     porta TCP 9100 / Generic            `lp -h IP:631 -d l42pro`
     Text Only · scripts prontos         fila IPP ou `socket://IP:9100`
```

## Validação

- **Impressora real** (Elgin L42PRO FULL, firmware `V10.02.93D`) no Linux Mint 22.3: telas, calibração, ajustes persistentes, impressão e firmware.
- **Cliente Windows** em VM: instalação por script, fila `L42PRO FULL`, testes EPL2/ZPL e utilitário oficial Elgin.
- **Cliente Linux** em VM: impressão via IPP/CUPS (`lp -h`, fila `everywhere`), RAW 9100 e fila `socket://`.
- **Testes automatizados** (`pytest`) cobrindo geração ZPL/EPL2/TSPL, configurações, interface gráfica, scripts de instalação/desinstalação, empacotamento e protocolo de firmware.

## Comece agora

- [Instalação no Linux](instalacao-linux.md) — instalador offline e atalhos.
- [Manual de instalação](manual-instalacao.md) — Linux que imprime e compartilha, Windows cliente e outra máquina Linux.
- [Manual de rede](manual-rede.md) — compartilhamento entre as 3 máquinas.
- [Aplicação](aplicacao.md) — passo a passo das telas.
- [Suporte técnico](suporte.md) — guia rápido.
- [Início da documentação](index.md).
