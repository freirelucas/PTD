# PTD — Corpus dos Planos de Transformação Digital

Pipeline para coleta, extração e análise dos **Planos de Transformação Digital (PTDs)** dos órgãos federais brasileiros, publicados no portal [gov.br](https://www.gov.br/governodigital/pt-br/estrategias-e-governanca-digital/planos-de-transformacao-digital).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/freirelucas/PTD/blob/main/ptd_scraper.ipynb)

## Visite e explore: https://freirelucas.github.io/PTD/

## O que o corpus contém

96 órgãos federais signatários (decreto 12.198/2024). Para cada órgão são extraídos dois documentos do portal:

- **Anexo de Entregas** — tabela de produtos pactuados com a SGD/MGI, classificados por eixo da EFGD 2024-2027
- **Documento Diretivo** — tabela de gestão de riscos com probabilidade, impacto e ações de tratamento

Resultado consolidado (corpus atual, coleta de 13/12/2026):

| Métrica | Valor |
|---|---|
| Órgãos signatários | 96 |
| Entregas pactuadas | **5.125** |
| Riscos identificados | **674** |
| Cobertura entregas | 83/96 órgãos (61 próprios + 22 compartilhados) |
| Cobertura riscos | 82/96 órgãos (55 próprios + 27 compartilhados) |
| Diretivos sem tabela de risco extraível | 11 |

Sete grupos ministeriais publicam um único PDF para múltiplos órgãos (MD/MEC/MF/MMA/MT/MIDR/MDA). O pipeline detecta isso por **hash MD5** e registra os dados uma única vez sob a sigla alfabeticamente menor; os demais membros são marcados como `compartilhado` na cobertura.

## Saídas

| Arquivo | Descrição |
|---------|-----------|
| `output/deliveries.csv` / `.json` | Entregas pactuadas, concluídas e canceladas |
| `output/risks.csv` / `.json` | Riscos identificados nos Documentos Diretivos |
| `output/organs.csv` | Lista de órgãos com URLs dos PDFs |
| `output/coverage_summary.csv` | Cobertura de extração por órgão |
| `output/error_report.csv` | Erros de processamento por órgão e estágio |
| `output/data.js` | Dados consumidos pelo dashboard interativo |
| `output/statistics_summary.json` | Estatísticas agregadas |
| `output/manifest.json` | Manifesto da execução: commit do pipeline, contagens de PDFs e hash SHA-256 dos artefatos exportados |
| `output/pdf_metadata.csv` | Metadados dos PDFs (datas, tamanhos) |
| `output/figures/` | Visualizações estatísticas (SVG) |
| `output/nota_tecnica_insumos.md` | Insumos para a nota técnica — **gerado** pela célula `11e_nt_insumos.py` (métricas com definição explícita e carimbo de snapshot; não editar à mão) |
| `output/datapackage.json` | Descritor [Frictionless Data Package](https://specs.frictionlessdata.io/) (Table Schema dos CSVs) |
| `output/metadata/` | Metadados em padrões abertos: schema.org/Dataset, DCAT-AP, SKOS, JSON Schema, PROV-O, payload CKAN |
| `output/harmonized/` | Corpus harmonizado: colunas `*_normalizado` estritamente canônicas + datapackage com enums estritos + relatório auditável |

O dashboard interativo está em [`index.html`](index.html). Ele consome `output/data.js` dinamicamente — não há números hardcoded. A aba **Exportar** reúne todos os formatos (CSV, JSON, pacote harmonizado e descritores) para download.

Os descritores de dados abertos (Frictionless, schema.org, DCAT-AP, SKOS, JSON Schema, PROV-O) são gerados por [`build_metadata.py`](build_metadata.py); a versão harmonizada do corpus por [`build_corpus.py`](build_corpus.py). Documentação e linhagem em [`METADATA.md`](METADATA.md).

Para baixar **só o corpus** (sem dashboard, figuras, fila de revisão), `make corpus-zip` empacota `corpus_<snapshot>.zip` — pacote Frictionless autocontido: `deliveries`/`risks`/`organs` canônicos + `datapackage.json` + `harmonization_report.json` + `manifest.json` (proveniência).

**PDFs-fonte em cache** — os PDFs do Documento Diretivo (66 únicos, 93 órgãos) e a minuta oficial do template estão versionados em [`corpus_pdfs/`](corpus_pdfs/), com manifest de MD5 e proveniência. Download com um clique: [**main.zip**](https://github.com/freirelucas/PTD/archive/refs/heads/main.zip) (repo completo, inclui o cache). Isso torna a análise textual reprodutível mesmo quando o portal gov.br muda de estrutura (ex.: defeso eleitoral) ou renomeia arquivos — detalhes em [`corpus_pdfs/README.md`](corpus_pdfs/README.md).

## Como usar

**Princípio do projeto — transparência e reprodutibilidade científicas.**
Há uma única fonte de código (`notebook_cells/*.py`); o notebook Colab é
**gerado** dela por `build_notebook.py`, e o CI bloqueia qualquer divergência
(`notebook-consistency.yml`). Todo artefato publicado é derivável da fonte:
os CSVs pelo pipeline, os insumos da Nota Técnica pela célula `11e`
(números com definição e proveniência — editar à mão quebra um teste), os
descritores por `build_metadata.py`/`build_corpus.py`, e o
`validation_report.json` registra checksums de tudo. As três vias abaixo
executam exatamente o mesmo pipeline:

| Via | Para quê |
|---|---|
| **Colab** (badge acima) | Auditoria e reprodução por qualquer pessoa, no navegador, sem instalar nada |
| **`run_pipeline.py`** | Mesma execução, headless, na sua máquina |
| **CI sob demanda** (`monthly-refresh.yml`) | Mesma execução num runner do GitHub, por disparo manual, com PR para revisão humana |

### Google Colab

Clique no badge **Open in Colab** acima e execute as células sequencialmente. O ambiente detecta o Colab automaticamente e instala as dependências. Os PDFs são persistidos no Google Drive (`MyDrive/PTD_Scraper/`) para reutilização entre execuções.

### Publicar dados novos

Dados entram na `main` por **pull request — nunca por push direto**. O PR de
dados passa pelos mesmos checks que qualquer mudança de código (pytest,
consistência do notebook, checksums do `validation_report.json`, derivados em
dia), então um refresh parcial ou inconsistente é bloqueado antes de chegar ao
site.

**Coleta automática desligada (dez/2026).** O corpus publicado é um
snapshot fixo; o agendamento mensal foi removido. O workflow
[`monthly-refresh.yml`](.github/workflows/monthly-refresh.yml) continua
disponível **só por disparo manual** (aba Actions → *monthly data refresh* →
Run workflow): roda `run_pipeline.py --sync` num runner do GitHub e abre o PR
`data-refresh/YYYY-MM` com `output/` + `index.html` — apenas se os CSVs sem
timestamp mudaram de fato. As branches `data-refresh/*` são preservadas como
histórico de coletas. O workflow não roda em forks.

- Para o PR ser aberto, a opção *Allow GitHub Actions to create and approve
  pull requests* (Settings → Actions → General) precisa estar ligada.

- Configure o secret `DATA_REFRESH_PAT` (fine-grained PAT com Contents +
  Pull requests RW) para os checks rodarem automaticamente no PR; o
  `GITHUB_TOKEN` padrão não dispara workflows em PRs criados por ele mesmo.

**Via local (headless)** — mesma execução, na sua máquina:

```bash
python run_pipeline.py --sync               # pipeline + output/ + index.html prontos
git checkout -b data-refresh/AAAA-MM
git add output/ index.html
git commit -m "data: refresh output/ — run AAAA-MM-DD"
git push -u origin data-refresh/AAAA-MM     # e abrir PR para main
```

**Fallback — Colab** (sem ambiente local, ou gov.br bloqueando os IPs dos
runners): a célula final (`13c_publish_helper.py`) valida os 16 artefatos
essenciais (falha listando os ausentes) e empacota **todo o `output/`** em
`output_TIMESTAMP.zip`, com download automático. Num clone do repo:

```bash
unzip -o ~/Downloads/output_TIMESTAMP.zip   # sobrescreve os arquivos de output/
python build_metadata.py                    # regenera datapackage/metadata/ e o
                                            # schema.org de index.html
python build_corpus.py                      # regenera output/harmonized/
git checkout -b data-refresh/AAAA-MM
git add output/ index.html
git commit -m "data: refresh output/ — Colab run AAAA-MM-DD"
git push -u origin data-refresh/AAAA-MM     # e abrir PR para main
```

Merge do PR → GitHub Pages reflete em ~1 minuto.

### Execução local

```bash
git clone https://github.com/freirelucas/PTD.git
cd PTD
pip install -r requirements.txt
jupyter notebook ptd_scraper.ipynb
```

Para rodar o pipeline inteiro sem Jupyter (headless, mesmo fluxo do workflow de refresh):

```bash
python run_pipeline.py          # executa as células em sequência; gate de qualidade no fim
python run_pipeline.py --sync   # idem + substitui output/ do repo e regenera derivados
```

Os PDFs ficam em `ptd_output/pdfs/{diretivo,entregas}/` e os outputs em `ptd_output/output/`.

Para visualizar o dashboard:

```bash
python -m http.server
# Abrir http://localhost:8000 no navegador
```

## Pipeline

O notebook executa 13 etapas sequenciais:

1. **Setup** — Detecta ambiente (Colab/local), instala dependências
2. **Configuração** — Vocabulários canônicos, ORGAN_GROUPS, dataclasses
3. **Utilitários** — Rede, normalização, fuzzy matching
4. **Scraping** — Coleta lista de órgãos e URLs dos PDFs no gov.br
5. **Download** — Baixa PDFs com resume automático (skip se já existe)
6. **Dedup MD5** — Identifica PDFs compartilhados entre órgãos do mesmo grupo ministerial e elege um "owner" alfabético
7. **Extração** — Configura PyMuPDF `find_tables()` e detectores auxiliares
8. **Riscos** — Extrai tabelas de risco com merge multi-página, header-as-data, tabelas órfãs e consolidação multi-linha
9. **Entregas** — Extrai tabelas de entregas com mapeamento posicional para multi-página
10. **Padronização** — Normaliza vocabulário com fuzzy match contra produtos canônicos + legados
11. **Exportação** — Gera CSVs e JSONs estruturados
12. **Estatísticas** — Visualizações e dashboard de qualidade
13. **Iteração** — Fila de revisão para correções manuais

O pipeline tem **checkpoint/resume**: se interrompido, retoma do último checkpoint salvo.

## Tratamentos especiais de extração

A extração de tabelas em PDFs governamentais não é trivial — cada órgão usa templates ligeiramente diferentes. As seguintes situações são detectadas e tratadas:

| Situação | Detecção | Tratamento |
|---|---|---|
| Tabela continua na página seguinte | mesmo nº de colunas + scale values | merge automático |
| Primeira linha de continuação virou header | `_cols_are_data()` | recupera linha como dado |
| Headers genéricos `Col0\|Col1\|...` | `_is_orphan_risk_data()` | mapeamento posicional |
| Cabeçalhos parciais (`Col0\|Probabilidade de\|Col2\|...`) | falha em `_map_risk_columns` | fallback posicional |
| Tabela 6-col com ID na 1ª coluna | offset detectado por valores curtos | mapeamento posicional com offset |
| Cada risco ocupa múltiplas linhas | <40% rows com ID populado | consolida entre IDs |
| Escalas alternativas (Baixa/Média/Alta, 1-4) | `PROBABILIDADE_ALIASES`, `IMPACTO_ALIASES` | mapeamento semântico para escala SGD |
| Ações como referências numéricas (`"1, 2, 9"`) | parsing do `Referencial para ações` | substitui pelo texto integral |
| PDF compartilhado entre órgãos do grupo | hash MD5 | um owner por hash |

Resíduos marcados `needs_review=True`:

- 11 PDFs diretivos sem tabela de risco extraível: 10 escaneados sem OCR (AGU, ANVISA, FBN, FCP, FUNAI, INCRA, ITI, MAPA, MCOM, PREVIC) e a ANS, cujo link "Documento Diretivo" no portal aponta para o Anexo de Entregas. Lista completa em `output/error_report.csv`.
- 30 riscos (4,5% de 674) com probabilidade/impacto fora da escala canônica — casos genuinamente fragmentados em DNOCS, INMETRO, MPOR, CVM, CADE, PRF e outros 4 órgãos. Texto bruto preservado em `*_original`

Detalhes e histórico dos fixes em [`DECISIONS.md`](DECISIONS.md).

## Estrutura do projeto

```
PTD/
  ptd_scraper.ipynb            # Notebook principal (gerado a partir de notebook_cells/)
  build_notebook.py            # Monta o notebook a partir das células
  notebook_cells/              # Células individuais (.py e .md)
    01_setup.py                # Detecta Colab/local, instala deps
    02_config.py               # ORGAN_GROUPS, vocabulários canônicos, dataclasses
    03_utils.py                # safe_request, fuzzy_match, parse_date
    04*_scraping.*             # Lista de órgãos e URLs dos PDFs
    05*_download.*             # Download com resume
    05c_dedup.py               # Dedup MD5
    06*_docling_setup.*        # Classificadores e detectores de tabela
    07*_extract_risks.*        # Extração de riscos
    08*_extract_deliveries.*   # Extração de entregas
    09*_standardization.*      # Normalização de vocabulário
    10*_export.*               # CSV/JSON
    11*_statistics.*           # Visualizações
    11c*_dashboard_data.*      # data.js para o dashboard
    12*_iteration.*            # Review queue
  index.html                   # Dashboard interativo (consome output/data.js)
  output/                      # Dados extraídos e visualizações
  build_text_analysis.py       # Análise textual do diretivo (aba Texto Diretivo)
  build_text_embeddings.py     # Camada semântica offline (embeddings commitados)
  corpus_pdfs/                 # Cache versionado dos PDFs diretivos + minuta v2.2
  spike_s1/                    # Extração/segmentação da prosa do diretivo + dados
  DECISIONS.md                 # Histórico de decisões técnicas e bugs corrigidos
  requirements.txt             # Dependências Python
```

## Desenvolvimento

As células do notebook ficam em `notebook_cells/` como arquivos `.py` e `.md` individuais. Após editar, reconstrua o notebook:

```bash
python build_notebook.py
# ou, equivalente: make build
```

Atalho: `make commit` reconstrói o notebook, faz `git add -A` e abre o editor de commit. O CI (`.github/workflows/notebook-consistency.yml`) valida em todo push/PR que `ptd_scraper.ipynb` reflete `notebook_cells/` e bloqueia merge em caso de drift.

Para validar consistência entre código e dados commitados, rode o notebook do zero e compare:

```bash
rm -rf ptd_output/checkpoints/* ptd_output/output/*
python build_notebook.py
jupyter nbconvert --to notebook --execute ptd_scraper.ipynb
diff <(sort ptd_output/output/risks.csv) <(sort output/risks.csv)
```

Os PDFs são cacheados em `ptd_output/pdfs/`; o segundo run reutiliza-os e termina em ~3-4 minutos.

### Metadados e corpus harmonizado

Os descritores de dados abertos e a visão harmonizada são derivados de `output/` (não exigem rodar o pipeline):

```bash
make metadata   # output/datapackage.json + output/metadata/  (build_metadata.py)
make corpus     # output/harmonized/                          (build_corpus.py)
```

Ambos têm modo `--check` (usado no `pytest`) que falha se os artefatos commitados estão defasados. Detalhes e a cadeia de transformações em [`METADATA.md`](METADATA.md).

## Citação

DIREITO, Denise; SILVA, Lucas; QUEIROZ, Sérgio. **Corpus dos Planos de Transformação Digital**: extração, padronização e análise dos PTDs de 96 órgãos federais brasileiros. Brasília: Ipea, 2026. (Nota Técnica).

## Licença

Este projeto está licenciado sob a [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
