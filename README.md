# ENADE Engenharia Florestal — Relatório e Dashboard

Projeto de análise de dados em **R** sobre os estudantes de Engenharia Florestal no ENADE 2017, com dois produtos: um relatório analítico e um dashboard interativo.

## Problema resolvido

Explorar o perfil e o desempenho dos estudantes do curso, produzindo estatísticas descritivas e visualizações para comunicação dos resultados.

## Abordagem

- leitura dos microdados do ENADE a partir de `data/raw/`;
- filtragem do grupo `6405` (Engenharia Florestal);
- transformação de variáveis categóricas;
- geração de métricas descritivas, tabelas, gráficos e um dashboard.

## Stack

- R (>= 4.0)
- R Markdown, rmdformats, Flexdashboard
- ggplot2, plotly, dplyr, Hmisc, DescTools, kableExtra, gridExtra

O `packages.R` instala automaticamente o que faltar.

## Estrutura

```text
enade-engenharia-florestal-report-dashboard/
├── README.md
├── packages.R
├── data/
│   └── raw/
│       ├── README.md                     # instruções de download
│       └── microdados-enade-2017.txt     # não versionado (~246 MB)
├── outputs/
│   ├── enade-engenharia-florestal-relatorio.html
│   └── enade-engenharia-florestal-dashboard.html
└── src/
    ├── enade_engenharia_florestal_relatorio.Rmd
    ├── enade_engenharia_florestal_dashboard.Rmd
    └── style.css
```

## Dados

Usa os **Microdados do ENADE 2017** (INEP). Baixe `microdados-enade-2017.txt` e coloque em
`data/raw/` — instruções e link em [`data/raw/README.md`](data/raw/README.md). O arquivo não é
versionado por ser grande (~246 MB); os `.Rmd` leem o caminho relativo `../data/raw/microdados-enade-2017.txt`.

## Como executar

A partir da **raiz do projeto**:

```r
source("packages.R")
rmarkdown::render("src/enade_engenharia_florestal_relatorio.Rmd",
                  output_file = "enade-engenharia-florestal-relatorio.html", output_dir = "outputs")
rmarkdown::render("src/enade_engenharia_florestal_dashboard.Rmd",
                  output_file = "enade-engenharia-florestal-dashboard.html", output_dir = "outputs")
```

## Resultado esperado

- `outputs/enade-engenharia-florestal-relatorio.html` — relatório analítico;
- `outputs/enade-engenharia-florestal-dashboard.html` — dashboard interativo.
