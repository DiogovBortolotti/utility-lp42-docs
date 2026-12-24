# Instalação no Windows — passo a passo

## Entenda em 30 segundos

- A impressora fica **ligada por USB na máquina Linux**.
- O aplicativo (`l42-gui`, `l42`) roda no **Linux**.
- O **Windows entra como cliente de rede**: ele imprime pela **porta RAW
  9100**, por **IPP (CUPS 631)** ou pelo **compartilhamento Samba**.
- **Não instale o driver USB da Elgin no Windows.** Ele gera o erro
  `0x8007023e`. O caminho certo no Windows é **Generic / Text Only** na
  porta **TCP/IP 9100**.

Os scripts prontos para o Windows estão na pasta `platform/windows/` do
projeto (e no pendrive/ISO de instalação).

## O que você precisa

- [ ] Impressora Elgin L42PRO FULL ligada por USB no Linux, com luz verde.
- [ ] Aplicativo instalado no Linux e impressão funcionando por lá
      (veja [Instalação no Linux](instalacao-linux.md)).
- [ ] Linux e Windows na **mesma rede** (mesmo roteador/Wi-Fi).
- [ ] Uma conta com **administrador** no Windows 10/11.
- [ ] A pasta `platform/windows` (copiada do projeto ou do pendrive/ISO).

---

## PARTE 1 — No Linux (servidor da impressora)

### Passo 1. Abra o Terminal

No Linux Mint: menu → digite `Terminal` → clique no **Terminal** (ou
`Ctrl+Alt+T`).

### Passo 2. Ligue o compartilhamento

Digite exatamente e pressione `Enter`:

```bash
sudo l42-rede on
```

Digite a senha do seu usuário (não aparece na tela enquanto digita) e
`Enter`. No final deve aparecer:

```
REDE INSTALADA: Samba, L42PRO FULL, compartilhado, socat 9100, IPP 631 e backend.
```

### Passo 3. Confira o status

```bash
l42-rede status
```

Deve aparecer algo assim (o IP pode ser outro no seu caso):

```
=== l42-rede status ===
smb:            active
nmb:            active
compartilhado:  sim
impressora rede:sim (elgin)
socat 9100:     active
porta 9100:     aberta
porta 631 IPP:  aberta
fila elgin:     impressora elgin está inativa; habilitada desde ...
backend:        corrigido
flag desligado: nao
ip na rede:     192.168.1.22
```

### Passo 4. Anote o IP

Copie o número que aparece em **`ip na rede:`**. No exemplo acima é
`192.168.1.22`. **Você vai usar esse número no Windows** no lugar de
`192.168.1.22` em todos os comandos abaixo.

!!! tip "O IP pode mudar"
    Se um dia parar de funcionar depois de reiniciar o roteador, rode
    `l42-rede status` no Linux e use o IP novo.

O que o `l42-rede on` deixa ativo:

| Recurso | Detalhe |
|---|---|
| **CUPS / IPP** | porta `631`, filas `elgin` (raw) e `l42pro` (driver oficial Elgin) compartilhadas |
| **RAW 9100** | serviço `l42-raw9100` (`0.0.0.0:9100`); recebe texto/EPL2/ZPL |
| **Samba** | impressora e pasta compartilhada `\\<IP>\compartilhado` |
| **WSD** | serviço `l42-wsd` (descoberta no Windows) |
| **Firewall** | portas `631/tcp`, `9100/tcp` e serviço `samba` liberados |

O compartilhamento grava o IP atual em `\\<IP>\compartilhado\ip.txt`.

Para usar outro nome de fila/impressora na rede:

```bash
sudo l42-renomear-rede "Novo Nome"
```

Para desligar tudo: `sudo l42-rede off`.

---

## PARTE 2 — No Windows (cliente)

### Passo 1. Copie a pasta de scripts

Escolha **uma** forma:

- **Pendrive/ISO:** copie a pasta `windows` (que está em
  `platform\windows`) para `C:\L42PRO`.
- **Pasta compartilhada:** no Windows, tecle `Win+R`, digite
  `\\192.168.1.22\compartilhado` (com o IP do Linux) e `Enter`. Copie a
  pasta `windows` de lá para `C:\L42PRO`.

No Windows Explorer, entre em `C:\L42PRO` e confira se existe o arquivo:

```
instalar_impressora_rede.ps1
imprimir_zpl.ps1
imprimir_epl.ps1
instalar_utilitario.ps1
INSTALAR_UTILITARIO.cmd
rede_toggle.ps1
```

### Passo 2. Abra o PowerShell como Administrador

- **Windows 11:** clique com o botão **direito** no botão **Iniciar** (logo
  do Windows) → **Terminal (Admin)** → clique em **Sim**.
- **Windows 10:** clique com o botão **direito** no botão **Iniciar** →
  **Windows PowerShell (Admin)** → clique em **Sim**.

A janela precisa mostrar **Administrador** (ou *Administrator*) no título.
Se não mostrar, feche e repita: sem administrador a instalação falha.

### Passo 3. Entre na pasta

Digite (uma linha por vez, `Enter` no final de cada):

```powershell
cd C:\L42PRO
dir
```

O `dir` deve listar o `instalar_impressora_rede.ps1`. Se der
"Não foi possível encontrar o caminho", a pasta não foi copiada para
`C:\L42PRO` — volte ao Passo 1.

### Passo 4. Rode o instalador

Troque `192.168.1.22` pelo **IP do Linux** que você anotou na Parte 1:

```powershell
powershell -ExecutionPolicy Bypass -File .\instalar_impressora_rede.ps1 -Servidor 192.168.1.22
```

O script:

1. descobre/usará o IP informado;
2. remove filas L42 antigas para evitar duplicatas;
3. tenta instalar a fila `L42PRO FULL` pelo compartilhamento Samba
   (Point-and-Print);
4. se o Point-and-Print falhar, cria a porta TCP/IP `L42_REDE_9100` em
   `<IP>:9100` e a fila local com o driver **Generic / Text Only**;
5. mostra nome, driver, porta e status da fila.

Se aparecer `Point and Print falhou, usando porta TCP/IP...`, **não é
erro**: é o plano B funcionando. Espere até aparecer:

```
=== Pronto ===
Nome:   L42PRO FULL
Driver: Generic / Text Only
Porta:  ...
Status: Normal
```

### Passo 5. Confira a impressora no Windows

Ainda no PowerShell:

```powershell
Get-Printer -Name "L42PRO FULL"
```

Deve mostrar a impressora com `DriverName : Generic / Text Only`.

Visualmente, ela também aparece em **Configurações → Bluetooth e
dispositivos → Impressoras e scanners** (Windows 11) ou **Painel de
Controle → Dispositivos e impressoras** (Windows 10):

![Dispositivos e impressoras no Windows](images/windows-impressoras.png)

*Figura — Tela **Devices and Printers** do Windows depois de rodar o
script: a impressora **L42PRO FULL** aparece com o ícone verde. No Windows
11 ela fica em **Configurações → Bluetooth e dispositivos → Impressoras e
scanners**; no Windows 10, em **Painel de Controle → Dispositivos e
impressoras**.*

### Passo 6. Imprima uma etiqueta de teste

O teste mais confiável é enviar EPL2 direto para a porta 9100 (sem driver):

```powershell
powershell -ExecutionPolicy Bypass -File .\imprimir_epl.ps1 -Servidor 192.168.1.22 -Texto "TESTE WINDOWS"
```

Deve aparecer `EPL2 enviado: ... bytes para 192.168.1.22:9100` e sair uma
etiqueta com **TESTE WINDOWS**.

Para testar por um programa normal (Bloco de Notas):

1. Tecle `Win+R`, digite `notepad`, `Enter`.
2. Digite `TESTE`.
3. `Ctrl+P`.
4. Selecione **L42PRO FULL** na lista de impressoras.
5. Clique em **Imprimir**.

---

## Enviar etiquetas do Windows

Sem depender de driver, os scripts enviam bytes direto para `<IP>:9100`:

```powershell
# EPL2 (recomendado para texto direto nesta impressora)
powershell -ExecutionPolicy Bypass -File .\imprimir_epl.ps1 -Servidor 192.168.1.22 -Texto "TESTE"

# ZPL/EPL por texto
powershell -ExecutionPolicy Bypass -File .\imprimir_zpl.ps1 -Servidor 192.168.1.22 -Texto "TESTE REDE"

# ZPL/EPL por arquivo
powershell -ExecutionPolicy Bypass -File .\imprimir_zpl.ps1 -Servidor 192.168.1.22 -Arquivo C:\etiqueta.zpl
```

O serviço RAW 9100 repassa texto puro convertendo-o automaticamente para
EPL2; comandos EPL2/ZPL são passados adiante sem alteração.

!!! warning "Atenção"
    O driver **Generic / Text Only** do Windows corrompe ZPL (remove os
    `^` e acrescenta espaços/quebras). Para etiquetas com comandos crus,
    use os scripts acima (porta 9100) ou a fila oficial `l42pro` pelo
    CUPS. Para documentos comuns (PDF, LibreOffice, imagens), use a fila
    `l42pro` via IPP (veja abaixo).

A pasta `\\<IP>\compartilhado` aceita leitura e escrita (guest) e serve
para trocar arquivos entre Windows e Linux. O IP atual fica em
`\\<IP>\compartilhado\ip.txt`.

---

## Opção B — instalação manual (se o script não funcionar)

### Porta TCP/IP 9100

1. Abra **Configurações** (`Win+I`) → **Bluetooth e dispositivos** →
   **Impressoras e scanners** (no Windows 10: **Configurações →
   Dispositivos → Impressoras e scanners**).
2. Clique em **Adicionar dispositivo** (ou **Adicionar uma impressora**).
3. Espere a busca terminar e clique em **Adicionar manualmente**
   (ou **A impressora que eu quero não está na lista**).
4. Escolha **Adicionar uma impressora local ou de rede usando um endereço
   TCP/IP** (ou **Adicionar uma impressora usando um endereço IP ou nome do
   host**) → **Avançar**.
5. Tipo de dispositivo: **Impressora TCP/IP**.
   - **Nome do host ou endereço IP:** `192.168.1.22` (use o seu IP do Linux).
   - **Nome da porta:** pode deixar o padrão ou `L42_REDE_9100`.
   - Clique em **Avançar**. Se pedir para consultar a impressora, escolha
     **Configuração personalizada → Raw → Porta 9100**.
6. Driver: escolha **Generic / Text Only** (não escolha o driver USB da
   Elgin) → **Avançar**.
7. Nome da impressora: `L42PRO FULL` → **Avançar** → **Concluir**.
8. Clique com o botão direito em **L42PRO FULL** → **Imprimir página de
   teste** (ou use o Passo 6 da Parte 2).

### Opção C — IPP (CUPS)

O CUPS está em `http://<IP>:631/printers/elgin` (fila raw) e
`http://<IP>:631/printers/l42pro` (fila com driver oficial Elgin).

- Para documentos comuns (PDF, LibreOffice, imagens), aponte a impressora
  do Windows para `ipp://<IP>:631/printers/l42pro` (o CUPS converte com o
  PPD oficial `l42profull.ppd`).
- Para comandos crus (ZPL/EPL2/TSPL), use a porta 9100 ou a fila `elgin`.

---

## Utilitário oficial Elgin

O **L42 Utility.exe** é um programa separado, **somente para Windows**, e
é portátil (`.exe` + DLLs + arquivo de idioma). No pendrive/ISO ele fica na
pasta `ELGIN Utility L42`.

1. No pendrive/ISO, dê **duplo clique** em `INSTALAR_UTILITARIO.cmd`.
   Se o Windows SmartScreen aparecer: **Mais informações** → **Executar
   assim mesmo**.
   Ou, no PowerShell como administrador:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\instalar_utilitario.ps1
   ```

2. O script copia a pasta para
   `C:\Program Files (x86)\ELGIN Utility L42`, cria o atalho **L42 Utility**
   na área de trabalho e abre o programa.
3. Use-o para firmware, calibração e testes de hardware **quando a
   impressora estiver ligada por USB direto no Windows**. Pelo
   compartilhamento de rede, use o aplicativo Linux (aba **Firmware**) ou
   os scripts desta página.

!!! note
    O firmware (`*.ext4`) não é distribuído no projeto. Ele pode ser
    anexado na aba **Firmware** do aplicativo Linux ou usado pelo
    utilitário oficial no Windows.

---

## Extra: controle remoto pelo Windows (avançado)

`platform/windows/rede_toggle.ps1` escreve uma intenção
(`REDE_TOGGLE: on|off|status`) no arquivo compartilhado
`\\<IP>\compartilhado\conversa.json` e aguarda `resposta.txt`. Ele depende
do serviço/agente correspondente no Linux e é destinado a automação; para
o uso normal prefira `sudo l42-rede on|off|status` no Linux.

---

## Verificação e solução de problemas

### Testes rápidos

No **Windows** (PowerShell):

```powershell
# A porta RAW está aberta?
Test-NetConnection 192.168.1.22 -Port 9100

# A pasta compartilhada abre?
dir \\192.168.1.22\compartilhado

# A fila existe?
Get-Printer -Name "L42PRO FULL"
```

No **Linux**:

```bash
l42-rede status
ss -ltn | grep -E ':(631|9100|445) '
lpstat -p elgin
```

### Tabela "deu errado, o que fazer"

| O que aparece / acontece | Causa | O que fazer |
|---|---|---|
| `IP do Linux (do compartilhamento)` não aparece / script não acha o IP | `ip.txt`/NetBIOS indisponível | passe `-Servidor <IP>` (o IP aparece em `l42-rede status` no Linux) |
| `ERRO: IP do Linux invalido ou nao confidente` | IP digitado errado ou com `http://` | use só o número, ex.: `-Servidor 192.168.1.22` |
| `Point and Print falhou, usando porta TCP/IP...` | Samba/credencial não aceitou Point-and-Print | **normal**: o script cria a porta TCP 9100 sozinho. Espere `=== Pronto ===` |
| `ERRO ao adicionar driver` | driver ausente ou PowerShell sem admin | abra o PowerShell como **Administrador** e rode de novo |
| `Acesso negado` / `Access denied` | PowerShell sem administrador | feche e abra **Terminal (Admin)** |
| "A execução de scripts foi desabilitada" | política de execução | use o comando com `-ExecutionPolicy Bypass` exatamente como está aqui |
| `Get-Printer` não mostra nada / fila não foi criada | script interrompido | rode o Passo 4 de novo e leia a última linha em vermelho |
| Impressão sai como texto literal ou lixo | ZPL enviado pelo driver Generic/Text | use `imprimir_epl.ps1` / `imprimir_zpl.ps1` (porta 9100) ou PDF/IPP pela fila `l42pro` |
| Erro `0x8007023e` | driver USB Elgin instalado no Windows | remova o driver USB Elgin do Windows e use **Generic / Text Only** na porta 9100 |
| Porta 9100 fechada (`Test-NetConnection` falha) | serviço/firewall no Linux | no Linux: `sudo systemctl restart l42-raw9100` e `sudo l42-rede on` |
| Pasta compartilhada não abre / pede senha | Samba parado | no Linux: `sudo systemctl start smb nmb` e `sudo l42-rede on` |
| Impressora some da lista | IP do Linux mudou | no Linux rode `l42-rede status`, veja o novo `ip na rede` e rode o script com `-Servidor <IP novo>` |
| Muitas filas L42 no Windows | instalações antigas | o script remove filas `*L42*` sozinho; para limpar à mão: `Get-Printer *L42* \| Remove-Printer` (como admin) |
| Windows não acha o compartilhamento (`\\IP\compartilhado`) | redes diferentes ou firewall | confirme que ambos estão na mesma rede; no Linux rode `l42-rede status`; teste `ping <IP-do-Linux>` no Windows |
| Impressão sai deslocada ou clara | ajustes da impressora | calibre/ajuste no app Linux (**Calibrar**) e imprima de novo |
| Firewall de terceiros no Windows bloqueia | antivírus/firewall | libere as portas de saída `9100` e `631` (TCP) para a rede local |
