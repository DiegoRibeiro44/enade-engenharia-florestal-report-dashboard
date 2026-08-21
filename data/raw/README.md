# Dados Brutos

Este projeto usa os **Microdados do ENADE 2017** (INEP) — arquivo
`microdados-enade-2017.txt` (~246 MB, separador `;`).

Por ser grande, o arquivo **não é versionado** (ver `.gitignore`). Baixe os microdados do
ENADE 2017 no portal de dados abertos do INEP e coloque o arquivo `microdados-enade-2017.txt`
nesta pasta (`data/raw/`):

<https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enade>

O código lê o caminho relativo `../data/raw/microdados-enade-2017.txt` a partir de `src/`.
Este projeto filtra o grupo de **Engenharia Florestal** (`CO_GRUPO == 6405`).
