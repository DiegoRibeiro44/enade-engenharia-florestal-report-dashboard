# Dados Brutos

Este projeto usa os **Microdados do ENADE 2017** (INEP) — arquivo
`microdados-enade-2017.txt` (~246 MB, separador `;`).

Por ser grande, o arquivo **não é versionado** (ver `.gitignore`). O INEP hoje só oferece os microdados de 2017
divididos em vários arquivos, sem uma chave que ligue as respostas de um mesmo estudante, e este projeto precisa do
arquivo único original. Há uma cópia dele no Kaggle:

<https://www.kaggle.com/datasets/joaoavf/inep-microdados-enade-2017>

Baixe, extraia `3.DADOS/MICRODADOS_ENADE_2017.txt`, renomeie para `microdados-enade-2017.txt` e coloque
nesta pasta (`data/raw/`).

O código lê o caminho relativo `../data/raw/microdados-enade-2017.txt` a partir de `src/`.
Este projeto filtra o grupo de **Engenharia Florestal** (`CO_GRUPO == 6405`).
