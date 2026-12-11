# Onepa Air

Software de playout profissional para emissão linear multi-canal.

**Site:** https://onepaair.com

---

## Descrição

Onepa Air é software de playout profissional com live air, playlist e schedule automation, media library, CG overlays, EPG, as-run logs, console de operador e Host Admin. Alvo principal: Windows NUC, dual 1080p @ 25fps (AMD AMF). Protocolos de saída: SRT, RTMP, HLS.

---

## Download

Baixe o runtime mais recente na secção de **[Releases](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/releases)**.

Cada release inclui:
- Binários compilados (Windows e Linux)
- SHA-256 de cada ficheiro
- Changelog público

---

## Instalação (resumida)

1. Descarregue o runtime para o seu sistema operativo da página de Releases.
2. Extraia o ficheiro.
3. Inicie:
   - **Windows:** `scripts\run.bat`
   - **Linux/macOS:** `bash scripts/run.sh`
4. Abra no browser: `http://127.0.0.1:8080/`
5. **Altere as credenciais de acesso no primeiro uso.**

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
| Licença | EULA proprietária, pré-aplicada (até 2 canais) |
| Suporte | Issues neste repositório |
| Código-fonte | Fechado (não distribuído) |

---

## Suporte

Reporte bugs ou peça ajuda através da secção de **[Issues](https://github.com/ideiasestrondosas-ctrl/Onepa-Air/issues)**.

Não partilhe tokens, passwords nem ficheiros de diagnóstico com credenciais reais nas Issues.

---

## Licença

Os binários distribuídos neste repositório estão sujeitos a uma **EULA proprietária ONEPA Air** (até 2 canais em simultâneo, não redistribuição, não engenharia reversa). O código-fonte não é distribuído publicamente.
