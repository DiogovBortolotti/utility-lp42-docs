# Aplicação

O aplicativo `elgin` reúne a interface gráfica, a linha de comando e os
serviços de apoio para a Elgin L42PRO FULL.

## Vídeo passo a passo do aplicativo

<video controls preload="metadata" poster="../images/apresentacao-poster.png" width="100%">
  <source src="../media/apresentacao.mp4" type="video/mp4">
  Seu navegador não reproduz vídeo MP4 — <a href="../media/apresentacao.mp4">baixe o vídeo do aplicativo (34 s, 1280×720)</a>.
</video>

*Vídeo de 34 s com legendas e marcações percorrendo o aplicativo: **Layout**
(inserir texto, editar propriedades e aplicar), **Principal**, **Calibrar**,
**Etiqueta de teste** (Ver comando ZPL + Imprimir), **Status** (Detectar
agora), **Fila de impressão** e **Firmware**.*

## Antes de começar (checklist)

Faça isto **antes de clicar em qualquer botão**:

1. A impressora está **ligada** (botão atrás/direita) e com a **luz verde acesa**.
2. O **cabo USB** está conectado direto no computador Linux (sem hub, de preferência).
3. Há **etiqueta carregada** e a tampa está **fechada**.
4. O pacote foi instalado (veja [Instalação no Linux](instalacao-linux.md)).

## Como abrir

No **Linux Mint**, abra pelo menu:

1. Clique no botão **Menu** (canto inferior esquerdo).
2. Digite `Utility LP42`.
3. Clique no ícone **Utility LP42**.

Ou, no **Terminal** (`Ctrl+Alt+T`):

```bash
l42-gui
```

Também funciona com `python3 gui.py` / `python3 main.py gui` (dentro da pasta
do projeto). Sem argumentos, `python3 main.py` abre um menu interativo.

![Tela Principal](images/tela-principal.png)

*Figura 1 — Janela principal. As abas ficam no topo; o painel **Log** fica
embaixo e o botão **Diagnóstico** na barra de status (rodapé).*

### As 7 abas

| Aba | Para que serve |
|---|---|
| **Layout** | Desenhar a etiqueta (texto, barras, QR, forma, data) e imprimir. |
| **Principal** | Tela inicial: resumo e atalhos para as outras abas. |
| **Calibrar** | Calibrar o sensor, medidas da etiqueta, posição e ajustes. |
| **Etiqueta de teste** | Imprimir uma etiqueta de teste, enviar arquivo e opções extras. |
| **Status** | Ler a impressora, detectar, consultar, reiniciar e configurar driver/rede. |
| **Fila de impressão** | Ver e controlar os trabalhos pendentes do CUPS. |
| **Firmware** | Ler versão, validar e aplicar atualização de firmware. |

## Primeiro uso em 5 minutos (faça nesta ordem)

1. Clique na aba **Status**.
2. Clique no botão laranja **Detectar agora**.
3. Confira em **Detecção** se aparecem os três chips: **Impressora**,
   **CUPS** e **Fila**.
4. Clique na aba **Calibrar**.
5. Clique no botão laranja **Calibrar automaticamente**. A impressora vai
   puxar algumas etiquetas para medir o sensor.
6. Confira em **Ajustes** a **Intensidade** (comece com `10`) e o **Tipo de
   etiqueta** (normalmente **Gap transmissivo**). Clique em **Aplicar
   ajustes**.
7. Clique na aba **Etiqueta de teste** e depois no botão laranja
   **Imprimir**. A etiqueta deve sair impressa.

Se a etiqueta sair em branco, clara demais ou o sensor não reconhecer o
tamanho, veja as seções **Calibrar** e **Solução de problemas** abaixo.

## Layout (designer de etiquetas)

![Tela Layout](images/tela-layout.png)

*Figura 2 — Editor de etiquetas: ferramentas à esquerda, etiqueta no centro
e propriedades à direita.*

O desenho é salvo em JSON em `~/.config/elgin/labels/` (ou no caminho
escolhido em **Salvar**).

### Passo a passo para montar uma etiqueta

1. Na **Caixa de ferramentas (esquerda)**, em **Arquivo**:
   - **Novo** — começa uma etiqueta em branco.
   - **Abrir** — abre uma etiqueta `.json` salva.
   - **Salvar** — grava a etiqueta atual.
   - **Imprimir** — envia a etiqueta para a impressora.
2. Em **Inserir**, clique no elemento que você quer adicionar:
   - **Texto** — texto simples;
   - **Barras** — código de barras Code 128;
   - **QR** — QR Code;
   - **Forma** — retângulo/moldura;
   - **Data** — data de hoje (`dd/mm/aaaa`).
3. O elemento aparece selecionado no **canvas (centro)**. Clique nele para
   selecionar (ou arraste para mover).
4. No painel **Propriedades (direita)**, preencha:
   - **Valor**: o texto do elemento;
   - **X (mm)** e **Y (mm)**: posição na etiqueta (a partir do canto superior esquerdo);
   - **Altura (mm)** e **Largura (mm)**: tamanho do elemento.
5. Clique em **Aplicar** para confirmar as alterações do elemento.
6. Para mudar o nome da etiqueta: digite em **Etiqueta** e clique em
   **Renomear etiqueta**.
7. Para remover o elemento selecionado: clique em **Remover** (ou tecla
   `Delete`).
8. Em **Ver**:
   - **Visualizar** — abre a prévia da etiqueta (e permite colar ZPL/EPL
     em **Desenhar**);
   - **Código** — mostra o comando ZPL gerado.

**Rodinha do mouse** = zoom (50% a 400%). A grade é de 5 mm.

### Atalhos

| Tecla | Ação |
|---|---|
| `Ctrl+N` | Nova etiqueta |
| `Ctrl+A` | Abrir etiqueta |
| `Ctrl+S` | Salvar etiqueta |
| `Ctrl+P` | Imprimir etiqueta |
| `Ctrl+D` | Abrir diagnóstico |
| `Ctrl+Z` / `Ctrl+Y` | Desfazer / refazer |
| `Delete` | Remover elemento selecionado |

## Principal (Início)

![Tela Principal](images/tela-principal.png)

*Figura 3 — Tela inicial com resumo e atalhos.*

1. Em **Resumo**, veja se a impressora está conectada e quantos jobs estão
   pendentes na fila.
2. Em **Atalhos**, clique no botão da função que você quer abrir:

| Botão | Abre a aba | Usado para |
|---|---|---|
| **Fila de impressão** | Fila de impressão | Ver/controlar jobs pendentes |
| **Status** | Status | Estado da impressora e leituras |
| **Calibrar** | Calibrar | Calibrar o sensor |
| **Etiqueta de teste** | Etiqueta de teste | Testar a impressão |
| **Firmware** | Firmware | Atualizar o firmware |

## Calibrar

![Tela Calibrar](images/tela-calibrar.png)

*Figura 4 — Calibração automática, manual, posição e ajustes (a tela rola
para baixo para mostrar os blocos de baixo).*

### Calibração automática (recomendada no primeiro uso)

1. Coloque a bobina de etiquetas na impressora e feche a tampa.
2. Clique em **Calibrar automaticamente**.
3. Aguarde a impressora puxar algumas etiquetas e parar.
4. Clique em **Etiqueta de teste** → **Imprimir** para conferir se o tamanho
   ficou certo.

### Calibração manual (quando você sabe as medidas)

1. Preencha **Largura (mm)**, **Altura (mm)** e **Gap (mm)** com as medidas
   da sua etiqueta (exemplo: `50`, `30`, `2`).
2. Clique em **Salvar medidas**.
3. O app grava as medidas na impressora (protocolo de fabricante), no
   config local e atualiza a aba **Etiqueta de teste**.
4. Faça um teste em **Etiqueta de teste** → **Imprimir**.

### Posição da etiqueta

Use quando a impressão sai deslocada para cima/baixo/lado:

1. Em **Horizontal** e **Vertical**, informe o ajuste em **pontos**
   (**8 pontos = 1 mm**). Valores negativos deslocam para o lado oposto.
2. Clique em **Salvar posição** (grava no config local e na impressora).
3. Clique em **Testar posição** para imprimir uma etiqueta deslocada de teste.
4. Ajuste de novo até ficar centralizado.

### Ajustes

1. Em **Intensidade**, escolha um valor de `0` a `30` (o padrão `10` costuma
   funcionar; aumente se sair claro, diminua se sair borrado/escuro).
2. Em **Tipo de etiqueta**, escolha:
   - **Gap transmissivo** — etiqueta normal com espaço entre etiquetas;
   - **Tarja preta** — etiqueta com marca preta atrás.
3. Clique em **Aplicar ajustes**.
4. O app envia os comandos, salva localmente e grava na memória da
   impressora (assim a configuração não se perde ao desligar).

!!! warning "Importante"
    Os ajustes são sempre enviados em ZPL, mesmo que a linguagem
    selecionada seja EPL ou TSPL. Isso é normal.

## Etiqueta de teste

![Tela Etiqueta de teste](images/tela-teste.png)

*Figura 5 — Medidas, texto, comando gerado, envio de arquivo e opções extras.*

### Imprimir uma etiqueta de teste

1. Confira **Largura (mm)**, **Altura (mm)** e **Gap (mm)** (eles vêm da
   calibração; mudar aqui não altera a impressora).
2. Em **Cópias**, escolha quantas (use `1` para testar).
3. Em **Texto da etiqueta**, digite o texto que deve sair (exemplo:
   `Teste ZPL ção`, para testar acentos).
4. Clique em **Ver comando** para conferir o comando gerado em **Comando
   gerado** (não imprime nada ainda).
5. Clique em **Imprimir**. A etiqueta sai com texto, borda, código de barras
   Code 128 e QR Code.
6. Para guardar o comando num arquivo: clique em **Salvar comando...**.

A impressão de teste usa a **intensidade** e os **deslocamentos** salvos e
as **medidas da calibração**.

### Enviar um arquivo de comandos

1. No bloco **Enviar arquivo**, clique em **Escolher arquivo...**.
2. Selecione o arquivo (`.zpl`, `.epl`, `.tspl` ou `.txt`).
3. Clique em **Enviar**.
4. Acompanhe o resultado no painel **Log** (embaixo).

### Outras opções de impressão

No bloco **Outras opções de impressão** existem variações de diagnóstico:

- **Imprimir ZPL simples (USB)** — envia um ZPL simples direto pelo USB;
- **Imprimir EPL2 (USB direto)** — envia um EPL2 direto pelo USB.

Use-as apenas para diagnosticar quando a impressão normal falhar.

## Status

![Tela Status](images/tela-status.png)

*Figura 6 — Leituras, detecção, consulta e agendamento (role para baixo para
ver **Driver e rede** e **Informações da impressora**).*

### Ler o estado da impressora

1. Abra a aba **Status**.
2. Em **Leituras** (atualizado a cada 2 s), confira:
   - **Impressora** — modelo e serial (ou "não respondeu");
   - **Conexão** — estado USB;
   - **Fila** — fila do CUPS;
   - **Último envio** — resultado do último comando.
3. Em **Detecção**, clique em **Detectar agora**. Devem aparecer os chips
   **Impressora**, **CUPS** e **Fila** e, abaixo, o relatório com USB e
   filas do CUPS.
4. Em **Consulta**:
   - **Consultar** — lê o status agora;
   - **Reiniciar** — software reset (use se a impressora travar);
   - **Reconectar** — reconecta o USB (equivale a tirar e pôr o cabo;
     precisa de permissão de administrador).
5. Em **Informações da impressora** (rodando a tela para baixo): modelo,
   serial, fila, serviço, última leitura e firmware (somente leitura).

### Driver e rede

Role a aba **Status** até o bloco **Driver e rede**:

- **Instalar driver oficial** / **Remover driver** — instala ou remove o
  driver Elgin no CUPS;
- **Criar fila oficial** — cria a fila `l42pro` com o driver oficial;
- **Instalar rede** / **Remover rede** — liga/desliga o compartilhamento
  para o Windows (faz o mesmo que `sudo l42-rede on|off`);
- **Renomear impressora** — digite o novo nome e clique em **Renomear**
  (a fila do CUPS é recriada com o novo nome).

No lado direito de **Driver e rede** fica o card **Desinstalação**, com duas
opções:

- **1 — Desinstalar o Utility LP42** — automático, remove aplicativo,
  driver, filas, atalhos, serviço e compartilhamento, preservando
  configurações;
- **2 — Remover só o compartilhamento de rede** — equivalente a
  `sudo l42-rede off`, mantém app, driver e impressão USB.

![Card Desinstalação no Status](images/status-desinstalacao.png)

*Figura 6.1 — Card **Desinstalação** com as opções 1 e 2.*

Na pasta `dist/`/pendrive também existem os atalhos de duplo clique
**Instalar driver L42PRO** e **Desinstalar Utility LP42** — veja
[Manual de desinstalação](manual-desinstalacao.md) e
[Instalação no Linux](instalacao-linux.md#desinstalar).

### Agendamento e serviço

1. Em **Calibrar a cada**, escolha de quantos em quantos **dias** a
   calibração automática será feita.
2. Em **A partir de:**, informe a data de início no formato `AAAA-MM-DD`
   (exemplo: `2026-12-23`).
3. Clique em **Salvar agendamento**.
4. Clique em **Instalar serviço** para o serviço de fundo executar o
   agendamento. Para desligar, clique em **Remover serviço**.

## Fila de impressão

![Tela Fila de impressão](images/tela-fila.png)

*Figura 7 — Jobs pendentes e botões de controle.*

1. Clique em **Atualizar** para reler a fila.
2. A tabela mostra **ID**, **Dono**, **Tamanho** e **Criado**. Se estiver
   vazia, aparece "Nenhum job pendente na fila".
3. Clique em uma linha para selecionar o job e use os botões:
   - **Congelar fila** — pausa a fila inteira;
   - **Descongelar** — volta a processar a fila;
   - **Segurar job** — impede o job selecionado de imprimir;
   - **Liberar job** — libera o job segurado;
   - **Excluir job** — apaga o job selecionado;
   - **Limpar fila** — remove todos os jobs.

Nenhum desses botões mexe no hardware da impressora.

## Firmware

![Tela Firmware](images/tela-firmware.png)

*Figura 8 — Impressora, versão instalada, atualização e backup.*

1. Em **Impressora**, clique em **Atualizar lista**. O campo mostra os
   dispositivos encontrados (exemplo: `bus 1 device 2 | ELGIN L42PRO FULL |
   201500000001 | FW V10.02.93D`).
2. Em **Versão instalada**, confira a versão lida do equipamento.
3. Em **Atualizar firmware**:
   - clique em **Anexar arquivo...** e escolha o pacote `.ext4`;
   - clique em **Validar** — deve aparecer "OK: sem bloqueios para a atualização.";
   - clique em **Testar envio** (dry-run) — simula sem gravar nada;
   - clique em **Aplicar atualização** — **não desligue a impressora nem
     tire o cabo USB**. A janela de progresso mostra o andamento e a
     impressora reinicia sozinha ao final.
4. Em **Backup**, clique em **Fazer backup...** para salvar identidade,
   status, versão e configurações antes de atualizar.

O backup automático da atualização fica em
`~/.local/state/elgin/backups/`.

!!! note "Pacote de firmware"
    O pacote `.ext4` não é distribuído no projeto. Coloque-o em
    `~/.local/share/elgin/firmware/` (ou anexe pelo botão **Anexar arquivo...**).

## Linha de comando (`l42`)

```bash
l42 detect
l42 calibrate --lang zpl --width-mm 50 --height-mm 30 --gap-mm 2
l42 test --lang zpl --width-mm 50 --height-mm 30 --text "Teste"
l42 raw comandos.txt
l42 status --backend pyusb
l42 retomar          # envia ~PS (sai da pausa)
l42 reset-soft       # reset por software (~JR / ^@)
l42 reconnect        # reconecta o USB (equivale a replugar o cabo) — root
l42 reset            # reinicia o dispositivo USB
l42 diagnostico      # relatório USB (consultas, memória, transports)
l42 gui              # abre a interface gráfica
```

Opções globais (antes ou depois do subcomando):

| Opção | Padrão | Descrição |
|---|---|---|
| `--lang {zpl,epl,tspl}` | `zpl` | linguagem de impressão |
| `--backend {auto,cups,lp,pyusb}` | `auto` | caminho de envio |
| `--dry-run` | desligado | mostra os comandos sem enviar |
| `--save-file ARQUIVO` | — | grava os comandos gerados |
| `--queue NOME` | `elgin` | fila CUPS (em `auto`, pode escolher uma equivalente que aceite jobs) |
| `--dpi {203,300}` | `203` | resolução usada nos cálculos |

## Configuração local

Arquivo `~/.config/elgin/config.json` (criado conforme o uso):

| Chave | Uso |
|---|---|
| `fila` | nome da fila CUPS escolhida/renomeada |
| `offset_x`, `offset_y` | deslocamento salvo (pontos) |
| `intensidade` | intensidade salva (0–30) |
| `cal_largura`, `cal_altura`, `cal_gap` | medidas da última calibração manual |
| `calibracao` | agendamento (`dias`, `inicio`) |

O watcher grava o estado em `~/.local/state/elgin/watcher.json` e os
backups de firmware ficam em `~/.local/state/elgin/backups/`.

## Rede e compartilhamento

```bash
sudo l42-rede on       # instala CUPS/IPP + Samba + RAW 9100 + WSD + firewall
sudo l42-rede off      # remove o compartilhamento
l42-rede status        # estado atual
sudo l42-renomear-rede "Novo Nome"
```

Veja [Instalação no Windows](instalacao-windows.md) para o passo a passo no
lado do Windows.

## Solução de problemas comuns

| Problema | O que fazer |
|---|---|
| **LED verde piscando** | Impressora em pausa: use **Retomar impressão** (`l42 retomar`) ou pressione o FEED. Se voltar a pausar, verifique se o tipo de mídia não está em Peel-Off. |
| **Fila do CUPS parada** (aceita job e não imprime) | No terminal: `lpadmin -p elgin -E && accept elgin` depois de `cancel -a elgin`. |
| **USB travado** (EIO/timeout) | Use **Reconectar USB** (`l42 reconnect`) ou desligue a impressora no botão por 30 s. |
| **Etiqueta sai em branco** | Aumente a **Intensidade** em **Calibrar → Ajustes** (`Aplicar ajustes`). Confira se a etiqueta está com o lado térmico para cima. |
| **Etiqueta sai clara/borrada** | Aumente a intensidade; confira se a etiqueta não está úmida ou fora do tipo (Gap/Tarja preta). |
| **Impressão sai deslocada** | Ajuste **Posição da etiqueta** (Horizontal/Vertical) e clique em **Salvar posição**. |
| **Tamanho errado / não para no gap** | Faça **Calibrar automaticamente** ou informe as medidas em **Calibração manual** e clique em **Salvar medidas**. |
| **Acentos errados** | ZPL/TSPL usam UTF-8; EPL2 usa Windows 1252. |
| **Ver o que deu errado** | Abra o painel **Log** e rode no terminal `l42 detect` e `l42 diagnostico`. |
| **Firmware "Aplicar" travou** | Não desligue. Espere a janela de progresso; se a impressora reiniciar sem responder, aguarde 30 s e clique em **Atualizar lista**. |

Referência completa e detalhes históricos:
[Referência completa do projeto](referencia.md).
