# LogicSet Modpack

Este repositório distribui versões do modpack LogicSet para Torchlight II.
Ele não é uma aplicação e não contém código, dependências ou configuração de
build.

O LogicSet Launcher consulta o arquivo `manifest.json` para identificar a
versão disponível, verificar os requisitos de instalação e localizar o pacote
correto para download.

Os arquivos `.zip` do modpack são publicados como assets em GitHub Releases.
O manifesto aponta para o asset correspondente a cada versão.

## Versioning

As versões seguem o formato Semantic Versioning (`MAJOR.MINOR.PATCH`), por
exemplo, `0.1.0`.

Cada release deve usar uma tag com o prefixo `v`, como `v0.1.0`, enquanto o
campo `version` do manifesto deve conter apenas o número da versão.

## Release files

Cada GitHub Release deve incluir o arquivo `.zip` completo do modpack. O nome
recomendado é:

```text
logicset-modpack-<version>.zip
```

Por exemplo:

```text
logicset-modpack-0.1.0.zip
```

Antes da publicação, `downloadUrl`, `sha256` e `sizeBytes` devem ser
atualizados no manifesto para refletir o arquivo real da release.

## Manifest fields

- `modpackName`: nome público do modpack.
- `version`: versão disponível do modpack.
- `channel`: canal de distribuição, como `stable`.
- `downloadUrl`: URL direta do arquivo `.zip` publicado na GitHub Release.
- `sha256`: hash SHA-256 do arquivo `.zip`, usado para verificar sua
  integridade.
- `sizeBytes`: tamanho do arquivo `.zip` em bytes.
- `requiredLauncherVersion`: versão mínima do LogicSet Launcher necessária
  para instalar o modpack.
- `notes`: resumo ou observações sobre a versão.
- `files`: lista dos arquivos esperados dentro do modpack.
- `files[].relativePath`: caminho do arquivo relativo ao diretório de
  instalação.
- `files[].sha256`: hash SHA-256 do arquivo individual.
- `files[].sizeBytes`: tamanho do arquivo individual em bytes.
