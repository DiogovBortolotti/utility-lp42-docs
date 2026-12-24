# Suporte técnico — guia rápido

Guia simplificado para quem atende o cliente ou usa a impressora no dia a
dia. Para instalação detalhada, telas e detalhes técnicos, consulte a
[documentação do projeto](index.md).

## Atendimento em 3 minutos

1. **Impressora:** está ligada, com luz verde acesa, etiqueta carregada,
   tampa fechada e cabo USB conectado no Linux?
2. **Aplicativo:** abra o **Utility LP42** (`l42-gui`).
3. **Status → Detectar agora:** confira os chips **Impressora**, **CUPS** e
   **Fila**.
4. **Etiqueta de teste → Imprimir:** se saiu a etiqueta, o básico está
   funcionando.
5. Se falhar, use a tabela de [problemas comuns](#problemas-comuns) abaixo
   e colete as informações de [antes de escalar](#antes-de-escalar).

![Tela Status](images/tela-status.png)

*Tela **Status** — o botão **Detectar agora** fica no bloco **Detecção**.*

## Problemas comuns

### Impressora e impressão

| Sintoma | O que verificar | Solução rápida |
|---|---|---|
| Nada acontece / sem luz | Fonte, botão liga/desliga, cabo USB | Ligar e conferir se aparece em `l42 detect` |
| Luz verde piscando | Impressora em pausa | Pressionar **FEED** ou **Retomar impressão** (`l42 retomar`). Se voltar a pausar, trocar o tipo de mídia para Gap/Tarja preta |
| Status diz "não respondeu" | USB ocupado/travado | **Reconectar USB** (`l42 reconnect`) ou desligar a impressora por 30 s |
| Erro de USB (`EIO`/timeout) | Driver/processo travando a porta | Fechar outros programas, **Reconectar USB**, rodar `l42 diagnostico` |
| Etiqueta sai em branco | Intensidade baixa, lado térmico errado | **Calibrar → Ajustes**: aumentar a intensidade e **Aplicar ajustes**; conferir o lado térmico da etiqueta |
| Etiqueta sai clara/borrada | Intensidade baixa ou mídia úmida | Aumentar a intensidade; trocar a etiqueta |
| Impressão deslocada | Offset/ZPL fora de posição | **Calibrar → Posição da etiqueta**: ajustar Horizontal/Vertical e **Salvar posição** |
| Tamanho errado / não para no gap | Sensor descalibrado | **Calibrar automaticamente** ou preencher as medidas em **Calibração manual** e **Salvar medidas** |
| Acentos errados | Linguagem errada | ZPL/TSPL usam UTF-8; EPL2 usa Windows 1252 |
| Fila do CUPS parada (aceita job e não imprime) | Fila em `stopped` | `cancel -a elgin` e `lpadmin -p elgin -E && accept elgin`; se precisar, `sudo systemctl restart cups` |
| Job pendurado na fila | Job travado | **Fila de impressão → Limpar fila** ou `cancel -a elgin` |
| Etiqueta sai com texto literal no Windows | Driver genérico corrompe ZPL | Imprimir por `imprimir_epl.ps1`/`imprimir_zpl.ps1` (porta 9100) ou fila `l42pro` via IPP |

### Aplicativo e sistema

| Sintoma | O que verificar | Solução rápida |
|---|---|---|
| App não abre | Dependências `python3-tk`/`python3-usb` | Duplo clique em **Diagnosticar Utility LP42**; depois **Reparar Utility LP42** |
| `l42: command not found` | Instalação incompleta | Instalar de novo com **Instalar L42PRO FULL** (`bash instalar_l42pro_mint.sh`) |
| Janela abre cortada/estranha | Tela pequena ou tema | Maximizar a janela; o painel rola com a rodinha do mouse |
| Não acha a impressora no app | Cabo/permissão USB | Conferir `lsusb -d 20d1:0700`, rodar `l42 detect` e reconectar |
| Precisa remover tudo | — | Duplo clique em **Desinstalar Utility LP42** (preserva etiquetas e configurações) |

### Rede / Windows

| Sintoma | O que verificar | Solução rápida |
|---|---|---|
| Windows não imprime | Rede compartilhada desligada | No Linux: `l42-rede status` e `sudo l42-rede on` |
| Porta 9100 fechada | Serviço parado/firewall | `sudo systemctl restart l42-raw9100`; `sudo l42-rede on` |
| Windows não acha a impressora | IP mudou | Ver `ip na rede:` em `l42-rede status` e rodar o script com `-Servidor <IP novo>` |
| `Point and Print falhou` | Fallback normal para TCP 9100 | Não é erro; aguardar `=== Pronto ===` |
| Erro `0x8007023e` no Windows | Driver USB Elgin instalado no Windows | Remover e usar **Generic / Text Only** na porta 9100 |
| Pasta `\\<IP>\compartilhado` não abre | Samba parado | `sudo systemctl start smb nmb`; `sudo l42-rede on` |

### Firmware

| Sintoma | O que fazer |
|---|---|
| Atualização travou | **Não desligar** a impressora nem tirar o cabo USB; aguardar a janela de progresso |
| Impressora não volta | Aguardar 30 s; clicar em **Atualizar lista**. Se persistir, desligar/ligar e conferir a versão em **Versão instalada** |
| Firmware antigo rejeitado | O gravador pode bloquear downgrade; usar o pacote atual validado `V10.02.93D` |
| Precisa do backup | Backups em `~/.local/state/elgin/backups/` |

## Botões e atalhos (pasta `dist/` ou pendrive)

| Atalho | Uso |
|---|---|
| **Instalar L42PRO FULL** | Instalação completa offline (driver + aplicativo + serviço + rede) |
| **Instalar driver L42PRO** | Instala/reinstala só o driver oficial e a fila `l42pro` |
| **Diagnosticar Utility LP42** | Mostra o que impede o aplicativo de abrir |
| **Reparar Utility LP42** | Corrige menu, atalho e dependências do aplicativo |
| **Desinstalar Utility LP42** | Remove aplicativo, driver, filas e atalhos (preserva configurações) |

## Comandos essenciais

```bash
# Diagnóstico no Linux
l42 detect
l42 status
l42 diagnostico
l42-rede status

# Recuperação rápida
l42 retomar
l42 reconnect
cancel -a elgin
lpadmin -p elgin -E && accept elgin
sudo systemctl restart cups

# Coletar relatório para suporte (Linux)
{
  date
  l42 --version
  l42 detect
  l42 diagnostico
  l42-rede status
  lpstat -p -d
  lsusb -d 20d1:0700
} > ~/suporte-l42.txt 2>&1
```

```powershell
# Diagnóstico rápido no Windows (PowerShell como Administrador)
Test-NetConnection 192.168.1.22 -Port 9100
dir \\192.168.1.22\compartilhado
Get-Printer -Name "L42PRO FULL"

# Teste direto de impressão
cd C:\L42PRO
powershell -ExecutionPolicy Bypass -File .\imprimir_epl.ps1 -Servidor 192.168.1.22 -Texto "TESTE SUPORTE"
```

## Antes de escalar

Envie junto com o chamado:

- [ ] Modelo, serial e versão do firmware (aba **Firmware** ou `l42 detect`).
- [ ] Saída de `l42 detect`, `l42 diagnostico` e `l42-rede status` (ou o
      arquivo `~/suporte-l42.txt`).
- [ ] Últimas linhas do painel **Log** do aplicativo.
- [ ] O que foi feito e o que aparece de errado (passo a passo + foto da
      etiqueta, se for problema de impressão).
- [ ] No Windows: saída de `Get-Printer -Name "L42PRO FULL"` e
      `Test-NetConnection <IP> -Port 9100`.

## O que NÃO fazer

!!! warning "Atenção"
    - **Não desligue** a impressora nem desconecte o USB durante a
      atualização de firmware.
    - **Não instale** o driver USB Elgin no Windows (use **Generic / Text
      Only** na porta 9100).
    - **Não dê duplo clique** direto no `.deb` no modo offline; use
      **Instalar L42PRO FULL**.
    - **Não apague** `~/.config/elgin`, `~/.local/state/elgin` ou
      `~/.local/share/elgin` sem necessidade (etiquetas, configurações,
      backups e firmware ficam lá).

## Onde ver mais

- [Documentação do projeto](index.md)
- [Manual de instalação (3 máquinas)](manual-instalacao.md)
- [Manual de desinstalação e remoção do compartilhamento](manual-desinstalacao.md)
- [Manual de instalação e compartilhamento entre máquinas](manual-rede.md)
- [Instalação no Linux](instalacao-linux.md)
- [Instalação no Windows](instalacao-windows.md)
- [Aplicação — telas e funções](aplicacao.md)
- [Firmware e protocolo](protocol.md)
