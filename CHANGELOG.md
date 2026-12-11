# Changelog público — Onepa Air

Versões publicadas no repositório público Onepa Air.

## public-v0.1.5 (runtime completo)

- Zips `onepa-air-windows-amd64.zip` / `onepa-air-linux-amd64.zip` com Operator UI, MediaMTX, FFmpeg/ffprobe, config e `scripts/run.*`
- Corrige o 404 em `http://127.0.0.1:8080/` quando se corria só o `.exe` solto
- README alinhado: use o zip, não só o binário `onepa-control-*`
- Mantém bake `public-2ch` / stamp `public-2ch-locked` + verify de conteúdo do zip

## public-v0.1.4 (primeiro publish real — verify verde)

- Binários Linux + Windows com `CapacityProfile=public-2ch` + `ReleaseChannel=release` + stamp `public-2ch-locked`
- Verificação via `--buildinfo` (Go 1.26+ já não mostra `-X` em `go version -m`)
- Teto fixo de **2 canais / 2 ON AIR / 2 running** — não alterável nesta edição
- EULA proprietária pré-aplicada / assigned (`EULA.md`)
- SHA-256 (`SHA256SUMS.txt`) com paths flat (basename) alinhados aos assets da Release
- Automação: apenas tag `public-vX.Y.Z`; verify job no público

## public-v0.1.3

- Publish dos binários OK; verify falhou porque `SHA256SUMS` listava `provenance/build-manifest.json` e o asset na Release é `build-manifest.json`

## public-v* (espelho público)

- Tags de publicação: `public-v*` (não usa `v1.76.0-alpha.*` do privado)
- Workflow com verify no repositório público após a Release

## docs (EULA)

- EULA proprietária publicada em `EULA.md` (visível a todos)
- Aviso `LICENSE` com grant pré-aplicado / assigned até 2 canais ON AIR
- README com secção de licença em destaque + link para a EULA

---

> Este changelog é curado manualmente. Não contém mensagens de commit internas do repositório privado.
