# Protocolo de manutenção e atualização de firmware da Elgin L42PRO FULL

Este documento descreve o que se sabe do canal de fabricante da L42PRO FULL
(USB `20d1:0700`), o formato do pacote de firmware e o que ainda está em
aberto.

Cada afirmação está marcada como:

- **[confirmado]**: verificado no equipamento ou no binário do utilitário;
- **[hipótese]**: inferido do binário, ainda sem confirmação na prática.


## Passo a passo pela tela Firmware

O jeito mais fácil de atualizar é pela aba **Firmware** do aplicativo
Linux (o passo a passo completo das telas está em [Aplicação](aplicacao.md)):

![Tela Firmware](images/tela-firmware.png)

1. Ligue a impressora no USB do Linux e abra o aplicativo (`l42-gui`).
2. Clique na aba **Firmware**.
3. Clique em **Atualizar lista** e confirme que a impressora aparece em
   **Impressora** (exemplo: `bus 1 device 2 | ELGIN L42PRO FULL |
   201500000001 | FW V10.02.93D`).
4. Clique em **Anexar arquivo...** e escolha o pacote `.ext4`.
5. Clique em **Validar**. Deve aparecer "OK: sem bloqueios para a atualização.".
6. Clique em **Testar envio** (simulação sem gravar nada).
7. Clique em **Aplicar atualização** e **não desligue a impressora nem
   desconecte o cabo USB** até a impressora reiniciar sozinha.
8. Após reiniciar, clique em **Atualizar lista** de novo e confira a nova
   versão em **Versão instalada**.

!!! note
    O backup automático fica em `~/.local/state/elgin/backups/`. O pacote
    `.ext4` não é distribuído no projeto.

As seções abaixo explicam o protocolo de fabricante e o formato do pacote
para quem precisar entender ou reproduzir o processo manualmente.

---

---

## 1. A impressora

| Item | Valor | Origem |
|---|---|---|
| VID:PID | `20d1:0700` | README do repositório |
| Fabricante (string USB) | ELGIN | perfil do emulador |
| Produto (string USB) | L42PRO FULL | perfil do emulador |
| Serial | `201500000001` | README do repositório |
| Classe da interface | 7 (Printer), subclasse 1, protocolo 2 | README do repositório |
| Endpoints | bulk OUT `0x01`, bulk IN `0x82` | README do repositório |
| IEEE 1284 | `MFG:ELGIN;CMD:EPL,ZPL,PPLA,PPLB;MDL:L42PRO FULL;CLS:PRINTER;` | **[hipótese]**, extraído do esqueleto do emulador |

O módulo `usblp` está na blacklist do host, então ninguém prende a
impressora pelo driver de impressão do Linux. Quem conversa com ela é o
`elgin` (leitura de identidade e status) e, agora, o `l42fw`.

## 2. Transporte

O utilitário oficial (`L42 Utility.exe`, Delphi, 32 bits) fala com a
impressora por uma biblioteca própria, `hprtio.dll`, que é uma camada sobre
**libusb** (as mensagens de erro do DLL são todas prefixadas com `LIBUSB`).
Nessa máquina, o Linux tem as mesmas três rotas até a impressora: libusb
(pyusb), CUPS e usbfs puro (`USBDEVFS_SUBMITURB` em `/dev/bus/usb/BBB/DDD`,
o mesmo mecanismo do app `l42-pro-setup`).

A URI montada pela DLL tem o formato `USB,<chave>=<valor>...`, com a chave
`DEVICE` valendo `VID_20D1&PID_0700`.

**PIDs do mesmo fabricante presentes na DLL [confirmado]:**

```
VID_20D1&PID_0700    (modo normal)
VID_20D1&PID_7007
VID_20D1&PID_7008
VID_20D1&PID_7009
VID_20D1&PID_700B
VID_20D1&PID_700C
```

Um (ou mais) desses PIDs é o **modo de atualização** (DFU) da L42PRO FULL.
Qual deles **[está em aberto]**: a DLL lista todos, então o utilitário
encontra o dispositivo por qualquer um deles, e o emulador pode escolher o
que for. O `0x7009` é o padrão usado pelo emulador até a captura mostrar
outra coisa.

## 3. O protocolo de fabricante

O utilitário fala um **canal textual próprio**, separado do ZPL/EPL, pelo
endpoint bulk. O README registra 14 enquadramentos testados sem resposta
(`getval &V1 <chave>`, com e sem prefixo de tamanho, com STX/ETX, com
`dump_text`) e um sweep de control transfers: nada. Faltava o
enquadramento.

### 3.1 Enquadramento **[confirmado na prática]**

As constantes foram extraídas de `L42 Utility.exe` e depois confirmadas
capturando o utilitário conversar com o emulador e repetindo os comandos na
impressora real:

```
prefixo do pedido:   1b 1c 26 20 56 31 20      ->  "\x1b\x1c& V1 "
terminador de linha: 0d 0a                      ->  "\r\n"
```

Formato do pedido:

```
host -> impressora:   \x1b\x1c& V1 <verbo> "<argumento>"\r\n
impressora -> host:   <valor>\x00
```

Exemplo real (capturado):

```
pedido:  1b 1c 26 20 56 31 20 67 65 74 76 61 6c 20 22 76 65 72 73 69 6f 6e 22 0d 0a
         \x1b\x1c& V1 getval "version"\r\n
resposta: 56 31 30 2e 30 32 2e 39 30 44 00
         V10.02.90D\x00
```

O argumento vem **entre aspas**. A resposta é o valor seguido de **um byte
NUL**, sem `END\r\n`. A string `END\r\n` existe no binário do utilitário e o
emulador aceitava respondê-la, mas a impressora real não a usa: o cliente
aceita os dois formatos para não quebrar capturas antigas.

Os valores lidos da impressora real estão em
`captures/real/respostas.json` (sem número de série). Exemplos: `version`
`V10.02.90D`, `dpi` `203`, `print_method` `thermal_transfer`, `media_sensor`
`gap`, `paper_height` `695`. `printer_status` devolve 4 bytes de bits antes
do NUL (`ef 36 ff ff 00`).

### 3.2 Verbos **[confirmado no binário]**

A tabela de comandos do utilitário contém:

| Verbo | Natureza |
|---|---|
| `getval`, `setval` | leitura e escrita de valores de configuração (usam o canal `&V1`) |
| `dfu`, `update_firmware` | entrada no modo de atualização |
| `download`, `delete`, `dump` | transferência de arquivos para a impressora |
| `print`, `print_test_page`, `tph_test_page`, `configguration_page` | impressão de páginas de teste |
| `calibrate_sensor`, `graph_sensor`, `dump_text` | sensores e diagnóstico |
| `factory_default`, `reset_printer`, `switch_test` | manutenção |

O utilitário também tem uma lista de chaves de configuração lidas e
escritas por `getval`/`setval` (`dpi`, `density`, `speed`, `darkness`,
`label_width`, `print_width`, `version`, `serial_no`, `media_sensor`,
`printer_status`, ...), o que sugere que `getval &V1 <chave>` devolve o
valor da chave e `setval &V1 <chave> <valor>` grava.

### 3.3 Canal de leitura de status

- `GET_DEVICE_ID` (classe USB Printer, `bmRequestType=0xA1`,
  `bRequest=0x00`) devolve o identificador IEEE 1284. É a leitura que prova
  que a impressora está viva.
- `GET_STATUS` (`bRequest=0x01`) devolve **um byte** e, nesta impressora,
  é **estático**: vale `0x18` (D3 = não selecionada, D4 = erro do
  fabricante ligado, D5 = sem papel desligado, D1 = selecionada desligada).
  Não serve para saber se ela está imprimindo.

## 4. O pacote de firmware

O arquivo oficial é `L42_V10.01.70D.ext4` (36,4 MB). Despite a extensão,
**não é um blob**: é uma imagem do sistema de arquivos **ext4** (bloco de
1024 bytes) que carrega dentro de si o que a impressora precisa.

Conteúdo (extraído com `debugfs`):

```
/tmp/uImage     2.193.704 bytes  uImage do U-Boot legacy
                               Linux 2.6.35.3-670-g914558e, Linux/ARM
                               Load Address 0x40008000, Entry 0x40008000
/tmp/upgrade    798 bytes        script de shell
/tmp/root/opt, /tmp/root/lib     pedaços do novo rootfs
```

O script `/tmp/upgrade` mostra como a atualização é aplicada, no próprio
equipamento:

```sh
mount /dev/mmcblk0p2 /media/fat     # partição FAT do eMMC
cp -rf /media/root/tmp/root/* /     # novo rootfs por cima
sync
cp /media/root/tmp/uImage /media/fat/uImage   # kernel novo na partição FAT
sync
# GPIO 32..35: pulse de reset
reboot
```

Ou seja: **o host entrega um pacote de arquivo; o firmware da impressora é
quem aplica** (copia os arquivos, troca o kernel e reinicia). Isso muda a
expectativa do que se procura no tráfego: não há um "bloco de firmware com
checksum" no nível do USB, e sim o envio de um arquivo (36 MB) que acaba
gravado no eMMC.

**Consequências para o cliente Python:**

1. o pacote precisa ser validado antes de enviar (magic ext4, tamanho,
   SHA-256, e os CRCs do `uImage` que estão dentro dele);
2. o envio provavelmente é feito com o verbo `download` (seguido de
   `update_firmware`), e o host tem de saber quando o equipamento
   reenumerar.

O `l42fw` valida o pacote assim (veja `elgin/l42fw/firmware.py`): magic ext4 em
`0x438`, SHA-256 do arquivo, versão tirada do nome, e o `uImage` localizado
dentro do pacote com a conferência do CRC do cabeçalho e o CRC dos dados.

## 5. O que ainda está em aberto

| Ponto | Como resolver |
|---|---|
| Qual PID é o modo DFU | capturar a reenumeração do equipamento real |
| O verbo exato e os argumentos do download | ver o utilitário enviar o `.ext4` contra o emulador |
| Como o utilitário sabe que o arquivo foi gravado | ver a resposta do `download` e do `update_firmware` |
| Tamanho do bloco de escrita | medir no log do emulador |
| Se o handshake exige algo antes do primeiro comando | repetir as capturas até o `getval` responder |
| Checksum do arquivo no nível do protocolo | só aparece na resposta do `download` |

## 6. Estado da captura com o utilitário Windows (VM)

O emulador clona a impressora real e o `L42 Utility.exe` **conversa com
ele**. O botão "Receber" envia 41 comandos `getval` (37 chaves únicas),
todos capturados em `captures/emulador/leitura_receber.log` (texto e
JSON Lines, com o serial mascarado).

Para o utilitário enxergar o dispositivo virtual foi preciso:

- o clone exato dos descritores: **IN em 0x81 e OUT em 0x01** (o emulador
  usava 0x82 para IN), endpoints na ordem IN/OUT, pacotes de 512 bytes,
  identificador IEEE 1284 real e config auto-alimentada;
- o `GET_DEVICE_ID` com 2 bytes de tamanho big-endian e o texto
  `MFG:ELGIN;MDL:L42PRO FULL;CLS:PRINTER;SN:20150000000`;
- na VM, trocar o driver de `usbprint` para WinUSB e instalar o driver de
  impressora Elgin/Seagull do pacote oficial.

As respostas reais das 37 chaves foram lidas da impressora física com
`getval` (somente leitura) e estão em `captures/real/respostas.json`. O
`emulator/regras.json` foi preenchido com elas.

### Handshake de firmware **[CONFIRMADO NA CAPTURA REAL]**

Fonte: `~/Downloads/ANALISE_CAPTURA.md` (captura USBPcap do Windows com
sucesso, 23:04). Sequência exata:

1. Host -> impressora, bulk OUT `0x01`, **66 bytes**:

```
1b1c2620563120646f20227570646174655f6669726d77617265220d0a4c343250524f2046554c4c5f5631302e30322e3933442e657874342c33363730303136302c
\x1b\x1c& V1 do "update_firmware"\r\nL42PRO FULL_V10.02.93D.ext4,36700160,
```

   Atenção: o **nome do arquivo vem antes do tamanho**, separado por vírgula.
   O comando capturado antes só tinha `,38187008,` e estava incompleto.

2. Impressora -> host, bulk IN `0x81`, **2 bytes**: `4f 4b` = `OK`.
3. Host envia o arquivo em **8960 blocos de 4096 bytes** (36.700.160 bytes).
4. Host envia o terminador `5e 45 4e 44` = `^END` (4 bytes).
5. A impressora reinicia e reenumera com o **mesmo VID/PID 20d1:0700**.
6. Não há ACK por bloco nem checksum explícito no protocolo. A integridade
   é conferida pelo gravador interno; o SHA-256 dos blocos capturados bate
   com o do arquivo (`34e55afc...`).

O cliente Python agora usa exatamente essa sequência: `montar_do()` com nome
e tamanho, ACK `OK`, blocos de 4096 e terminador `^END`.

### Handshake de firmware **[confirmado no emulador]**

Ao selecionar `L42_V10.01.70D.ext4` (38.187.008 bytes) e clicar em
"Upgrade", o utilitário envia pelo endpoint bulk:

```
1b 1c 26 20 56 31 20 64 6f 20 22 75 70 64 61 74 65 5f 66 69 72 6d 77 61 72 65 22 0d 0a 2c 33 38 31 38 37 30 30 38 2c
\x1b\x1c& V1 do "update_firmware"\r\n,38187008,
```

Ou seja: o verbo `do`, o comando entre aspas e o **tamanho do arquivo entre
vírgulas** depois da primeira linha. Em seguida a impressora sai do
barramento e volta como **20d1:7009** (modo DFU). Isso foi capturado em
`captures/emulador/firmware_handshake.log` e reproduzido pelo emulador.

O cliente Python usa esse formato em `protocolo.montar_do()` e no `flash`.

### Backup antes do flash

Como o protocolo não expõe leitura da imagem de firmware, o backup salva
o que é legível: IEEE 1284, status USB, versão e as 36 chaves de
configuração. O comando `python3 -m elgin.l42fw backup --saida backups/antes.json`
grava isso em JSON; com `--firmware` ele também copia o `.ext4` e registra
o SHA-256. O `flash --apply` cria o backup sozinho e **recusa downgrade**:
o pacote `V10.01.70D` é mais antigo que o `V10.02.90D` instalado na
impressora usada nos testes, então é preciso `--allow-downgrade` para
seguir. A trava de segurança para impressoras reais continua ativa
(`--allow-real-device`).

Atenção: o gadget do kernel renumera o endpoint OUT de `0x01` para `0x02`
(FunctionFS exige números distintos por arquivo de endpoint), então o
cliente descobre os endpoints bulk dinamicamente em vez de fixar `0x01`.

### Ainda incerto

Depois da reenumeração o utilitário mostra "A impressora não está pronta!"
e **não envia o arquivo**. Testamos responder `OK\x00` e `,0,\x00` ao `do`,
sem sucesso. Falta descobrir:

- a resposta exata esperada no `do "update_firmware"`;
- se o PID de DFU é mesmo `0x7009` (a DLL lista `7007`, `7008`, `7009`,
  `700B` e `700C`);
- se o dispositivo em DFU deve mudar de classe (o emulador mantém 7/1/2);
- o tamanho dos blocos e o checksum usados no envio dos 38 MB.

O pacote `.ext4` já foi analisado estaticamente: contém `/tmp/uImage`,
`/tmp/upgrade` e `/tmp/root/{opt,lib}`, e o script `upgrade` aplica o
conteúdo e reinicia a impressora. O envio do arquivo em si ainda não foi
capturado.

## 7. Como reproduzir

```bash
# 1. emulador (precisa de root)
sudo bash emulator/l42gadget.sh up
sudo python3 emulator/l42_emu.py

# 2. conferir o clone
lsusb -v -d 20d1:0700

# 3. cliente Python contra o emulador
python3 -m elgin.l42fw info
python3 -m elgin.l42fw flash ~/Downloads/.../L42_V10.01.70D.ext4      # dry-run
```

O emulador grava um log de texto (`emulador.log`) e um log estruturado
(`emulador.jsonl`) com todo o tráfego, com o serial mascarado.
