# Direitos de terceiros e componentes proprietários

Este repositório é um projeto independente e **não é oficial da Elgin**, nem possui vínculo com a Elgin S.A.

O código, os scripts e a documentação própria deste projeto estão sob a licença MIT — veja [`LICENSE`](LICENSE).

Este repositório também reúne alguns arquivos de terceiros usados para instalar e operar a Elgin L42PRO FULL. Os componentes listados abaixo **não pertencem ao projeto** e permanecem com todos os direitos reservados aos seus respectivos titulares. Eles **não são licenciados sob a MIT** e são incluídos apenas para uso com o equipamento Elgin.

## Driver oficial Elgin L42PRO FULL

- **Arquivos não versionados no Git:** o PPD e o filtro ficam apenas na máquina local, em:
  - `vendor/elgin-driver/ppd/l42profull.ppd`
  - `vendor/elgin-driver/filter/raster-zpl`
- **Origem:** pacote `L42PRO FULL_linux_driver_v1.0.1.zip`, publicado no repositório da comunidade [ElginDeveloperCommunity/Impressoras](https://github.com/ElginDeveloperCommunity/Impressoras), em `Impressoras de Etiqueta/Elgin/L42PRO FULL/Drivers/`.
- **Direitos:** o PPD, o filtro `raster-zpl` e as marcas **Elgin** e **L42PRO FULL** são propriedade da Elgin S.A. ou de seus respectivos titulares.
- **Uso neste projeto:** o repositório não redistribui esses arquivos (`vendor/` está no `.gitignore`). O usuário obtém o pacote oficial e coloca localmente os arquivos sem modificação (MD5 e SHA-256 conferidos no build) para permitir a instalação offline do driver no CUPS. Passo a passo em [`docs/driver-oficial.md`](docs/driver-oficial.md).

## Firmware da impressora

O arquivo de firmware `.ext4` (por exemplo, `L42PRO FULL_V10.02.93D.ext4`) **não é distribuído neste repositório**. Ele é conteúdo proprietário da Elgin e deve ser obtido pelo usuário junto à Elgin ou por meio do utilitário oficial. O projeto apenas lê, valida e envia o arquivo escolhido pelo usuário.

## Utilitário oficial para Windows

O `L42 Utility.exe` e seus arquivos de instalação **não são incluídos neste repositório**. Quando usados, são instalados separadamente pelo usuário a partir da origem oficial da Elgin; todos os direitos permanecem com a Elgin.

## Dependências e ferramentas externas

Python, Tkinter, CUPS, Samba, `pyusb`, MkDocs Material e demais bibliotecas ou pacotes do sistema citados na documentação pertencem aos seus respectivos autores e são regidos por suas próprias licenças.

Os pacotes `.deb` em `packaging/deps-mint/` (`blt`, `libtk8.6`, `python3-tk`, `python3-usb`, `tk8.6-blt2.5`) são pacotes de terceiros das distribuições Debian/Ubuntu, redistribuídos sem modificação para permitir a instalação offline; cada um mantém sua própria licença e avisos de copyright.

## Remoção

Se você é titular de direitos de algum arquivo incluído aqui e deseja que ele seja removido, abra uma issue no repositório do projeto ou entre em contato com o mantenedor.
