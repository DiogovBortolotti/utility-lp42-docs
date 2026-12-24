# elgin — Elgin L42PRO FULL

Ferramenta de linha de comando (Python 3) para **detectar**, **calibrar** e
**testar** a impressora térmica de etiquetas Elgin L42PRO FULL (USB
`20d1:0700`, serial `201500000001`), gerando comandos **ZPL**, **EPL2** e
**TSPL**.

Feita para o ambiente real: Fedora Linux, CUPS com fila raw, módulo `usblp`
desabilitado e um app externo (`l42-pro-setup`) que costuma travar a
impressora via usbfs.

## Sumário

- [Requisitos](#requisitos)
- [Instalação](#instalacao)
- [Uso](#uso)
  - [detect](#detect)
  - [calibrate](#calibrate)
  - [test](#test)
  - [raw](#raw)
  - [status](#status)
  - [Menu interativo](#menu-interativo)
- [Backends](#backends)
- [Calibração do sensor](#calibracao-do-sensor)
- [Status da impressora](#status-da-impressora)
- [Permissões: regra udev](#permissoes-regra-udev)
- [Fila do CUPS parada: aceita o job e não entrega](#fila-do-cups-parada-aceita-o-job-e-nao-entrega)
- [Diagnóstico de problemas](#diagnostico-de-problemas)
- [Testes](#testes)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Referências](#referencias)

## Requisitos

- Fedora Linux (funciona em qualquer distro com CUPS e Python 3.10+)
- Python 3.10 ou superior
- CUPS com uma fila raw para a impressora (já configurada: `elgin`)
- `pyusb` **opcional** — só é necessário para o backend `pyusb` (leitura de
  status). O modo `cups` funciona apenas com a biblioteca padrão.

## Instalação

```bash
git clone <este-repositorio> && cd elgin
python3 -m pip install -r requirements.txt   # opcional: apenas o pyusb
```

Não é preciso instalar nada para usar `--backend cups`.

## Uso

```bash
python3 main.py <comando> [opções]
```

Opções globais (aceitas antes ou depois do subcomando):

| Opção | Padrão | Descrição |
|-------|--------|-----------|
| `--lang {zpl,epl,tspl}` | `zpl` | linguagem de impressão |
| `--backend {auto,cups,lp,pyusb}` | `auto` | backend de envio |
| `--dry-run` | desligado | mostra os comandos sem enviar nada |
| `--save-file ARQUIVO` | — | grava os comandos gerados em arquivo |
| `--queue NOME` | `elgin` | fila CUPS a usar; sem valor explícito, o CUPS só mantém **uma** fila ativa por device URI, então a ferramenta usa a fila equivalente que aceita jobs (avisa qual usou) |
| `--dpi {203,300}` | `203` | resolução usada no cálculo de pontos |

### detect

Mostra a impressora encontrada no USB, os processos que podem estar segurando
o dispositivo, o estado do CUPS e as filas.

```bash
python3 main.py detect
```

```
=== Impressora (USB) ===
Encontrada: ELGIN L42PRO FULL (VID 20D1, PID 0700)
Serial: 201500000001 | bus 3 device 17
Interface: classe 7 subclasse 1 protocolo 2

=== Processos que podem travar a impressora ===
Nenhum processo segurando a impressora.

=== CUPS ===
Agendador em execução.
  - elgin: NÃO aceita jobs [usb://ELGIN/L42PRO%20FULL?serial=201500000001]
  - L42PRO-FULL: aceita jobs [usb://ELGIN/L42PRO%20FULL?serial=201500000001]
```

O detector de processos equivale a `pgrep -f l42-pro-setup`, mas ignora o
próprio tool e o shell que o executou (sem falso positivo).

### calibrate

Pergunta (ou recebe) largura, altura e gap da etiqueta e executa a sequência
de calibração da linguagem escolhida.

```bash
python3 main.py calibrate --lang zpl --width-mm 50 --height-mm 30 --gap-mm 2
python3 main.py calibrate --lang epl          # pergunta as medidas
```

### test

Gera e imprime uma etiqueta de teste com texto, borda, código de barras
Code 128 e QR Code.

```bash
python3 main.py test --lang zpl --width-mm 50 --height-mm 30 --text "Teste ZPL ção"
python3 main.py test --lang epl --copies 2
python3 main.py test --lang tspl --dry-run     # só mostra os comandos
```

Com `--dry-run` nada é enviado e nada é gravado no CUPS:

```bash
python3 main.py test --dry-run --lang zpl --width-mm 50 --height-mm 30
```

```
^XA
^CI28
^PW400
^LL240
^FO12,12^GB376,216,2^FS
^FO24,24^A0N,20,20^FDTeste ZPL ção^FS
^BY2,2,60^FO24,148^BCN,60,Y,N,N^FDL42PROFULL^FS
^FO258,24^BQN,6,M^FDLA,https://exemplo.com/l42^FS
^PQ1
^XZ
```

### raw

Envia um arquivo de comandos qualquer (ZPL, EPL2 ou TSPL).

```bash
python3 main.py raw --queue L42PRO-FULL comandos.txt
```

### status

Consulta o status da impressora (`~HS` em ZPL, `UQ` em EPL2). Exige um backend
com leitura (`pyusb`); com `cups` o CUPS não devolve a resposta da impressora e
a ferramenta avisa isso.

```bash
python3 main.py status --backend pyusb
```

### Menu interativo

Sem argumentos, a ferramenta abre um menu:

```bash
python3 main.py
```

## Tela gráfica (tkinter)

Para quem prefere não usar a linha de comando:

```bash
python3 gui.py          # ou: python3 main.py gui
```

A janela tem uma barra de opções no topo — **Linguagem** e **DPI** sempre
visíveis; **Backend** e **Fila CUPS** ficam na seção recolhível **Avançado**
(marque a caixa para abrir). Um resumo à direita (`auto · fila automática ·
203 dpi`) mostra os três valores o tempo todo — com a fila vazia o CUPS escolhe
a fila sozinho. Abaixo, a barra de **Ações** e cinco abas:

| Aba | O que faz |
|-----|-----------|
| **Detectar** | mostra a impressora no USB, os processos que a travam, as filas do CUPS e os avisos; três **chips** de status (Impressora · CUPS · Fila) ficam no topo do cartão. Uma fila do CUPS **parada** aparece em vermelho, com o aviso de como reativar |
| **Calibrar** | calibra o sensor de mídia e aplica a geometria; tem "Ver comandos" e o **roteiro de calibração do manual oficial** (com os 5 modos do botão FEED) |
| **Etiqueta de teste** | gera a etiqueta (preview do comando), imprime e salva o arquivo; tem **5 botões de variação** (ZPL via CUPS, ZPL via USB direto, ZPL simples, EPL2 via USB, TSPL via USB) para isolar onde a impressora trava |
| **Enviar arquivo** | envia um arquivo de comandos qualquer |
| **Status** | painel de **leituras ao vivo** (a cada 2 s): identidade da impressora (diz se está conectada), byte de estado do USB, estado da fila do CUPS e o último envio com o tempo que levou. Quando algo não responde, diz **"não respondeu"**. O botão "Consultar status" continua disponível. Tem também o card **"Driver oficial e compartilhamento"**, que instala o driver da Elgin, cria a fila oficial e ativa o compartilhamento pela rede |

O painel de **log** fica na base, com carimbo de hora e **cor por severidade**:
informativo em preto, `Aviso` em âmbar, `Erro`/`ATENÇÃO` em vermelho. O trabalho
pesado roda em thread, então a interface não congela durante a impressão.

O botão **Reiniciar (soft)** pede confirmação antes de agir — ele zera a
calibração do sensor e a configuração da impressora. Os demais botões agem
direto.

> A tela precisa de um display (`DISPLAY` configurado). Em sessão Wayland ela
> aparece normalmente; em servidor sem X, use a CLI.
>
> **Nota de desempenho:** a abertura lenta da janela **não** era culpa dos
> widgets `ttk`. Era o **ibus (XIM)**: com `XMODIFIERS='@im=ibus'` cada widget
> `ttk` espera ~200 ms por ele, e a janela levava **~29 s** para aparecer. A
> `gui.evitar_xim_lento()` limpa `XMODIFIERS` antes do primeiro `tk.Tk()` e a
> abertura cai para **~0,4 s** (medido aqui, numa tela de 192 dpi com a janela
> em 2211x1574). Para **manter** o ibus — necessário se você digita no campo de
> texto — rode com `L42_KEEP_IM=1`; sem esse override a janela volta a ser
> lenta. A nota também aparece no log da própria janela.

## LED verde piscando = impressora em PAUSA (o problema mais comum)

Pelo manual da Elgin, `LED verde piscando + etiqueta apagada + ribbon apagado`
significa **"Impressora em Pausa"** (ou esperando a etiqueta ser removida de um
acessório Peel-Off). Em pausa a impressora **aceita os dados e não executa
nada** — parece travada, mas está só pausada.

**Retomar por comando** (o documento do ZPL: `~PS` — *Print Start* — "causes a
printer in Pause Mode to resume printing"):

```bash
python3 main.py retomar                 # manda ~PS
```

Na tela: botão **Retomar impressão** na barra de ações. O `test`, `calibrate`
e o botão **Imprimir** já enviam `~PS` antes de cada job — então, se a
impressora estiver pausada, a ferramenta a retoma sozinha.

> **Esta foi a causa dos episódios de "impressora travada"** deste projeto: a
> impressora estava em PAUSA, e nenhum dado imprime enquanto ela está assim.
> Depois de implementar o `~PS` automático, 5 etiquetas seguidas (3 por USB
> direto e 2 pelo CUPS) saíram sem intervenção.

Também é possível retomar pelo painel: um toque curto no **FEED**
(guia rápido: *"FEED: entra/sai do modo de pausa"*).

Se ela **imprime uma etiqueta e volta a pausar**, o modo de impressão pode estar
em Peel-Off (espera a etiqueta ser removida). O modo correto para rolo comum é
Tear-Off:

```bash
echo '^XA^MMT^JUS^XZ' > /tmp/tearoff.zpl
python3 main.py raw --backend pyusb /tmp/tearoff.zpl
```

### Os LEDs (manual oficial, capítulo 6)

| LED | Significado |
|-----|-------------|
| verde aceso | impressora pronta |
| **verde piscando** | impressora em pausa, ou esperando a etiqueta ser removida (Peel-Off) |
| etiqueta vermelha | sem papel |
| ribbon laranja | sem ribbon |

### O botão FEED tem cinco modos (capítulo 5)

Segurar o botão FEED e soltar depois de um número de piscadas do LED verde:

| Piscadas | O que faz |
|----------|-----------|
| 1 | **auto-teste**: imprime as configurações internas da impressora |
| 2 | **calibração**: avança etiquetas para medir a altura e o gap |
| 3 | restaura a porta serial em 9600,n,8,1 |
| 4 | **reset de fábrica**: zera todas as configurações |
| 5 | **gráfico do sensor**: imprime o sinal elétrico do sensor de etiquetas |

O botão **Calibração automática** da tela faz o que é possível por software
(`~JC`, `^MF` + `^JUS`, e imprime a etiqueta de configuração `^HH`) — mas a
medição do gap é do **botão**, e o roteiro está na própria aba *Calibrar*.

> **Medido nesta máquina:** trocar o modo de mídia (`^MMT` Tear-Off, `^MMF`
> Gap, `^MMQ` Peel-Off) **não** muda o tempo que a impressora leva por job
> (8,1 s → 14,6 s em todos os modos). A hipótese de que o modo de mídia
> explicasse a lentidão **não se confirma** — o que muda o tempo é mandar
> um job só em vez de três.

## Enviar dois jobs seguidos: espere a impressora

A impressora leva ~1–2 s para imprimir um job **e trocar de linguagem**. Se o
próximo job for enviado antes disso, ele é simplesmente ignorado (parece que
"a segunda etiqueta não saiu"). O tool já cuida disso:

- **trava de arquivo**: uma impressão por vez, entre a CLI e a tela;
- **pausa mínima de 2 s** depois de cada etiqueta, dentro da trava;
- **`~PS` + limpeza de buffer** antes de cada job.

Se você enviar por conta própria (script), coloque uma espera:

```bash
$P '^XA^LL200^FO30,30^A0N,40,40^FDTESTE ZPL^FS^XZ'
sleep 3          # <-- sem isso, o job seguinte se perde
$P $'\nN\nq400\nQ200,24\nA30,30,0,3,1,1,N,"TESTE EPL"\nP1\n'
```

## A causa nº 1 de "aceita os dados e não imprime": job pendurado no CUPS

Medido nesta máquina, com o mesmo comando e o mesmo cabo:

| estado do CUPS | impressão pelo USB direto |
|---|---|
| **parado** (`sudo systemctl stop cups.socket cups`) | **funciona** |
| rodando **sem jobs pendentes** | **funciona** |
| rodando com **job preso** em "Enviando dados" | **não imprime** |

Quando um job fica preso (a impressora recusou um pacote e o CUPS reenvia para
sempre), o backend USB do CUPS **segura o dispositivo**; qualquer escrita
direta concorre com ele e a impressora para de executar.

**O tool detecta e avisa** antes de enviar pelo backend `pyusb`:

```
Erro: há job pendente no CUPS (L42PRO-FULL-285) segurando a impressora.
Cancele com: cancel -a <fila>  (ou pare o CUPS: sudo systemctl stop
cups.socket cups) e tente de novo.
```

Limpeza manual:

```bash
cancel -a L42PRO-FULL          # cancela os jobs presos da fila
sudo systemctl stop cups.socket cups    # ou para o CUPS enquanto usa o USB direto
# ... imprima ...
sudo systemctl start cups.socket cups   # e religa depois
```

## Quando a impressora trava (e como destravar)

Sintoma: a impressora **recusa tudo** — as escritas USB falham com
`Input/Output Error` (EIO) e nada é impresso, nem o auto-teste do botão FEED.
No Windows isso não acontece.

**Causa (medida nesta máquina):** o *endpoint* USB de saída fica em estado de
erro. Quem provoca: um **control transfer de fabricante** que a impressora não
aceita (é o que o `l42-pro-setup` faz — o kernel registra
`USBDEVFS_CONTROL failed ... ret -110` às 21:02, antes de qualquer uso do
tool). Uma vez nesse estado, a impressora recusa todo dado posterior.

**Recuperação:** um **reset do device USB** — que é o mesmo evento de
desconectar/reconectar o cabo, e o firmware da impressora se reinitialize:

```bash
sudo python3 main.py reconnect   # o caminho do software
# ou tire e recoloque o cabo USB
```

**O tool já faz isso sozinho:** o backend `pyusb` detecta a escrita que falha
com EIO/pipe/timeout, dá o reset do device, reabre a interface e **reenvia o
comando**. No log da tela aparece:

```
Aviso: a impressora estava travada (endpoint USB em erro);
foi feito um reset do device e o comando foi reenviado.
```

Além disso, a ferramenta evita as causas que ela mesma pode provocar:
nunca envia control transfers de fabricante (só o diagnóstico faz isso, e
avisa), serializa as impressões e limpa o buffer antes de cada job.

## Diagnóstico: a impressora aceita os dados mas não imprime

Sintoma: o host envia o comando, a impressora **aceita** (ACK no bulk OUT) e
**nada é impresso** — nem as nossas etiquetas, nem o auto-teste interno dela
(botão FEED).

Rode o relatório:

```bash
python3 main.py diagnostico
```

Ele executa duas fases e diz o que concluir:

**Fase 1 — consultas e recuperações**

| teste | comando | o que revela |
|-------|---------|--------------|
| identificação | `~HI` | o firmware implementa canal de leitura? |
| memória | `~HM` | vazamento de memória (total, máximo, disponível) |
| etiqueta de configuração | `^HH` | auto-teste pelo host |
| cancelar pendências | `^JA` | limpa formato pela metade |
| recuperação de endpoint | `clear_halt` | endpoint em STALL |
| recuperação de interface | `set_configuration` | interface mal configurada |

**Fase 2 — outros transports**

| transporte | como |
|------------|------|
| fila CUPS alternativa | `ELGIN_L42_Pro` (PPD raw de EPL2, sem a camada PostScript) |
| usbfs puro | `USBDEVFS_SUBMITURB` — o mesmo mecanismo do `l42-pro-setup`, via `/dev/bus/usb/BBB/DDD` |

**Conclusão prática (medida nesta máquina):** os três transports (libusb,
CUPS e usbfs puro) entregam os dados à impressora, e ela não responde a
nada. O bloqueio é **interno à impressora** — e o único reset comprovado é
**desligar no botão por 30 s** (o botão, não o cabo: o cabo só reinicia o
controlador USB e não resolve).

Depois do power cycle, confira o material: ribbon passando **sobre** o
cabeçote (manual, cap. 7.3), cabeçote encaixado e sem papel travado.

### Por que a "calibração automática" precisa do botão FEED nesta impressora

O firmware da L42PRO FULL **tem** a calibração (`ManualMediaSensorCalibration`,
`IntoLearnMode`, e as chaves de configuração `CALIBRATION MEDIA POWER UP` /
`CALIBRATION HEAD CLOSE`), mas ela é acionada pelo botão FEED — o `key-app` do
firmware chama `IntoLearnMode` quando a tecla é pressionada.

O utilitário oficial da Elgin (`L42 Utility.exe`, no pacote "Driver L42 pro")
faz isso por um **protocolo textual de fabricante**, cujos verbos e parâmetros
foram extraídos do binário:

```
getval / setval   &V1
calibrate_sensor   factory_default   reset_printer   print_test_page
graph_sensor       dump_text          update_firmware
```

Esse canal **não respondeu** pelo USB no Linux. Foram testados 14
enquadramentos no endpoint bulk (`getval &V1 <chave>`, com e sem
prefixo de tamanho, com STX/ETX, `dump_text`) e um sweep de control
transfers de leitura: **nenhuma resposta**. O device tem uma interface
só, com dois endpoints bulk — não há interface de fabricante. O
utilitário oficial, aliás, fala pelo **libusb** (`hprtio.dll`), ou seja,
bulk — o que sugere que falta a **handshake** inicial, não o
transporte.

Então a calibração continua precisando do botão FEED nesta unidade. O
botão **Calibração automática** da tela faz o que é possível por software
(`~JC`, `^MF` + `^JUS` para calibrar no power-up) e orienta o
procedimento do painel, gravando a calibração com `^JUS` e imprimindo a
etiqueta de configuração (`^HH`) para conferência.

### "Tipo de Etiqueta": Gap (Transmissivo) — e o modo Contínuo silencioso

Do manual oficial (cap. 7.4), que o README antes não registrava:

- O **tipo de etiqueta** tem de ser **Gap (Transmissivo)** quando o sensor
  está encostado no lado esquerdo (padrão de fábrica), ou **Tarja Preta
  (Reflexivo)** se o sensor foi deslocado para a direita.
- **Se a calibração falhar, a impressora troca sozinha para "Contínuo"**
  — e nesse modo ela nunca mais encontra o gap, então o `~JC` deixa de
  calibrar sem dar erro. É o modo de falha silencioso mais provável do
  "não calibra".
- O sensor é móvel e de fábrica fica **totalmente encostado no lado
  esquerdo**, junto do guia lateral, sem folga.

O tipo de etiqueta **não é legível por software** nesta impressora: o
`~HS` não responde e o status USB (`GET_STATUS`) é um byte estático. A
única fonte é o rótulo de configuração (`^HH`), que a calibração já
imprime. Por isso a aba *Status* tem um campo para anotar o que está
escrito nele.

### Cap. 12.6 — calibração automática ao ligar

O manual descreve configurar **"Ação ao ligar" = Calibrar** (e
"Ação ao fechar a tampa"), para a impressora calibrar sozinha quando
liga. É o que o utilitário oficial mostra configurado nesta unidade.

## ELGIN Label Designer

A interface principal é um designer de etiquetas (substituiu as abas como
tela de entrada):

- **Barra superior** — `ELGIN Label Designer`, nome do documento e ações
  *Novo, Abrir, Salvar, Imprimir, Texto, Barras, QR, Forma, Visualizar,
  Diagnóstico*.
- **Caixa de ferramentas** (esquerda) — texto, código de barras Code 128,
  QR, forma e data. Clique para inserir no centro da etiqueta; arraste para
  posicionar.
- **Canvas** (centro) — grade de 5 mm e a etiqueta em branco nas medidas
  configuradas. Rodinha do mouse dá zoom (50–400%).
- **Propriedades** (direita) — valor, X, Y, altura e largura do elemento
  selecionado, em **mm** (a conversão para pontos é automática).
- **Barra de status** — medidas, zoom, quantidade de elementos e o botão
  **Diagnóstico**.

Salvar/Abrir guarda o desenho em JSON em
`~/.config/elgin/labels/`. **Visualizar** mostra o comando ZPL gerado a
partir do desenho (texto → `^FD`, barras → `^BC`, QR → `^BQ`, forma →
`^GB`). **Imprimir** envia pelo backend configurado (USB direto ou CUPS).

Atalhos: `Ctrl+N/A/S/P`, `Ctrl+D` (diagnóstico), `Ctrl+Z/Y` (desfazer/
refazer), `Delete` (remover elemento), rodinha (zoom).

### Diagnóstico

Tudo o que a versão anterior fazia continua disponível numa janela
separada, aberta pelo botão **Diagnóstico** ou `Ctrl+D`: fila de impressão,
detectar, calibração (com os ajustes de intensidade/offset e Gap/Tarja),
driver/compartilhamento/renomeação, agendamento, serviço, info e log.
Os módulos de motor (`backends`, `impressao`, `fila`, `ipp`, `instalador`,
`renomear`, `config`, `agendamento`) não mudaram.

## Gerenciamento pela tela (itens 1 a 8)

### 1. Reset de verdade

O firmware ignora `~JR`/`^@` (como ignora `~JC`). O botão **Reiniciar
(soft)** agora manda o comando, **verifica** se o device USB re-enumerou
e, se não, cai para o **reset do dispositivo USB** — o único que funciona
nesta impressora. O log diz qual método funcionou e para de fingir sucesso.

### 2 e 3. Ajustes e os dois tipos de calibração

A aba **Calibrar** tem:

- **Intensidade** (`^MD`, 0–30)
- **Offset X** (esquerda/direita, `^LS`, pontos) e **Offset Y** (cima/baixo,
  `^LH`, pontos) — **8 pontos = 1 mm**, valores negativos movem para
  esquerda/cima (manual oficial cap. 9)
- **Tipo de etiqueta**: `Gap (Transmissivo)` × `Tarja Preta (Reflexivo)` —
  os dois tipos do cap. 7.4. O modo **Contínuo** é a falha silenciosa: se
  a calibração falhar, a impressora troca sozinha e o `~JC` deixa de achar
  o gap.

São comandos **ZPL padrão**; este firmware pode ignorá-los. O botão **Ver
comandos** mostra exatamente o que será enviado para conferência.

### 4 e 5. Agendamento e serviço em segundo plano

```bash
./scripts/servico/instalar_servico.sh          # instala e inicia (systemd de usuário, sem root)
./scripts/servico/instalar_servico.sh --remover
```

O `l42-tool-watcher.py` fica rodando **escondido**: a cada 60 s grava um
heartbeat em `~/.local/state/elgin/watcher.json`, confere se a
impressora responde e roda a calibração agendada **uma vez por dia**.

O agendamento é um ciclo: **calibrar a cada X dias, começando na data Y**.
Quando o ciclo termina, a data Y continua como referência e ele recomeça
sozinho — não é preciso reconfigurar. Tudo na aba Status.

Abrir o executável (`python3 gui.py`) mostra a janela normalmente;
**fechar a janela não encerra o serviço** — ele continua por baixo dos
panos.

### 6. Informações da impressora

Painel **somente leitura**: modelo, serial e classe USB (via
`GET_DESCRIPTOR`), fila CUPS, estado do watcher e última leitura. A
impressora **não informa versão nem data de firmware** (`~HI` não responde)
— o painel diz isso explicitamente. **Nenhum contato com firmware.**

### 7. Fila de impressão estilo Windows

A aba Status mostra uma **tabela dos jobs pendentes** (ID, dono, tamanho,
criado), atualizada automaticamente, com botões para:

- **Congelar fila** / **Descongelar** (`cupsdisable`/`cupsenable`)
- **Segurar job** / **Liberar job** (`lp -i <id> -H hold|resume`)
- **Excluir job** (`cancel <id>`) e **Limpar fila** (`cancel -a <fila>`)

É o painel de testes: dá para congelar, inspecionar e excluir sem mexer
no hardware.

### 8. Compartilhar e renomear

O compartilhamento pela rede já está descrito em [Fila oficial e
compartilhamento](#fila-oficial-e-compartilhamento-pela-rede). O painel
também permite **renomear a impressora**: o CUPS 2.4 não tem rename no
`lpadmin` e a operação IPP exige senha de admin (401 até no socket local),
então a fila é **recriada** com o nome novo e a antiga removida. A
operação recusa se houver jobs pendentes (que seriam perdidos) e desfaz
em caso de falha. O nome novo fica em
`~/.config/elgin/config.json` e passa a ser usado por CLI e tela —
os **clientes da rede precisam ser reconfigurados** com o novo nome.

## Fila oficial e compartilhamento pela rede

### A fila oficial (`l42pro`)

A fila `elgin` é **raw**: o `elgin` manda ZPL cru para ela. Para imprimir
de **qualquer programa** (LibreOffice, PDF, PNG, código de barras), existe a
fila `l42pro`, com o **driver Linux oficial da Elgin** (PPD do L42PRO FULL +
filtro `raster-zpl`). As duas convivem no mesmo device.

O driver vem do [repositório oficial da Elgin](https://github.com/ElginDeveloperCommunity/Impressoras)
(`Impressoras de Etiqueta/Elgin/L42PRO FULL/Drivers/L42PRO FULL_linux_driver_v1.0.1.zip`)
e deve ser colocado localmente em `vendor/elgin-driver/`, que não é
versionado no Git, para a instalação ser offline e reprodutível. O driver
pertence à Elgin e não ao projeto; veja [Driver oficial (arquivos
locais)](driver-oficial.md) e `THIRD_PARTY_NOTICES.md` na raiz do
repositório.

Instalar (a tela faz isso pelo botão **"Instalar driver oficial"**, na aba
*Status*):

```bash
sudo ./scripts/instalacao/instalar_driver.sh --criar-fila
```

O serial usado no URI USB (`usb://ELGIN/L42PRO%20FULL?serial=...`) é lido
automaticamente do dispositivo; os exemplos acima mostram o serial de uma
unidade específica.

Depois, para imprimir de outro programa:

```bash
lp -d l42pro etiqueta.pdf
```

> O CUPS 2.4 avisou que **drivers baseados em PPD estão deprecados**
> (`Printer drivers are deprecated…`). O PPD da Elgin é de 2021 e
> **funciona**, mas a fila `l42pro` depende dele — a fila `elgin` (raw), que
> o `elgin` usa, não.

### Compartilhar pela rede

```bash
sudo ./scripts/rede/compartilhar_rede.sh
```

O script (idempotente, aceita `--dry-run`) faz quatro coisas:

1. **`Listen <ip>:631`** no `cupsd.conf` — sem isso o CUPS só escuta em
   `localhost` e nenhum outro computador conecta.
2. **`<Location />` com as redes privadas** (`192.168.0.0/16`, `10.0.0.0/8`,
   `172.16.0.0/12`). No CUPS 2.4 a diretiva `AllowRemotePrinters` **não
   existe mais**; com `Order allow,deny` e nenhum `Allow`, o cupsd só
   aceita quem é local — e a resposta é **403, sem nem tentar autenticar**
   (medido).
3. **Porta 631 liberada** no firewalld (permanente).
4. **Um usuário de sistema** (`l42print`, sem shell e sem diretório pessoal)
   para os clientes se autenticarem — o CUPS desta máquina autentica por
   **PAM**, então o usuário precisa existir no sistema (um
   `/etc/cups/passwd` seria ignorado).

No **outro** computador:

```bash
lpadmin -p l42pro -E -v ipp://192.168.1.22:631/printers/l42pro -u l42print
lp -d l42pro arquivo.pdf
```

O painel da tela mostra o IP e o comando prontos para copiar, e a senha do
usuário no momento em que o compartilhamento é ativado.

> **Não é impressão anônima**: quem imprimir precisa do usuário e da senha.
> Para revogar, apague o usuário (`userdel l42print`) e reative o
> compartilhamento.

> **Um detalhe do CUPS 2.4:** ao compartilhar a fila, o browse DNS-SD do
> próprio CUPS (`BrowseLocalProtocols dnssd`) encontra a fila compartilhada
> e cria uma segunda, `l42pro_fedora`, apontando para ela mesma via
> `ipps://`. Ela **não aceita jobs** e não aparece na lista da ferramenta
> (que lê os PPDs em disco). Some com `lpadmin -x l42pro_fedora` — mas volta
> no próximo restart do CUPS. É um artefato do DNS-SD, não da configuração.

## Backends

| Backend | Como envia | Leitura de status | Observações |
|---------|------------|-------------------|-------------|
| `cups` | `lp -d <fila> -o raw <arquivo>` | não | padrão; funciona só com a stdlib |
| `lp` | escrita direta em `/dev/usb/lp0` | não | exige o módulo `usblp` carregado |
| `pyusb` | libusb, com detach do driver do kernel | **sim** | exige `pyusb` e permissão no dispositivo |

No modo `auto` a ordem é **USB direto (pyusb) → cups → lp**, com uma
condição: o USB direto só vem **primeiro quando o device está livre** —
isto é, quando não há job pendente no CUPS e a impressora está enumerada.
Com job pendente, o próprio CUPS segura o dispositivo, e o caminho é
`cups → lp → pyusb`.

> **Por que o USB direto vem primeiro:** o backend USB do CUPS leva
> **exatamente 8,0 s** por job nesta impressora — ele espera um status que
> ela nunca muda. Pelo libusb o dado entra em **0,000 s**. A ordem
> automática troca os dois caminhos conforme o device está livre, e a
> tela deixa fixar um deles em *Avançado → Backend*.
>
> O modo `auto` é seguro porque o `pyusb` recusa abrir quando há job
> pendente no CUPS (o device estaria em uso) — o erro é explícito.

As escritas USB têm retry (3 tentativas) com tratamento de:

- `errno 110` (timeout) — a impressora não respondeu;
- `errno 16` (ocupado) — outro programa (ex.: `l42-pro-setup`) está usando o
  dispositivo;
- `errno 13` (permissão) — falta a regra udev (veja abaixo).

## Calibração do sensor

O sensor de etiquetas da L42PRO FULL é calibrado pelo **painel frontal**
(capítulo 7.4 do manual da Elgin): com as etiquetas instaladas, mantenha o
botão **FEED** pressionado até o LED verde piscar **2 vezes** e solte — a
impressora avança algumas etiquetas e mede a altura e o intervalo.

| Linguagem | O que a ferramenta envia | Observação |
|-----------|-------------------------|------------|
| ZPL | `~JC` (calibração) → `^PW`/`^LL` → `^JUS` (salva) | comando de host documentado pela Zebra |
| EPL2 | `UQ` (lê sensores) → `q`/`Q` → `UQ` (confere) | o EPL2 padrão **não** tem comando de host para calibrar; o AutoSense é feito pelo painel |
| TSPL | `AUTODETECT` → `SIZE`/`GAP` | `AUTODETECT` mede etiqueta e intervalo |

No EPL2 a sequência enviada está no dicionário `EPL_CALIBRATION_COMMANDS`
(no topo de `elgin/epl.py`) — edite-o se o firmware da sua impressora
aceitar um comando de host diferente.

**Linguagem da impressora:** a L42PRO FULL reconhece automaticamente PPLA /
PPLB / EPL / EPL2 / ZPL / ZPL2 nos dados recebidos, então normalmente basta
escolher a linguagem no comando.

## Status da impressora

- **ZPL** — `~HS` devolve três strings (`<STX>…<ETX>`) com os flags de papel,
  pausa, cabeçote, ribbon, modo de impressão e o comprimento medido da
  etiqueta (em pontos). A resposta é interpretada por `zpl.parse_status`.
- **EPL2** — `UQ` devolve a configuração linha a linha; a resposta é exibida
  como está (`epl.parse_status` também reconhece "sem papel", "cabeçote
  aberto", "pausa" e "sem ribbon" no texto).

> **Medido nesta máquina: o `~HS` não responde.** A classe USB Printer
> devolve o byte de estado (`GET_STATUS`), mas ele é **estático** — 0x18
> sempre, printing ou não. Por isso o comando `status` pode mostrar
> "tudo False" mesmo com a impressora ocupada: são os defaults, não uma
> leitura. A leitura **confiável** de que a impressora está conectada é
> o `GET_DESCRIPTOR` (identidade IEEE 1284: `MFG:ELGIN;MDL:L42PRO FULL;
> CLS:PRINTER;SN:…`), que a aba *Status* mostra a cada 2 s — e que diz
> "não respondeu" quando a impressora não está lá.

## Permissões: regra udev

Já existe uma regra nesta máquina (`/etc/udev/rules.d/99-l42-pro-printer.rules`)
com `MODE=0660 GROUP=lp`. Para acesso sem privilégios a **qualquer** usuário,
use `MODE=0666`:

```udev
# /etc/udev/rules.d/99-l42-pro-printer.rules
SUBSYSTEM=="usb", ATTR{idVendor}=="20d1", ATTR{idProduct}=="0700", MODE="0666", TAG+="uaccess"
```

```bash
sudo cp 99-l42-pro-printer.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Reinicie o CUPS depois da regra: `sudo systemctl restart cups`.

> Atenção: `MODE=0666` dá escrita no dispositivo a qualquer usuário da
> máquina. `MODE=0660 GROUP=lp` (com o usuário no grupo `lp`) é mais restrito
> e suficiente para o CUPS.

## Fila do CUPS parada: aceita o job e não entrega

Sintoma: a impressora **é detectada** no USB, o `lp` **não dá erro nenhum** e,
mesmo assim, **nada é impresso** — nem o rótulo de teste, nem a calibração.

A causa é a fila do CUPS estar **parada** (`printer-state=stopped`, motivo
`paused`). Nessa situação o CUPS continua aceitando jobs
(`printer-is-accepting-jobs=true`) porque a fila é `raw`, mas o agendador
**não os entrega** à impressora: eles ficam pendurados, segurando o
dispositivo USB.

Como verificar:

```bash
lpstat -p elgin -l          # "impressora elgin desabilitada" = fila parada
lpoptions -p elgin | grep -E "printer-state|state-reasons"
```

O detalhe que engana: quem só olha `printer-is-accepting-jobs` conclude que
"a fila aceita jobs" e que o problema é da impressora. O campo que conta é
`printer-state`.

Reativar:

```bash
lpadmin -p elgin -E          # habilita a impressora
accept elgin                 # volta a aceitar jobs (se houver)
cancel -a elgin              # descarta os jobs presos antes de religar
```

> **Ordem:** cancele os jobs pendentes **antes** de religar — senão a fila
> despeja todos eles de uma vez.

O tool já detecta esse estado: o `detect` avisa
`A(s) fila(s) … está(ão) PARADA(S) no CUPS`, a aba **Detectar** mostra a
fila em vermelho, e o envio pelo CUPS é **recusado** com a mensagem de como
reativar — em vez de aceitar o job em silêncio e não imprimir nada.

## Diagnóstico de problemas

| Sintoma | Causa provável | O que fazer |
|---------|----------------|-------------|
| "a impressora está enumerada no USB, mas NÃO responde a requisições USB (timeout)" | impressora desligada, cabo solto ou firmware travado | ligue a impressora, reconecte o cabo, confira o LED verde; se não resolver, reinicie o dispositivo no kernel:<br>`echo '3-4' \| sudo tee /sys/bus/usb/drivers/usb/unbind && sleep 2 && echo '3-4' \| sudo tee /sys/bus/usb/drivers/usb/bind` |
| "a fila CUPS 'elgin' está recusando jobs" | o CUPS marcou a fila como indisponível (impressora ocupada ou sem resposta) | use a fila que estiver aceitando jobs (veja `detect`) |
| a impressora é detectada, o `lp` não dá erro e **nada é impresso** (nem a calibração) | a **fila do CUPS está parada** (`printer-state=stopped`): aceita jobs e não os entrega | veja [Fila do CUPS parada](#fila-do-cups-parada-aceita-o-job-e-nao-entrega): `lpstat -p elgin -l` e `lpadmin -p elgin -E` |
| "o processo 'l42-pro-setup' está segurando a impressora" | app externo com o dispositivo aberto | feche o app e tente de novo |
| "sem permissão para escrever no dispositivo USB" | falta regra udev | crie a regra acima e recarregue o udev |
| "timeout na escrita USB (ETIMEDOUT)" | a impressora não respondeu | verifique o LED, o cabo e o estado do papel |
| a impressora **avança papel mas não imprime** e recusa os dados USB (bulk OUT em NAK, `GET_STATUS` = `0x18`) | a impressora está em estado de erro (cabeçote/ribbon/sensor/papel) | faça o AUTO TESTE (FEED até o verde piscar **1 vez**): se nem ele imprimir, o problema é a impressora; desligue no botão principal por 30 s, religue, reveja o ribbon (cap. 7.3) e o guia lateral (cap. 7.1) |
| a impressora aceita os dados mas não imprime, e nem o auto-teste dela sai | **firmware travado**: só o botão de power resolve | `python3 main.py reset` (reinicia o dispositivo USB — nem sempre basta); se não resolver, **desligue no botão por 30 s** |
| "não foi possível reivindicar a interface USB" | o CUPS ainda está entregando um job, ou outro programa (l42-pro-setup) está com o dispositivo | aguarde o job terminar e **não use os botões de USB direto junto com o CUPS** |
| "dispositivo ocupado (EBUSY)" | outro programa usando a impressora | feche o `l42-pro-setup` |
| "/dev/usb/lp0 não existe" | módulo `usblp` desabilitado | use `--backend cups` ou `pyusb` |

## Quando a impressora está travada no USB

Se a impressora enumera no `lsusb` mas não responde a nenhuma requisição
(o kernel loga `usb 3-4: can't set config #1, error -110`), o firmware USB
dela está travado. Desligar no botão **não** resolve: a alimentação do PHY
USB continua. O que resolve é **tirar o cabo USB da impressora e recolocar**
(ou trocar de porta/cabo).

Há um utilitário que fica vigiando e imprime sozinho assim que ela voltar:

```bash
.venv/bin/python esperar_e_imprimir.py --queue L42PRO-FULL --lang zpl
```

## Testes

```bash
python3 -m pytest -v
```

Os testes cobrem os geradores de ZPL/EPL2/TSPL (puros, sem hardware), a
interpretação do status ZPL, o parser do `lsusb`/`lpoptions`, a detecção de
processos e a lógica dos backends.

## Atualização de firmware (`l42fw`)

O firmware da L42PRO FULL só é atualizado pelo utilitário oficial da Elgin
(`L42 Utility.exe`), que é só para Windows. Aqui existem quatro peças:

| Onde | O que é |
|---|---|
| `emulator/` | impressora USB virtual (dummy_hcd + FunctionFS) que imita a L42PRO FULL, para o utilitário Windows falar com ela e o tráfego ser gravado |
| `elgin/l42fw/` | cliente Python do protocolo de manutenção, com `info` e `flash` |
| `docs/protocol.md` | o protocolo documentado, com o que é confirmado e o que falta |
| `vm/` | a VM Windows usada para rodar o utilitário |

```bash
python3 -m elgin.l42fw info
python3 -m elgin.l42fw backup --saida backups/antes.json            # salva o estado
python3 -m elgin.l42fw flash caminho/L42_V10.01.70D.ext4          # mostra o plano
python3 -m elgin.l42fw flash caminho/L42_V10.01.70D.ext4 --apply   # escreve
```

A tela gráfica (`python3 gui.py`) também tem uma aba **Firmware**: nela
dá para consultar a versão instalada, fazer backup, anexar o `.ext4`,
validar o pacote antes de gravar (tamanho, checksum, downgrade e serial),
simular o envio em dry-run e aplicar com backup automático e confirmação.

O `backup` lê a identidade, o status, a versão e as 36 chaves de
configuração. No `--apply` ele é criado automaticamente e o flash é
recusado se o pacote for mais antigo que o firmware instalado
(`--allow-downgrade` libera) ou se o dispositivo for uma impressora real
(`--allow-real-device` libera). O serial é lido do próprio dispositivo;
apenas o emulador de teste (serial com prefixo `EMU`) é liberado sem
confirmação.

> **Cuidado**: `--apply` reescreve o firmware da impressora e ela reinicia.
> Por isso o `flash` é *dry-run* por padrão, e o cliente recusa qualquer
> impressora real sem `--allow-real-device`.

## Estrutura do projeto

```
elgin/                  Pacote Python (interface, linguagens, transporte, serviços)
elgin/l42fw/            Cliente de firmware (protocolo, transporte, CLI)
platform/windows/       Scripts PowerShell para o cliente Windows
platform/wsd/           Serviço WSD (descoberta no Windows)
platform/emulator/      Emulador USB da impressora
platform/vm/            VM Windows de validação (local, não versionado)
scripts/instalacao/     Instaladores, desinstalador e atalhos .desktop
scripts/rede/           Scripts de compartilhamento (CUPS/IPP/Samba)
scripts/servico/        Serviço de fundo (watcher, unit systemd e instalador)
packaging/              Build dos pacotes .deb, .tar.gz e instalador offline
vendor/elgin-driver/    Driver oficial local (não versionado; veja driver-oficial.md)
assets/                 Regras udev e bibliotecas auxiliares
main.py / gui.py        Pontos de entrada da CLI e da interface gráfica
docs/                   Documentação MkDocs Material
tests/                  Testes pytest
```

## Referências

- Elgin — *Manual do Usuário L42 PRO FULL* (cap. 5, 7.4 e 12.6):
  calibração pelo botão FEED, tipos de etiqueta e linguagem com
  reconhecimento automático.
- Zebra — *ZPL II Programming Guide*: `~JC`, `^JUS`, `^PW`, `^LL`, `^CI28`,
  `~HS`.
- Zebra — *EPL Programming Guide*: `q`, `Q`, `N`, `P`, `A`, `LO`, `B`, `b`,
  `UQ`, `US`.
- TSC — *TSPL/TSPL2 Programming Language*: `AUTODETECT`, `SIZE`, `GAP`, `TEXT`,
  `BARCODE`, `QRCODE`, `PRINT`.

> **Cuidado com o "Reiniciar (soft)"**: `~JR` (ZPL) e `^@` (EPL2) fazem um
> *power on reset* — **zeram a configuração da impressora, incluindo a
> calibração do sensor**. Depois de usar, refaça o AutoSense (segure o FEED
> até o LED verde piscar 2 vezes) e reconfigure o tipo de etiqueta. Para
> destravar, prefira o `reconnect`.
