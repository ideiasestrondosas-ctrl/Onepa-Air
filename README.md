# Onepa Air

Software de playout profissional para emissão linear multi-canal.

**Site:** https://onepaair.com

## Licença (visível a todos)

| Item | Valor |
|------|-------|
| Tipo | **EULA proprietária** Onepa Air |
| Estado | **Pré-aplicada / assigned** na edição pública |
| Limite | Até **2 canais ON AIR** em simultâneo |
| Texto integral | **[EULA.md](./EULA.md)** |
| Aviso curto | **[LICENSE](./LICENSE)** |

Ao descarregar ou usar os binários deste repositório, aceita a [EULA](./EULA.md). O código-fonte **não** é distribuído. Não é necessário License Manager para a edição pública de 2 canais.

---

## Descrição

Onepa Air é software de playout profissional com live air, playlist e schedule automation, media library, CG overlays, EPG, as-run logs, console de operador e Host Admin. Alvo principal: Windows NUC, dual 1080p @ 25fps (AMD AMF). Protocolos de saída: SRT, RTMP, HLS.

---

## Download

Baixe o **runtime completo** mais recente na secção de **[Releases](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/releases)**:

| Ficheiro | Conteúdo |
|----------|----------|
| `onepa-air-windows-amd64.zip` | Runtime Windows (recomendado) |
| `onepa-air-linux-amd64.zip` | Runtime Linux (recomendado) |

Cada zip inclui: `onepa-control`, Operator UI, MediaMTX, FFmpeg/ffprobe, config e scripts de arranque. Também há binários soltos (`onepa-control-*`) para utilizadores avançados — **não** bastam sozinhos para a UI.

Verifique a integridade com `SHA256SUMS.txt`.

---

## Instalação

1. Descarregue o zip do seu sistema operativo.
2. Leia e aceite a **[EULA](./EULA.md)** (licença já atribuída até 2 canais).
3. Extraia o zip para uma pasta (ex.: `C:\OnepaAir` ou `~/onepa-air`).
4. Inicie:
   - **Windows:** `scripts\run.bat`
   - **Linux:** `bash scripts/run.sh`
5. Abra no browser: `http://127.0.0.1:8080/`
6. **Altere as credenciais de acesso no primeiro uso.**

Parar: `scripts\stop.bat` (Windows) ou `bash scripts/stop.sh` (Linux).

---

## Especificação técnica (edição pública)

| Item | Valor |
|------|-------|
| Produto | Onepa Air |
| Plataformas | Windows 10/11, Linux (Ubuntu) |
| Alvo principal | Windows NUC, dual 1080p @ 25fps, AMD AMF |
| Protocolos de saída | SRT, RTMP, HLS |
| Canais máximos (edição pública) | 2 em simultâneo |
| Interface | UI de operador via navegador (`http://127.0.0.1:8080/`) |
| Licença | [EULA proprietária](./EULA.md), pré-aplicada (até 2 canais) |
| Suporte | Issues neste repositório |
| Código-fonte | Fechado (não distribuído) |

---

## Suporte

Reporte bugs ou peça ajuda através da secção de **[Issues](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/issues)**.

Não partilhe tokens, passwords nem ficheiros de diagnóstico com credenciais reais nas Issues.
