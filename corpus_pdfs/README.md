# Cache de PDFs — Documento Diretivo

Cache versionado dos PDFs **"Documento Diretivo"** dos PTDs vigentes, baixados
do portal SGD/MGI (gov.br), + a minuta oficial do template (Kit de Elaboração
PTD). Existe para que a análise textual seja **reprodutível sem depender do
portal** — que muda de estrutura (ex.: defeso eleitoral) e renomeia arquivos.

## Download com um clique

- **Tudo (repo inteiro, inclui este cache):**
  [`main.zip`](https://github.com/freirelucas/PTD/archive/refs/heads/main.zip)
- **Um PDF específico:** navegue em [`diretivo/`](./diretivo) e clique em
  *Download raw file*.

## Conteúdo

- `diretivo/<SIGLA>_diretivo.pdf` — 66 PDFs únicos (dedup por MD5) cobrindo
  93 órgãos. Grupos ministeriais (MEC, MD, MF, MMA, MIDR, MDA…) publicam um
  único PDF compartilhado: o arquivo fica sob a **menor sigla** do grupo
  (mesma política do pipeline) e o `manifest.json` mapeia todas as siglas.
- `template/docdiretivo_minuta_v2-2.docx` — minuta oficial v2.2 do Documento
  Diretivo (SGD/MGI, Kit de Elaboração PTD).
- `manifest.json` — por órgão: arquivo canônico, MD5, siglas que compartilham
  o PDF e URL original no portal.

## Lacunas conhecidas (snapshot 2026-12-13)

- **ABIN e MDIC**: sem Documento Diretivo publicado no portal (só Anexo de
  Entregas). **INCA**: listado no portal sem nenhum PDF. ANTT/DNIT/MT herdam
  o PTD dos grupos ministeriais.
- 10 diretivos são digitalizações sem OCR (AGU, ANVISA, FBN, FCP, FUNAI,
  INCRA, ITI, MAPA, MCOM, PREVIC) — presentes no cache, mas sem prosa
  extraível. O grupo MIDR (com CODEVASF, SUDAM, SUDECO, SUDENE) voltou a
  publicar diretivo pesquisável; a FUNAI passou a publicar uma digitalização.
- **ANS**: o link "Documento Diretivo" do portal aponta para o Anexo de
  Entregas v4.0 da ANS; o arquivo em `diretivo/ANS_diretivo.pdf` é esse
  anexo, tal como publicado.

## Proveniência e integridade

Baixados em 2026-12-13 pelo pipeline (`run_pipeline.py`), com o portal em
modo estruturado (página `planos-de-transformacao-digital`; PDFs sob
`planos-transformacao-digital/ptds-vigentes`). Verifique a integridade com os MD5 do `manifest.json`:

```bash
python3 - <<'EOF'
import json, hashlib
m = json.load(open("corpus_pdfs/manifest.json"))
for sigla, info in m["orgaos"].items():
    h = hashlib.md5(open("corpus_pdfs/" + info["file"], "rb").read()).hexdigest()
    assert h == info["md5"], sigla
print("Integridade OK:", len(m["orgaos"]), "órgãos")
EOF
```
