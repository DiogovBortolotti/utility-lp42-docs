# Instalação no Linux — passo a passo

O aplicativo roda nativamente em Python 3 + USB/CUPS, sem Wine. Os pacotes
ficam em `dist/`.

## O que você precisa

- [ ] Linux Mint 21/22 ou Debian 12/13 (com área de trabalho gráfica).
- [ ] Impressora Elgin L42PRO FULL ligada por USB na máquina.
- [ ] A pasta `dist/` copiada para o computador ou um pendrive.

## Opção A — instalação rápida e offline (recomendada)

O instalador autocontido já traz as dependências (`python3-tk`,
`python3-usb`, `libtk8.6`, `blt`), o driver oficial Elgin e o aplicativo.
**Não precisa de internet.**

### Passo 1. Copie a pasta `dist/` para o pendrive ou para o computador

Tudo que o instalador precisa está em `dist/`.

### Passo 2. Execute o instalador

Escolha **uma** forma:

- **Com dois cliques:** na pasta `dist/`, dê duplo clique em
  **`Instalar L42PRO FULL.desktop`** → **Executar** (ou *Executar no
  terminal*). Digite a senha quando pedir.
- **Ou pelo Terminal** (`Ctrl+Alt+T`): entre na pasta `dist/` e rode:

  ```bash
  bash instalar_l42pro_mint.sh
  ```

  Digite a senha de administrador quando pedir.

!!! warning "Modo offline"
    **Não dê duplo clique direto no `.deb`**: o gerenciador de pacotes
    pode não instalar as dependências junto. Use o atalho **Instalar
    L42PRO FULL** ou o script acima.

### Passo 3. Aguarde até o final

O instalador faz tudo sozinho:

1. confere a integridade dos pacotes embutidos;
2. instala as dependências e o pacote `l42pro-tools` (driver + aplicativo);
3. instala o driver Elgin (PPD + filtro `raster-zpl`);
4. cria a fila `l42pro` no CUPS (driver oficial) e a fila raw `elgin`;
5. instala o aplicativo em `/usr/lib/l42pro` e os comandos;
6. configura a regra udev, o serviço de fundo (`l42-tool-watcher`) e o
   compartilhamento de rede (portas 9100 e 631, backend USB);
7. cria o atalho **Utility LP42** na área de trabalho e no menu.

No final deve aparecer algo como `Driver instalado: ...`,
`Aplicativo instalado: ...` e `REDE INSTALADA: ...`.

!!! note
    Se aparecer `AVISO: maquina sem rede detectada`, a instalação
    continuou e o compartilhamento pode ser ligado depois com
    `sudo l42-rede on`.

### Passo 4. Confira os comandos

Abra o **Terminal** (`Ctrl+Alt+T`) e rode:

```bash
l42 --version
l42 detect
```

O `l42 detect` deve mostrar a impressora `ELGIN L42PRO FULL` (VID `20D1`,
PID `0700`) e o serial.

### Passo 5. Abra o aplicativo

1. Clique no **Menu** (canto inferior esquerdo) → digite `Utility LP42` →
   clique no ícone.
2. Ou no Terminal: `l42-gui`.

Deve abrir esta janela:

![Tela Principal](images/tela-principal.png)

*Figura 1 — Aplicativo aberto. A aba **Principal** mostra o resumo e os
atalhos.*

### Passo 6. Atualize a lista e teste

1. Clique na aba **Status**.
2. Clique no botão laranja **Detectar agora**.
3. Confira se os chips **Impressora**, **CUPS** e **Fila** aparecem.
4. Clique na aba **Calibrar** → **Calibrar automaticamente**.
5. Clique na aba **Etiqueta de teste** → **Imprimir**.

Se a etiqueta sair, está tudo certo. O passo a passo de cada tela está em
[Aplicação](aplicacao.md).

## Atalhos (botões) da pasta `dist/`

Na pasta `dist/` (pendrive) existem atalhos de duplo clique para cada
tarefa:

| Atalho | O que faz |
|---|---|
| **Instalar L42PRO FULL** | Instala tudo offline: driver, aplicativo, serviço e rede. |
| **Instalar driver L42PRO** | Instala/reinstala só o driver oficial Elgin (PPD + filtro) e cria a fila `l42pro`. |
| **Diagnosticar Utility LP42** | Mostra comandos, pacote, Python/Tk e atalhos para descobrir por que o app não abre. |
| **Reparar Utility LP42** | Corrige menu, atalho da área de trabalho e dependências (`python3-tk`, `python3-usb`). |
| **Desinstalar Utility LP42** | Remove o Utility LP42, o driver, as filas e os atalhos (preserva etiquetas/configurações). |

## Comandos instalados

| Comando | O que faz |
|---|---|
| `l42` | Linha de comando (detectar, calibrar, testar, enviar ZPL etc.) |
| `l42-gui` | Abre a interface gráfica |
| `l42-firmware` | Abre a tela de firmware |
| `l42-rede` | Liga/desliga/consulta o compartilhamento para o Windows |
| `l42-renomear-rede` | Renomeia a fila/impressora compartilhada |
| `l42-servico` | Instala/reinicia o serviço de fundo (watcher) |
| `l42-controle` | Controle auxiliar do serviço |

## Opção B — instalação manual (`dpkg`)

Use só se não puder usar o instalador rápido.

```bash
sudo dpkg -i dist/deps/*.deb
sudo dpkg -i dist/l42pro-tools_4.0.0_mint_amd64.deb     # Linux Mint 21/22
# ou
sudo dpkg -i dist/l42pro-tools_4.0.0_debian_amd64.deb   # Debian 12/13
```

Com internet também funciona:

```bash
sudo apt install ./dist/l42pro-tools_4.0.0_mint_amd64.deb
```

O script manual `instalar_linux.sh` faz os mesmos passos com validação das
dependências. Ele fica em `scripts/instalacao/` e é copiado para `dist/`
junto com os pacotes:

```bash
cd dist
sudo bash instalar_linux.sh
```

Dependências do pacote: `python3` (>= 3.9), `python3-tk`, `python3-usb`,
`cups`, `cups-client` e `avahi-daemon` (mais `samba` para compartilhar na
rede; `samba` é recomendado, não obrigatório).

## Se você instalar pelo código-fonte (`pip`/pasta do projeto)

Garanta as dependências da interface:

```bash
sudo apt install python3-tk python3-usb cups cups-client avahi-daemon
```

## Serviço de fundo

O watcher roda escondido e grava heartbeat em
`~/.local/state/elgin/watcher.json`:

```bash
l42-servico              # instala/reinicia
l42-servico --remover    # para e remove
```

Ele faz a calibração agendada configurada em **Status → Agendamento e
serviço**.

## Firmware

O pacote `.ext4` não é incluído (conteúdo proprietário Elgin). Coloque-o em
`~/.local/share/elgin/firmware/` ou anexe pela aba **Firmware** do
aplicativo.

O firmware validado é `V10.02.93D` (`36.700.160` bytes, SHA-256
`34e55afcbd05aa46007c11d8d1ed43a3ae3bae89d659ed115325d05155e58786`).

## Compartilhar para o Windows

```bash
sudo l42-rede on
l42-rede status
```

O passo a passo completo do lado Windows está em
[Instalação no Windows](instalacao-windows.md).

## Desinstalar

> Guia completo (desligar o compartilhamento, remover clientes Windows/Linux,
> desinstalar tudo e conferir portas/filas):
> [Manual de desinstalação](manual-desinstalacao.md).

### Pelo botão (mais fácil)

No próprio aplicativo, abra **Status**, veja o card **Desinstalação** (ao lado
direito de **Driver e rede**) e clique em **1 — Desinstalar o Utility LP42**
(a **opção 2** remove só o compartilhamento de rede). O app pergunta antes e
pede a senha do sistema; o desinstalador roda sozinho.

Se preferir, dê duplo clique em **`Desinstalar Utility LP42.desktop`** (na
pasta `dist/`/pendrive) e digite `S` para confirmar. O script remove:

- o pacote `l42pro-tools` (Utility LP42, comandos `l42`/`l42-gui`);
- o driver oficial do CUPS (PPD, filtro `raster-zpl` e fila `l42pro`);
- os atalhos da área de trabalho e do menu;
- o serviço de fundo e o compartilhamento de rede.

As etiquetas e configurações em `~/.config/elgin`, o estado/backups em
`~/.local/state/elgin` e o firmware em `~/.local/share/elgin` são
**preservados**.

### Pelo Terminal

```bash
sudo dpkg -r l42pro-tools
rm -rf ~/.config/elgin ~/.local/state/elgin
```

O script do botão também pode ser rodado no Terminal:

```bash
bash scripts/instalacao/desinstalar_utility_lp42.sh            # pergunta antes de remover
bash scripts/instalacao/desinstalar_utility_lp42.sh --dry-run  # só mostra o que faria
```

Dentro da pasta `dist/`/pendrive, use apenas `bash desinstalar_utility_lp42.sh`.

## Solução de problemas

| Problema | O que fazer |
|---|---|
| Janela não abre / erro de `tkinter` | rode `sudo dpkg -i dist/deps/*.deb` ou use o instalador offline |
| Impressora não aparece no `l42 detect` | confira cabo USB e luz verde; tente **Status → Reconectar**; rode `l42 diagnostico` |
| `l42: command not found` | a instalação não terminou; rode de novo o instalador (`dist/instalar_l42pro_mint.sh` ou `scripts/instalacao/instalar_l42pro_mint.sh`) |
| Instalador "parou" no terminal | aguarde: ele está copiando/instalando; não feche a janela |
| Compartilhamento não liga | rode `sudo l42-rede on` e veja `l42-rede status` |
