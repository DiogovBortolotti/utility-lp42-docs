# Manual de desinstalação e remoção do compartilhamento

Guia para **desligar o compartilhamento da impressora** e/ou **desinstalar**
o aplicativo, o driver e os clientes com segurança. Use a ordem abaixo para
não deixar filas, portas abertas ou atalhos quebrados:

1. Remover os clientes (**Máquina B — Windows** e **Máquina C — Linux**).
2. Desligar o compartilhamento na **Máquina A — Linux** (`l42-rede off`).
3. Desinstalar o aplicativo + driver na **Máquina A** (botão ou Terminal).
4. (Opcional) apagar etiquetas, configurações, backups e firmware.

| Máquina | O que remover | Comando/atalho principal |
|---|---|---|
| **Máquina A — Linux** (com a impressora) | Compartilhamento de rede | `sudo l42-rede off` |
| **Máquina A — Linux** | Aplicativo + driver + atalhos + serviço | **Status → Desinstalação → 1 — Desinstalar o Utility LP42** ou **Desinstalar Utility LP42.desktop** |
| **Máquina B — Windows** | Fila `L42PRO FULL`, porta `L42_REDE_9100`, scripts, utilitário Elgin | `Remove-Printer` / `Remove-PrinterPort` |
| **Máquina C — outro Linux** | Filas locais `l42pro-rede` e `l42raw` | `sudo lpadmin -x ...` |

## Vídeo passo a passo (gravação real)

<video controls preload="metadata" poster="../images/desinstalacao-real-poster.png" width="100%">
  <source src="../media/desinstalacao-real.mp4" type="video/mp4">
  Seu navegador não reproduz vídeo MP4 — <a href="../media/desinstalacao-real.mp4">baixe o vídeo da desinstalação real (55 s, 1280×720)</a>.
</video>

*Vídeo de 55 s, sem áudio, com gravações reais em 4 passos: **1)** Máquina
A — `l42-rede status` → `sudo l42-rede off` → status com portas fechadas
(impressão local continua); **2)** Máquina A — `desinstalar_utility_lp42.sh
--sim` na VM Linux Mint removendo pacote, driver, filas, atalhos e serviço e
confirmando `comandos removidos`; **3)** Máquina B — VM Windows Server 2019
removendo a fila e a porta com `Remove-Printer`/`Remove-PrinterPort`; **4)**
Máquina C — VM Linux Mint removendo as filas locais com `lpadmin -x`.*

---

## 1. Remover o compartilhamento sem desinstalar (Máquina A)

Use quando você quer **parar de compartilhar** a impressora na rede, mas
continua usando o aplicativo e imprimindo localmente pelo USB.

### 1.1 Desligue o compartilhamento

Na Máquina A, abra o Terminal (`Ctrl+Alt+T`) e rode:

```bash
sudo l42-rede off
```

Saída esperada:

```text
REDE REMOVIDA: Samba, L42PRO FULL, compartilhado, socat 9100 e IPP 631.
```

O que o `l42-rede off` faz:

- remove do `/etc/samba/smb.conf` as seções `[elgin]`/`[l42pro]`,
  `[L42PRO FULL]` e `[compartilhado]`;
- para e desabilita os serviços `smb`, `nmb` e `l42-raw9100`;
- remove as regras de firewall de `631/tcp`, `9100/tcp` e `samba`;
- desabilita o compartilhamento das filas no CUPS e remove o `Listen <IP>:631`
  (o CUPS volta a atender só localmente);
- desabilita a fila `elgin` para envios pela rede.

!!! warning "Samba e firewall"
    O `l42-rede off` **para o serviço Samba inteiro** (`smb`/`nmb`). Se você
    usa outras pastas compartilhadas, rode depois
    `sudo systemctl start smb nmb`. As regras de firewall adicionadas pelo
    L42 são removidas.

### 1.2 Confira que o compartilhamento parou

```bash
l42-rede status
ss -ltn | grep -E ':(631|9100|445|139) '
```

O status deve mostrar `smb: inactive`, `nmb: inactive`, `compartilhado: nao`,
`socat 9100: inactive`, `porta 9100: fechada`, `porta 631 IPP: fechada`,
`flag desligado: sim`. O `ss` **não deve listar** portas `631`, `9100`,
`445` nem `139` abertas na rede.

!!! note "A impressão local continua funcionando"
    O `l42-rede off` **não apaga** o aplicativo nem o driver. Continuam
    funcionando: `l42-gui`, `l42 detect`, `l42 test`, fila local `l42pro` e
    impressão pelo USB.

### 1.3 Voltar a compartilhar depois

```bash
sudo l42-rede on
l42-rede status
```

---

## 2. Remover o cliente Windows (Máquina B)

No Windows, abra o **PowerShell como Administrador**.

### 2.1 Remover a fila e a porta TCP 9100

```powershell
Remove-Printer -Name "L42PRO FULL" -ErrorAction SilentlyContinue
Remove-PrinterPort -Name "L42_REDE_9100" -ErrorAction SilentlyContinue
```

Se você também tiver instalado a fila por Point-and-Print com outro nome
(ex.: `L42 Rede`/`ELGIN L42Pro` antigos), remova-a pela mesma forma ou em
**Configurações → Bluetooth e dispositivos → Impressoras e scanners** →
selecione a impressora → **Remover**.

Confira que sumiu:

```powershell
Get-Printer -Name "L42PRO FULL" -ErrorAction SilentlyContinue
Get-PrinterPort -Name "L42_REDE_9100" -ErrorAction SilentlyContinue
```

Os dois comandos não devem retornar nada.

### 2.2 Remover os scripts de rede (opcional)

Se copiou a pasta `platform\windows` para `C:\L42PRO`:

```powershell
Remove-Item C:\L42PRO -Recurse -Force -ErrorAction SilentlyContinue
```

### 2.3 Remover o utilitário oficial Elgin (se instalado)

O `L42 Utility` é portátil (não tem desinstalador próprio). Remova o atalho e
a pasta:

```powershell
Remove-Item "$env:USERPROFILE\Desktop\L42 Utility.lnk" -Force -ErrorAction SilentlyContinue
Remove-Item "C:\Program Files (x86)\ELGIN Utility L42" -Recurse -Force -ErrorAction SilentlyContinue
```

Se ele aparecer em **Aplicativos e recursos** / **Aplicativos instalados**,
remova também por lá.

---

## 3. Remover o cliente de outro Linux (Máquina C)

Na Máquina C, remova as filas locais que apontam para a Máquina A:

```bash
sudo lpadmin -x l42pro-rede
sudo lpadmin -x l42raw
lpstat -v
```

O `lpstat -v` não deve mais listar `l42pro-rede` nem `l42raw`. Nada mais foi
instalado na Máquina C (o `lp`/CUPS é do próprio sistema).

---

## 4. Desinstalar tudo na Máquina A (aplicativo + driver + atalhos)

### 4.1 Jeito recomendado — card **Desinstalação** no Status

Abra o **Utility LP42**, vá em **Status** e veja o card **Desinstalação**,
no lado direito do card **Driver e rede**. Ele oferece duas opções:

1. **1 — Desinstalar o Utility LP42** — pergunta se você tem certeza, pede a
   senha do sistema e executa o desinstalador completo
   (`desinstalar_utility_lp42.sh --sim`). Remove aplicativo, driver, filas,
   atalhos, serviço e compartilhamento, preservando etiquetas, configurações,
   backups e firmware.
2. **2 — Remover só o compartilhamento de rede** — faz o mesmo que
   `sudo l42-rede off` e mantém o aplicativo, o driver e a impressão local
   pelo USB funcionando.

![Card Desinstalação no Status](images/status-desinstalacao.png)

*Figura — Card **Desinstalação** na aba Status, com as opções 1 e 2.*

Na pasta `dist/` (pendrive) também existe o atalho de duplo clique
**`Desinstalar Utility LP42.desktop`**; ele abre o Terminal e pergunta antes
de remover (digite `S` para confirmar).

O script `desinstalar_utility_lp42.sh` remove:

- o pacote `l42pro-tools` (ou o antigo `l42pro-tool`);
- os comandos `l42`, `l42-gui`, `l42-firmware`, `l42-rede` etc.;
- o driver oficial do CUPS (PPD `l42profull.ppd` + filtro `raster-zpl`) e as
  filas `l42pro`/`l42pro_fedora`;
- o compartilhamento de rede (`l42-rede off`);
- os atalhos **Utility LP42** da área de trabalho e do menu;
- o serviço de fundo (`l42-tool.service`);
- a regra udev, o sudoers e os arquivos restantes em `/usr/lib/l42pro`,
  `/usr/share/l42pro` e `/usr/local/bin/l42-*`;
- restaura o backend USB original do CUPS, se houver backup.

**Preserva** (não apaga):

- `~/.config/elgin` — etiquetas e configurações;
- `~/.local/state/elgin` — estado e backups de firmware;
- `~/.local/share/elgin` — firmware `.ext4`.

Pelo Terminal, o mesmo script aceita:

```bash
bash scripts/instalacao/desinstalar_utility_lp42.sh            # pergunta antes de remover
bash scripts/instalacao/desinstalar_utility_lp42.sh --dry-run  # só mostra o que faria
bash scripts/instalacao/desinstalar_utility_lp42.sh --sim      # não pergunta
```

Dentro da pasta `dist/`/pendrive, use apenas `bash desinstalar_utility_lp42.sh`.

### 4.2 Pelo Terminal (manual)

Se preferir não usar o botão, faça nesta ordem:

```bash
sudo l42-rede off                 # desliga o compartilhamento ANTES de remover
l42-servico --remover 2>/dev/null || true
sudo dpkg -r l42pro-tools         # se o pacote antigo existir: l42pro-tool
```

Remova os atalhos do usuário e as filas que sobrarem:

```bash
rm -f ~/Desktop/"Utility LP42.desktop" \
      ~/Área\ de\ trabalho/"Utility LP42.desktop" 2>/dev/null || true
rm -f ~/.local/share/applications/l42pro.desktop
sudo lpadmin -x l42pro 2>/dev/null || true
sudo lpadmin -x l42pro_fedora 2>/dev/null || true
```

Depois confira:

```bash
which l42 l42-gui || echo "comandos removidos"
l42-rede status 2>&1 || echo "l42-rede removido"
lpstat -p 2>/dev/null | grep l42pro || echo "fila l42pro removida"
```

!!! tip "Só remover o driver (e manter o aplicativo)"
    Para remover apenas o driver oficial e a fila `l42pro` (continuando com o
    aplicativo): clique em **Status → Driver e rede → Remover driver** no app,
    ou rode `sudo /usr/lib/l42pro/remover_driver.sh`. Para reinstalar:
    **Instalar driver L42PRO.desktop** (ou **Instalar driver oficial** no app).

### 4.3 Apagar dados do usuário (opcional e irreversível)

Só faça se quiser remover etiquetas, configurações, backups e firmware:

```bash
rm -rf ~/.config/elgin ~/.local/state/elgin ~/.local/share/elgin
```

---

## 5. Checklist final de desinstalação

- [ ] **Windows:** `Get-Printer -Name "L42PRO FULL"` e `Get-PrinterPort -Name "L42_REDE_9100"` não retornam nada.
- [ ] **Outro Linux:** `lpstat -v` não lista `l42pro-rede`/`l42raw`.
- [ ] **Máquina A:** `l42-rede status` mostra `porta 9100: fechada`, `porta 631 IPP: fechada` e `flag desligado: sim`.
- [ ] **Máquina A:** `ss -ltn | grep -E ':(631|9100|445|139) '` não retorna portas abertas.
- [ ] **Máquina A:** `which l42 l42-gui` não encontra os comandos (se desinstalou o app).
- [ ] **Máquina A:** `lpstat -p` não mostra a fila `l42pro` (se desinstalou o driver).
- [ ] Nenhum atalho **Utility LP42** sobrou na área de trabalho/menu.
- [ ] Dados em `~/.config/elgin`/`~/.local/state/elgin` foram preservados ou apagados conforme sua escolha.

## 6. "Quero só..." — atalho por objetivo

| Objetivo | O que fazer |
|---|---|
| Parar de compartilhar, continuar imprimindo localmente | `sudo l42-rede off` (seção 1) |
| Voltar a compartilhar | `sudo l42-rede on` |
| Remover só o cliente Windows | seção 2 |
| Remover só o cliente de outro Linux | seção 3 |
| Remover só o driver oficial (manter o app) | **Status → Remover driver** ou `sudo /usr/lib/l42pro/remover_driver.sh` |
| Desinstalar o aplicativo, driver e atalhos | **Status → Desinstalação → 1 — Desinstalar o Utility LP42** ou **Desinstalar Utility LP42.desktop** (seção 4.1) |
| Desinstalar tudo e apagar dados/firmware | seção 4.1 + seção 4.3 |
| Remover o utilitário oficial no Windows | apagar atalho e `C:\Program Files (x86)\ELGIN Utility L42` (seção 2.3) |

## 7. Problemas comuns ao desinstalar

| Problema | Solução |
|---|---|
| O botão **1 — Desinstalar o Utility LP42** não encontra o script ou pede senha em loop | Atualize o pacote (o desinstalador precisa estar em `/usr/lib/l42pro/desinstalar_utility_lp42.sh`); ou use o atalho da pasta `dist/` / Terminal: `bash desinstalar_utility_lp42.sh --dry-run` e depois sem `--dry-run` |
| `dpkg -r l42pro-tools`: pacote não instalado | O pacote antigo pode chamar `l42pro-tool`; rode `dpkg -l \| grep l42`; o script de desinstalação limpa os dois nomes e restos |
| `l42-rede: comando não encontrado` após remover o pacote | O `l42-rede off` deve ser feito **antes** do `dpkg -r`. Se já removeu, veja a limpeza manual abaixo |
| A impressora continua acessível pela rede | Rode `sudo l42-rede off` de novo; confira `ss -ltn`, `sudo grep -n '^\\[' /etc/samba/smb.conf`, `sudo grep -n 'Listen' /etc/cups/cupsd.conf` e `sudo firewall-cmd --list-all` |
| Outra impressora USB parou no CUPS | Restaure o backend original: `sudo cp -a /usr/lib/cups/backend/usb.bak-l42rede /usr/lib/cups/backend/usb` (ou `usb.orig-l42`) e `sudo systemctl restart cups` |
| Windows ainda lista a impressora | `Remove-Printer -Name "L42PRO FULL"` + `Remove-PrinterPort -Name "L42_REDE_9100"`; atualize **Impressoras e scanners** |
| Quero manter as configurações | Não apague `~/.config/elgin`, `~/.local/state/elgin` e `~/.local/share/elgin` (a desinstalação padrão já preserva) |

### Limpeza manual se o pacote já foi removido sem `l42-rede off`

```bash
# Filas e compartilhamento no CUPS
sudo lpadmin -x l42pro 2>/dev/null || true
sudo lpadmin -x l42pro_fedora 2>/dev/null || true
sudo sed -i 's|^Listen .*:631|#Listen REDE 631|' /etc/cups/cupsd.conf
sudo systemctl restart cups

# Serviços e regras do L42
sudo systemctl disable --now l42-raw9100.service l42-watchdog.service 2>/dev/null || true
sudo rm -f /etc/systemd/system/l42-raw9100.service /etc/systemd/system/l42-watchdog.service \
  /etc/systemd/system/l42-wsd.service /etc/systemd/system/l42-avahi.service \
  /etc/systemd/system/l42-cauto.service /usr/lib/systemd/system/l42-raw9100.service \
  /usr/lib/systemd/system/l42-watchdog.service
sudo systemctl daemon-reload

# Firewall (firewalld)
sudo firewall-cmd --permanent --remove-port=631/tcp 2>/dev/null || true
sudo firewall-cmd --permanent --remove-port=9100/tcp 2>/dev/null || true
sudo firewall-cmd --permanent --remove-service=samba 2>/dev/null || true
sudo firewall-cmd --reload 2>/dev/null || true

# Restaurar backend USB do CUPS, se houver backup
for b in /usr/lib/cups/backend/usb.bak-l42rede /usr/lib/cups/backend/usb.orig-l42; do
  [ -f "$b" ] && grep -q 'l42-backend-usb.py' /usr/lib/cups/backend/usb 2>/dev/null && \
    sudo cp -a "$b" /usr/lib/cups/backend/usb
done
sudo systemctl restart cups
```

Para remover as seções do Samba manualmente (se o `l42-rede off` não puder ser
executado), apague de `/etc/samba/smb.conf` os blocos `[elgin]`, `[l42pro]`,
`[L42PRO FULL]` e `[compartilhado]` e rode
`sudo systemctl stop smb nmb`.

## Onde ver mais

- [Manual de instalação (3 máquinas)](manual-instalacao.md)
- [Manual de rede (instalação e compartilhamento)](manual-rede.md)
- [Instalação no Linux](instalacao-linux.md)
- [Instalação no Windows](instalacao-windows.md)
- [Suporte técnico — guia rápido](suporte.md)
