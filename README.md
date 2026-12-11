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

Baixe o runtime mais recente na secção de **[Releases](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/releases)**.

Cada release inclui:
- Binários compilados (Windows e Linux) com teto **fixo de 2 canais** (não configurável nesta edição)
- SHA-256 de cada ficheiro
- Changelog público
- Licença EULA pré-aplicada / assigned (até 2 canais ON AIR)

---

## Instalação (resumida)

1. Descarregue o runtime para o seu sistema operativo da página de Releases.
2. Leia e aceite a **[EULA](./EULA.md)** (licença já atribuída até 2 canais).
3. Extraia o ficheiro.
4. Inicie:
   - **Windows:** `scripts\run.bat`
   - **Linux/macOS:** `bash scripts/run.sh`
5. Abra no browser: `http://127.0.0.1:8080/`
6. **Altere as credenciais de acesso no primeiro uso.**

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
