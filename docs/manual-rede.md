# Manual de instalação e compartilhamento entre máquinas

Este manual mostra o caminho completo em **três máquinas**:

1. **Máquina A — Linux com a impressora no USB:** instala e compartilha.
2. **Máquina B — Windows:** instala para imprimir pela rede.
3. **Máquina C — outra máquina Linux:** acessa a impressora compartilhada.

> Se você está começando agora, veja primeiro o
> [Manual de instalação](manual-instalacao.md) (passo a passo resumido com
> fotos e checklist); use este manual para aprofundar a parte de rede.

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

> **Regra de ouro:** todas as máquinas precisam estar na **mesma rede local**
> (mesmo roteador/Wi-Fi). A impressora fica ligada por USB **somente na
> Máquina A**.

## Resumo rápido

| Máquina | O que instalar | Como acessa | Onde aprofundar |
|---|---|---|---|
| **A — Linux (servidor)** | Aplicativo + driver offline | USB local | [Instalação no Linux](instalacao-linux.md) |
| **B — Windows (cliente)** | Scripts `platform/windows` | `\\IP\compartilhado` + TCP 9100 | [Instalação no Windows](instalacao-windows.md) |
| **C — outro Linux (cliente)** | Nada obrigatório (ou 1 fila CUPS) | IPP/CUPS (`631`) ou RAW (`9100`) | Este manual |

---

## Máquina A — Linux com a impressora no USB (instala e compartilha)

### 1. Instale o aplicativo e o driver

Na pasta `dist/` (ou no pendrive):

```bash
bash instalar_l42pro_mint.sh
```

Ou dê duplo clique em **`Instalar L42PRO FULL.desktop`**.
É offline e já inclui driver oficial, dependências e o aplicativo.

### 2. Teste a impressora localmente

```bash
l42 detect
l42-gui
```

No aplicativo, faça o teste rápido:

1. **Status → Detectar agora**;
2. **Calibrar → Calibrar automaticamente**;
3. **Etiqueta de teste → Imprimir**.

Se a etiqueta sair localmente, a parte física está ok.

### 3. Ligue o compartilhamento

```bash
sudo l42-rede on
```

Saída esperada (resumo):

```text
Fila CUPS 'elgin' criada em usb://ELGIN/L42PRO%20FULL?serial=201500000001
REDE INSTALADA: Samba, L42PRO FULL, compartilhado, socat 9100, IPP 631 e backend.
```

### 4. Confira o status e anote o IP

```bash
l42-rede status
```

Você verá algo como:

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
ip na rede:     192.168.1.22
```

Copie o número de **`ip na rede:`** — nos exemplos abaixo usamos
`192.168.1.22`. **Nos comandos das Máquinas B e C, troque pelo IP que
apareceu na sua máquina.**

> **O IP pode mudar** quando o roteador reinicia. Se parar de funcionar do
> nada, rode `l42-rede status` na Máquina A e use o IP novo.

### 5. Confira as portas abertas

```bash
ss -ltn | grep -E ':(631|9100|445) '
```

Devem aparecer `631` (IPP/CUPS), `9100` (RAW) e `445`/`139` (Samba).
O `sudo l42-rede on` já libera essas portas no firewall (firewalld).

Pronto: a Máquina A está instalada e compartilhando. Deixe a máquina ligada
enquanto houver clientes imprimindo.

---

## Máquina B — Windows (instala para acessar pela rede)

A impressora continua ligada por USB na Máquina A; o Windows imprime pela
rede.

### 1. Copie os scripts para o Windows

Escolha **uma** forma:

- **Pendrive/ISO:** copie a pasta `platform\windows` para `C:\L42PRO`.
- **Pasta compartilhada:** tecle `Win+R`, digite
  `\\192.168.1.22\compartilhado` e copie a pasta `windows` (que está em
  `platform/windows` no projeto) para `C:\L42PRO`.

Confira em `C:\L42PRO` a presença de `instalar_impressora_rede.ps1` e
`imprimir_epl.ps1`.

### 2. Abra o PowerShell como Administrador

- **Windows 11:** botão direito no **Iniciar** → **Terminal (Admin)** → **Sim**.
- **Windows 10:** botão direito no **Iniciar** → **Windows PowerShell (Admin)** → **Sim**.

### 3. Instale a fila da impressora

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

> `Point and Print falhou` **não é erro**: o script segue pelo plano B
> (porta TCP/IP 9100 com driver **Generic / Text Only**), que é o caminho
> validado.

### 4. Confira e teste

```powershell
Get-Printer -Name "L42PRO FULL"
Test-NetConnection 192.168.1.22 -Port 9100
```

Teste de impressão direto pela porta 9100:

```powershell
powershell -ExecutionPolicy Bypass -File .\imprimir_epl.ps1 -Servidor 192.168.1.22 -Texto "TESTE WINDOWS"
```

Também funciona pelo Bloco de Notas: escreva o texto, `Ctrl+P` e escolha
**L42PRO FULL**. A fila também aparece em **Configurações → Impressoras e
scanners** (Windows 11) ou **Painel de Controle → Dispositivos e
impressoras** (Windows 10).

> **Atenção:** não instale o driver USB da Elgin no Windows (gera o erro
> `0x8007023e`). Use **Generic / Text Only** na porta 9100. Para ZPL cru,
> use `imprimir_zpl.ps1` (porta 9100) ou a fila `l42pro` via IPP.

O passo a passo detalhado, com solução de problemas, está em
[Instalação no Windows](instalacao-windows.md).

---

## Máquina C — outra máquina Linux (acessa a impressora pela rede)

Não é necessário instalar o aplicativo na Máquina C. Escolha o método
conforme o tipo de arquivo:

| Necessidade | Método | Precisa instalar algo? |
|---|---|---|
| Imprimir PDF, imagem, LibreOffice, navegador | **IPP/CUPS** na fila `l42pro` | Não (comando `lp`), ou 1 fila local opcional |
| Imprimir comandos EPL2/ZPL/texto direto | **RAW 9100** / fila `socket://` | Opcional (1 fila `raw`) |

### 1. Teste se a Máquina C enxerga a Máquina A

```bash
ping -c 2 192.168.1.22
lpstat -h 192.168.1.22:631 -p
```

Deve listar as filas `elgin`, `l42pro` (e possivelmente outras). Se o
`lpstat` falhar, confira o IP e rode `sudo l42-rede on` na Máquina A.

### 2. Opção rápida: imprimir um PDF direto por IPP (sem instalar fila)

```bash
lp -h 192.168.1.22:631 -d l42pro arquivo.pdf
```

A Máquina A recebe o PDF na fila oficial `l42pro`, converte com o driver
Elgin e imprime na L42PRO FULL. Serve para PDF, imagens e documentos
exportados pelos programas (LibreOffice, navegador etc.).

### 3. Opção permanente: criar uma fila IPP local (driverless)

Recomendado se você quer escolher a impressora em qualquer programa:

```bash
sudo lpadmin -p l42pro-rede -E \
  -v ipp://192.168.1.22:631/printers/l42pro \
  -m everywhere
lp -d l42pro-rede arquivo.pdf
```

Para conferir e gerenciar:

```bash
lpstat -p l42pro-rede
lpstat -v
```

Para remover a fila local depois:

```bash
sudo lpadmin -x l42pro-rede
```

Também é possível adicionar pela interface gráfica do Linux Mint:
**Configurações → Impressoras → Adicionar** e informar a URL
`ipp://192.168.1.22:631/printers/l42pro` (driver genérico/driverless).

### 4. Opção para etiquetas EPL2/ZPL: RAW 9100

Sem instalar nada, envie o arquivo de comando direto para a porta 9100:

```bash
printf 'N\nA50,50,0,2,4,4,N,"TESTE LINUX 9100"\nP1\n' | nc 192.168.1.22 9100
```

Se não tiver `nc`, use uma fila local `socket://`:

```bash
sudo lpadmin -p l42raw -E -v socket://192.168.1.22:9100 -m raw
lp -d l42raw etiqueta.epl
```

O serviço RAW 9100 da Máquina A converte texto simples automaticamente para
EPL2 e repassa EPL2/ZPL sem alteração.

> A fila `-m raw` ainda funciona, mas o CUPS avisa que é um modelo legado;
> para **documentos comuns** prefira a fila `everywhere` do passo 3.

### 5. Teste final de ponta a ponta

Na Máquina C, imprima um PDF de teste; na Máquina A confira a fila:

```bash
lpstat -W completed -o l42pro
```

O job deve aparecer como concluído e a etiqueta deve sair na impressora.

---

## Segurança e cuidados com a rede

- Use somente em **rede local confiável** (casa/escritório). Não exponha as
  portas `631`, `9100` e `445` para a internet.
- Com o `l42-rede on`, o CUPS aceita impressão das redes privadas
  (`192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`) sem pedir senha. É o
  comportamento validado para facilitar o Windows e outra máquina Linux; se
  precisar restringir, use o firewall da Máquina A.
- Para desligar o compartilhamento na Máquina A: `sudo l42-rede off`.
- O IP do servidor pode mudar no DHCP: consulte sempre `l42-rede status` na
  Máquina A (ou `ip.txt` na pasta compartilhada).

## Se algo não funcionar

| Sintoma | Onde olhar | Solução |
|---|---|---|
| `ping` não responde | Wi-Fi/roteador | Coloque as máquinas na mesma rede e confira o IP atual |
| `lpstat -h IP:631` falha | Compartilhamento/firewall | Na Máquina A: `l42-rede status`; se preciso `sudo l42-rede on` |
| Porta 9100 fechada | Serviço RAW | Na Máquina A: `sudo systemctl restart l42-raw9100`; `l42-rede status` |
| Windows: `Point and Print falhou` | Fallback normal | Nada a fazer; aguarde `=== Pronto ===` |
| Windows não acha a impressora | IP mudou | Pegue o IP novo na Máquina A e rode o script com `-Servidor <IP novo>` |
| Fila IPP aceita e não imprime | Fila parada na Máquina A | Na Máquina A: `lpadmin -p elgin -E && accept elgin`; `sudo systemctl restart cups` |
| Fila local `raw` avisa depreciação | CUPS 2.4 | Funciona; para documentos use `-m everywhere` |
| Outra máquina imprime texto estranho | Arquivo/comando errado | PDF/imagem → `l42pro` (IPP); EPL2/ZPL/texto → porta 9100 |

Mais diagnósticos no [guia rápido de suporte](suporte.md) e nas páginas
[Instalação no Linux](instalacao-linux.md) e
[Instalação no Windows](instalacao-windows.md).
