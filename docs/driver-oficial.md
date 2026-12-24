# Driver oficial da Elgin (arquivos locais)

O driver oficial da Elgin L42PRO FULL (PPD `l42profull.ppd` + filtro
`raster-zpl`) **não é versionado neste repositório**, porque pertence à
Elgin e não é coberto pela licença MIT do projeto. Ele fica apenas na sua
máquina, em `vendor/elgin-driver/`, que está no `.gitignore`.

Para compilar os pacotes, usar o instalador offline ou instalar o driver
pela aba **Status → Driver e rede**, coloque os arquivos oficiais nessa
pasta.

## Origem

Baixe o pacote oficial `L42PRO FULL_linux_driver_v1.0.1.zip` no repositório
comunitário [ElginDeveloperCommunity/Impressoras](https://github.com/ElginDeveloperCommunity/Impressoras),
no caminho:

```text
Impressoras de Etiqueta/Elgin/L42PRO FULL/Drivers/L42PRO FULL_linux_driver_v1.0.1.zip
```

Extraia o ZIP e copie os dois arquivos para a estrutura abaixo, **mantendo
os nomes e as pastas**:

```text
vendor/elgin-driver/
├── ppd/
│   └── l42profull.ppd          ← ppd/l42profull.ppd do ZIP
└── filter/
    └── raster-zpl              ← setup/x64/raster-zpl do ZIP (executável)
```

No Terminal, a partir da raiz do projeto:

```bash
mkdir -p vendor/elgin-driver/ppd vendor/elgin-driver/filter
cp /caminho/extraido/ppd/l42profull.ppd vendor/elgin-driver/ppd/
cp /caminho/extraido/setup/x64/raster-zpl vendor/elgin-driver/filter/
chmod 755 vendor/elgin-driver/filter/raster-zpl
```

## Conferir os arquivos

Os hashes dos arquivos oficiais usados no projeto são:

| Arquivo | MD5 | SHA-256 |
|---|---|---|
| `ppd/l42profull.ppd` | `e72927bbde868b1c480c85fe48de9edb` | — |
| `filter/raster-zpl` | `0b5d2b42d980fcf202e7b291ef3b74b8` | `9b94b8cdcbf9480c1defe905debb89e013f335602b071cc602f77af689394a39` |

```bash
md5sum vendor/elgin-driver/ppd/l42profull.ppd vendor/elgin-driver/filter/raster-zpl
sha256sum vendor/elgin-driver/filter/raster-zpl
```

O build dos pacotes (`bash packaging/build_pacotes.sh`) confere o SHA-256
do `raster-zpl` e para com erro se o arquivo estiver ausente ou diferente.

## Compilar e instalar depois

Com os arquivos locais no lugar:

```bash
bash packaging/build_pacotes.sh
```

Isso gera o `.deb`, o `.tar.gz` e o instalador offline em `dist/`. O
instalador offline (`scripts/instalacao/instalar_l42pro_mint.sh`) também é
gerado localmente e não é versionado no Git, pois embute o pacote com o
driver.

Para instalar o driver sem compilar o pacote, use o botão **Instalar driver
oficial** na aba **Status → Driver e rede** ou rode:

```bash
sudo scripts/instalacao/instalar_driver.sh --criar-fila
```

## Direitos

O PPD, o filtro `raster-zpl` e as marcas **Elgin** e **L42PRO FULL** são
propriedade da Elgin S.A. ou de seus respectivos titulares. Eles não
pertencem ao projeto e não são licenciados sob a MIT. Veja
`THIRD_PARTY_NOTICES.md` na raiz do repositório.

Se você publicar pacotes prontos (`.deb`, instalador offline ou `dist/`) em
releases, eles conterão o driver oficial local: avalie os termos de
redistribuição da Elgin antes de publicá-los.
