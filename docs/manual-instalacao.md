# Manual de instalação — Elgin L42PRO FULL

Guia único para colocar a impressora para funcionar em **três máquinas**:

| Máquina | Papel | O que instalar | Como imprime |
|---|---|---|---|
| **A — Linux** (com a impressora no USB) | Servidor da impressora | Aplicativo + driver oficial (instalador offline) | USB local |
| **B — Windows** | Cliente de rede | Scripts `platform/windows` | Fila `L42PRO FULL` na porta TCP 9100 |
| **C — outro Linux** | Cliente de rede | Nada (ou 1 fila CUPS local) | IPP/CUPS (`l42pro`) ou RAW 9100 |

```text
        Máquina A (Linux)                       Máquina B (Windows)
 ┌───────────────────────────┐         ┌───────────────────────────────┐
 │ Impressora L42PRO FULL    │         │ Fila "L42PRO FULL"            │
 │ (USB) + elgin + l42-rede  │ ◄─────► │ porta TCP/IP 9100             │
 └─────────────┬─────────────┘         └───────────────────────────────┘
               │  rede local (mesmo roteador)
               │  IP de exemplo: 192.168.1.22
               ▼
        Máquina C (Linux)
 ┌───────────────────────────┐
 │ Fila IPP l42pro (CUPS)    │
 │ ou fila socket://9100     │
 └───────────────────────────┘
```

*Tempo estimado: 10–15 minutos. A impressora fica ligada por USB **somente na
Máquina A**; as demais acessam pela rede local.*

## Vídeos passo a passo (gravações reais)

### Instalação real — Máquina A (Linux Mint)

<video controls preload="metadata" poster="../images/instalacao-real-poster.png" width="100%">
  <source src="../media/instalacao-real.mp4" type="video/mp4">
  Seu navegador não reproduz vídeo MP4 — <a href="../media/instalacao-real.mp4">baixe o vídeo da instalação real (35 s, 1280×720)</a>.
</video>

*Vídeo de 35 s gravado em uma VM **Linux Mint real** com a impressora
L42PRO FULL ligada no USB (sem áudio): instalação offline
(`instalar_l42pro_mint.sh`), `l42 --version`, `l42 detect`, teste de
impressão real (`l42 test ...` via pyusb) e o aplicativo aberto em
**Principal → Status → Detectar agora** reconhecendo a impressora real.*

### Compartilhamento real — Linux → Windows → outro Linux

<video controls preload="metadata" poster="../images/compartilhamento-real-poster.png" width="100%">
  <source src="../media/compartilhamento-real.mp4" type="video/mp4">
  Seu navegador não reproduz vídeo MP4 — <a href="../media/compartilhamento-real.mp4">baixe o vídeo do compartilhamento real (43 s, 1280×720)</a>.
</video>

*Vídeo de 43 s com gravações reais três máquinas (sem áudio): **Máquina A**
(`l42-rede status` antes → `sudo l42-rede on` → status com portas abertas e
IP `192.168.1.22`), **Máquina B** (VM Windows Server 2019:
`instalar_impressora_rede.ps1`, `Get-Printer` e teste real com
`imprimir_epl.ps1`) e **Máquina C** (VM Linux Mint:
`lpstat -h 192.168.1.22:631 -p` e `lp -h 192.168.1.22:631 -d l42pro
/tmp/teste.pdf`, com o job `l42pro-786` concluído).*

### Resumo animado dos 6 passos

<video controls preload="metadata" poster="../images/manual-instalacao-poster.png" width="100%">
  <source src="../media/manual-instalacao-passo-a-passo.mp4" type="video/mp4">
  Seu navegador não reproduz vídeo MP4 — <a href="../media/manual-instalacao-passo-a-passo.mp4">baixe o resumo animado (43 s, 1280×720)</a>.
</video>

*Resumo animado de 43 s com os 6 passos do manual: instalar na Máquina A,
calibrar/testar, compartilhar, instalar no Windows, imprimir de outro
Linux e checklist final.*

## Antes de começar

- [ ] Impressora **Elgin L42PRO FULL** ligada, com fonte, cabo USB e bobina
      de etiquetas carregada (tampa fechada).
- [ ] Pendrive ou pasta **`dist/`** com o instalador (`instalar_l42pro_mint.sh`,
      `Instalar L42PRO FULL.desktop`, `.deb`, `deps/` e atalhos).
- [ ] **Máquina A:** Linux Mint 21/22 ou Debian 12/13 com área de trabalho
      (a instalação é **100% offline**).
- [ ] **Máquina B:** Windows 10/11 com PowerShell como administrador.
- [ ] **Máquina C (opcional):** outra máquina Linux com CUPS (`lp`/`cups-client`).
- [ ] Todas as máquinas na **mesma rede local** (mesmo roteador/Wi-Fi).
- [ ] Anote o **IP da Máquina A** (exemplo: `192.168.1.22`; ele aparece no
      `l42-rede status`).

---

## Etapa 1 — Instalar na Máquina A (Linux com a impressora)

### 1.1 Copie a pasta `dist/` para o pendrive ou computador

Tudo o que o instalador precisa está em `dist/`.

### 1.2 Execute o instalador

Escolha **uma** forma:

- **Com dois cliques:** em `dist/`, duplo clique em
  **`Instalar L42PRO FULL.desktop`** → **Executar** e digite a senha.
- **Pelo Terminal** (`Ctrl+Alt+T`), dentro da pasta `dist/`:

  ```bash
  bash instalar_l42pro_mint.sh
  ```

  Digite a senha de administrador quando pedir.

!!! warning "Modo offline"
    **Não dê duplo clique direto no `.deb`**: o gerenciador de pacotes pode
    não instalar as dependências junto. Use **Instalar L42PRO FULL** ou o
    script acima.

### 1.3 Aguarde a instalação terminar

O instalador instala as dependências (`python3-tk`, `python3-usb`,
`libtk8.6`, `blt`), o pacote `l42pro-tools` (driver + aplicativo), o driver
oficial Elgin (PPD `l42profull.ppd` + filtro `raster-zpl`), as filas CUPS
(`l42pro` e `elgin`), a regra udev, o serviço de fundo e o compartilhamento
de rede. No final deve aparecer algo como:

```text
Integridade dos pacotes embutidos verificada.
Driver instalado: /usr/share/cups/model/elgin/l42profull.ppd e /usr/lib/cups/filter/raster-zpl
Aplicativo instalado: /usr/lib/l42pro/elgin e l42-gui
REDE INSTALADA: Samba, L42PRO FULL, compartilhado, socat 9100, IPP 631 e backend.
```

!!! note
    Se aparecer `AVISO: maquina sem rede detectada`, a instalação continuou.
    Depois ligue o compartilhamento com `sudo l42-rede on`.

### 1.4 Confira os comandos e a impressora

Abra o Terminal (`Ctrl+Alt+T`) e rode:

```bash
l42 --version
l42 detect
```

O `l42 detect` deve mostrar a impressora **ELGIN L42PRO FULL** (VID `20D1`,
PID `0700`) e o serial (exemplo: `201500000001`).

### 1.5 Abra o aplicativo, calibre e faça o teste

Abra pelo menu **Utility LP42** (ou rode `l42-gui` no Terminal).

![Tela Principal](images/tela-principal.png)

*Tela inicial (**Principal**) com resumo e atalhos.*

1. Clique na aba **Status** → **Detectar agora** e confira os chips
   **Impressora**, **CUPS** e **Fila**.
2. Clique na aba **Calibrar** → **Calibrar automaticamente** (ou preencha
   **Calibração manual** e clique em **Salvar medidas**).

![Tela Calibrar](images/tela-calibrar.png)

*Calibração automática/manual, posição da etiqueta e ajustes.*

3. Em **Ajustes**, confira a **Intensidade** (comece com `10`) e o **Tipo de
   etiqueta** (**Gap transmissivo** ou **Tarja preta**); clique em
   **Aplicar ajustes**.
4. Clique na aba **Etiqueta de teste** e depois em **Imprimir**.

![Tela Etiqueta de teste](images/tela-teste.png)

*Etiqueta de teste: medidas, texto, prévia do comando, impressão e envio de
arquivo.*

!!! tip "Se a etiqueta sair em branco ou deslocada"
    Aumente a **Intensidade**, ajuste **Posição da etiqueta** (Horizontal/
    Vertical → **Salvar posição**) ou refaça a calibração. Veja a
    [solução de problemas](aplicacao.md#solucao-de-problemas-comuns).

### 1.6 Ligue o compartilhamento para a rede

```bash
sudo l42-rede on
l42-rede status
```

Saída esperada (resumo):

```text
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

**Anote o IP que aparece em `ip na rede:`** — é ele que será usado nas
Máquinas B e C (nos exemplos abaixo, `192.168.1.22`).

!!! tip "O IP pode mudar"
    Se o roteador reiniciar e a rede parar de funcionar, rode
    `l42-rede status` na Máquina A e use o IP novo.

O `l42-rede on` libera no firewall as portas `631/tcp` (IPP/CUPS),
`9100/tcp` (RAW) e o Samba (`445`/`139`). Deixe a Máquina A ligada enquanto
houver clientes imprimindo.

### 1.7 Desligar o compartilhamento (quando quiser)

```bash
sudo l42-rede off
```

---

## Etapa 2 — Instalar no Windows (Máquina B)

A impressora continua ligada por USB na Máquina A; o Windows imprime pela
rede.

### 2.1 Copie os scripts para o Windows

Escolha **uma** forma:

- **Pendrive/ISO:** copie a pasta `platform\windows` para `C:\L42PRO`.
- **Pasta compartilhada:** no Windows, tecle `Win+R`, digite
  `\\192.168.1.22\compartilhado` (com o IP da Máquina A) e copie a pasta
  `windows` de lá para `C:\L42PRO`.

Confira em `C:\L42PRO` a presença de `instalar_impressora_rede.ps1` e
`imprimir_epl.ps1`.

### 2.2 Abra o PowerShell como Administrador

- **Windows 11:** botão direito no **Iniciar** → **Terminal (Admin)** → **Sim**.
- **Windows 10:** botão direito no **Iniciar** → **Windows PowerShell (Admin)** → **Sim**.

O título da janela precisa mostrar **Administrador** (ou *Administrator*).

### 2.3 Instale a fila `L42PRO FULL`

Troque `192.168.1.22` pelo IP da Máquina A:

```powershell
cd C:\L42PRO
powershell -ExecutionPolicy Bypass -File .\instalar_impressora_rede.ps1 -Servidor 192.168.1.22
```

Saída esperada:

```text
=== Instalar impressora de rede L42PRO FULL ===
Servidor: 192.168.1.22
Point and Print falhou, usando porta TCP/IP...
Fila 'L42PRO FULL' criada com porta TCP L42_REDE_9100.

=== Pronto ===
Nome:   L42PRO FULL
Driver: Generic / Text Only
Porta:  L42_REDE_9100
Status: Normal
```

!!! warning "Use o driver genérico, não o driver USB da Elgin"
    O script cria a fila na porta **TCP/IP 9100** com o driver
    **Generic / Text Only**. Não instale o driver USB da Elgin no Windows:
    ele gera o erro `0x8007023e`. O aviso `Point and Print falhou` é normal
    — é o plano B do script funcionando.

### 2.4 Confira a fila e teste a impressão

```powershell
Get-Printer -Name "L42PRO FULL"
Test-NetConnection 192.168.1.22 -Port 9100
powershell -ExecutionPolicy Bypass -File .\imprimir_epl.ps1 -Servidor 192.168.1.22 -Texto "TESTE WINDOWS"
```

A fila também aparece em **Configurações → Bluetooth e dispositivos →
Impressoras e scanners** (Windows 11) ou **Painel de Controle → Dispositivos
e impressoras** (Windows 10):

![Impressoras no Windows](images/windows-impressoras.png)

*Windows após rodar o script: a impressora **L42PRO FULL** aparece com o
ícone verde.*

Para imprimir pelo **Bloco de Notas**: escreva o texto, `Ctrl+P`, escolha
**L42PRO FULL** e clique em **Imprimir**.

!!! warning "Atenção ao ZPL no Windows"
    O driver **Generic / Text Only** corrompe ZPL (remove os `^`). Para
    etiquetas com comandos crus, use `imprimir_epl.ps1`/`imprimir_zpl.ps1`
    (porta 9100) ou a fila `l42pro` via IPP.

### 2.5 Utilitário oficial Elgin (opcional)

No pendrive/ISO, o **`L42 Utility.exe`** fica na pasta `ELGIN Utility L42`:

- duplo clique em **`INSTALAR_UTILITARIO.cmd`** → cria o atalho **L42 Utility**
  e abre o programa;
- USE-O para firmware/calibração quando a impressora estiver ligada por **USB
  direto no Windows**. Pela rede, use o aplicativo Linux.

---

## Etapa 3 — Acessar de outra máquina Linux (Máquina C)

Não é necessário instalar o aplicativo na Máquina C. Teste primeiro a rede:

```bash
ping -c 2 192.168.1.22
lpstat -h 192.168.1.22:631 -p
```

Devem aparecer as filas `elgin` e `l42pro`.

### 3.1 Imprimir um PDF direto (sem instalar nada)

```bash
lp -h 192.168.1.22:631 -d l42pro arquivo.pdf
```

A Máquina A recebe o PDF na fila oficial `l42pro`, converte com o driver
Elgin e imprime. Serve para PDF, imagens e documentos exportados por
LibreOffice/navegador.

### 3.2 Criar uma fila IPP local permanente (recomendado)

```bash
sudo lpadmin -p l42pro-rede -E \
  -v ipp://192.168.1.22:631/printers/l42pro \
  -m everywhere
lp -d l42pro-rede arquivo.pdf
lpstat -p l42pro-rede
```

Também é possível adicionar pela interface gráfica do Linux Mint:
**Configurações → Impressoras → Adicionar** e informar a URL
`ipp://192.168.1.22:631/printers/l42pro`.

Para remover a fila local depois: `sudo lpadmin -x l42pro-rede`.

### 3.3 Imprimir etiquetas EPL2/ZPL pela porta RAW 9100

```bash
sudo lpadmin -p l42raw -E -v socket://192.168.1.22:9100 -m raw
lp -d l42raw etiqueta.epl
```

Ou envie direto para a porta 9100:

```bash
printf 'N\nA50,50,0,2,4,4,N,"TESTE LINUX 9100"\nP1\n' | nc 192.168.1.22 9100
```

!!! note "RAW × IPP"
    Use **IPP (`l42pro`)** para PDF/imagens/documentos; use **RAW 9100** para
    comandos EPL2/ZPL/texto direto. A fila `-m raw` avisa que é legado, mas
    funciona; para documentos prefira `-m everywhere`.

### 3.4 Confira o job na Máquina A

```bash
lpstat -W completed -o l42pro
```

O job deve aparecer como concluído e a etiqueta sai na impressora.

---

## Etapa 4 — Atualizar o firmware (opcional)

1. Obtenha o pacote `.ext4` (não é distribuído no projeto; versão validada:
   `V10.02.93D`).
2. Coloque em `~/.local/share/elgin/firmware/` ou anexe pela aba **Firmware**.
3. Abra **Firmware** → **Atualizar lista** → confira a impressora.
4. **Anexar arquivo...** → **Validar** → **Testar envio** → **Aplicar atualização**.
5. **Não desligue** a impressora nem desconecte o USB durante a atualização.
   O backup automático fica em `~/.local/state/elgin/backups/`.

---

## Etapa 5 — Desinstalar e remover o compartilhamento

O passo a passo completo — o que cada ação remove/preserva, como desligar
só o compartilhamento (`sudo l42-rede off`), remover os clientes Windows e
Linux, desinstalar pelo botão/Terminal e conferir portas/filas — está no
**[Manual de desinstalação e remoção do compartilhamento](manual-desinstalacao.md)**.

Resumo:

**Máquina A (Linux):** para só parar de compartilhar:
`sudo l42-rede off`. Para desinstalar tudo: duplo clique em
**`Desinstalar Utility LP42.desktop`** na pasta `dist/` e digite `S`
(preserva `~/.config/elgin`, `~/.local/state/elgin` e `~/.local/share/elgin`).

**Máquina B (Windows):** PowerShell como administrador:

```powershell
Remove-Printer -Name "L42PRO FULL"
Remove-PrinterPort -Name "L42_REDE_9100"
```

**Máquina C (Linux):**

```bash
sudo lpadmin -x l42pro-rede
sudo lpadmin -x l42raw
```

---

## Checklist final da instalação

- [ ] **Máquina A:** `l42 detect` reconhece `ELGIN L42PRO FULL` (VID/PID e serial).
- [ ] **Máquina A:** uma etiqueta de teste foi impressa (`Etiqueta de teste → Imprimir`).
- [ ] **Máquina A:** `l42-rede status` mostra `porta 9100: aberta` e
      `porta 631 IPP: aberta`; o IP foi anotado.
- [ ] **Máquina B (Windows):** `Get-Printer -Name "L42PRO FULL"` mostra a fila
      com `Generic / Text Only` e a porta `L42_REDE_9100`.
- [ ] **Máquina B (Windows):** teste impresso pelo Bloco de Notas ou
      `imprimir_epl.ps1`.
- [ ] **Máquina C (Linux, se usada):** `lpstat -h <IP>:631 -p` lista as filas e
      um PDF foi impresso por `lp -h <IP>:631 -d l42pro arquivo.pdf`.
- [ ] **Firmware:** versão instalada conferida na aba **Firmware**.

## Se algo der errado

| Sintoma | Onde olhar | Solução rápida |
|---|---|---|
| Impressora não aparece no `l42 detect` | USB/alimentação | Cabo direto no PC, luz verde, **Status → Reconectar**; `l42 reconnect` |
| Etiqueta sai em branco/deslocada | Calibração/ajustes | **Calibrar automaticamente**, **Ajustar intensidade/posição** e **Aplicar** |
| Windows não instala a fila | Rede/IP | Mesma rede da Máquina A; teste `Test-NetConnection <IP> -Port 9100`; rode o script com `-Servidor <IP>` |
| `Point and Print falhou` no Windows | Fallback | Normal; aguarde `=== Pronto ===` (porta TCP 9100) |
| Windows não acha a impressora | IP mudou | Veja `ip na rede:` em `l42-rede status` e rode o script com o IP novo |
| Outra máquina Linux não lista filas | Firewall/CUPS | Na Máquina A: `l42-rede status` e `sudo l42-rede on` |
| Impressão trava / fila parada | CUPS | Na Máquina A: `cancel -a elgin`; `lpadmin -p elgin -E && accept elgin`; `sudo systemctl restart cups` |

## Onde ver mais

- [Apresentação do projeto e vídeo](apresentacao.md)
- [Instalação no Linux (detalhes e atalhos)](instalacao-linux.md)
- [Instalação no Windows (detalhes e problemas)](instalacao-windows.md)
- [Manual de rede (3 máquinas, aprofundado)](manual-rede.md)
- [Aplicação — passo a passo de cada tela](aplicacao.md)
- [Suporte técnico — guia rápido](suporte.md)
