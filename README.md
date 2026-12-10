# Ciência de Dados

Exercícios e projetos da disciplina de Ciência de Dados, organizados por unidade.

**Aluna:** Hanna Vitória de Oliveira Silva
**Matrícula:** 20260040696

## Sumário

- [Unidade_01](Unidade_01/)
  - [Aulas 1 e 2: ferramentas, ambiente, versionamento e dados tabulares](Unidade_01/aula_pratica_01/)
  - [Aula 3: análise de vendas do Online Retail](Unidade_01/aula_pratica_02/)
  - [Tarefa da Unidade 1: imóveis de São Paulo](Unidade_01/Tarefa_Unidade_1/)
  - [Projeto próprio: docentes da UFRN](Unidade_01/Professores_ufrn/)
- [Unidade_02](Unidade_02/)
  - [Aula 6: imputação e normalização de dados](Unidade_02/aula_pratica_06/)
  - [Aula 7: inferência estatística](Unidade_02/aula_pratica_07/)
  - [Aula 8: testes paramétricos](Unidade_02/aula_pratica_08/)
  - [Aula 9: testes não paramétricos](Unidade_02/aula_pratica_09/)
  - [Aula 10: regressão linear](Unidade_02/aula_pratica_10/)
  - [Aula 11: aprendizado não supervisionado](Unidade_02/aula_pratica_11/)
- [Como executar](#como-executar)
- [Dados](#dados)

## Organização do repositório

```
Unidade_01/
├── aula_pratica_01/
│   ├── exercicio_aula01.ipynb
│   └── exercicio_aula02.ipynb
├── aula_pratica_02/
│   └── exercicio_aula_03.ipynb
├── Tarefa_Unidade_1/
├── Professores_ufrn/
└── data/                 (não versionada)
Unidade_02/
├── aula_pratica_06/ ... aula_pratica_11/
└── data/
    └── tcga/             (única pasta de dados versionada)
requirements.txt
README.md
```

Cada unidade tem sua pasta, e dentro dela cada aula prática fica em uma subpasta própria com os notebooks daquela aula. Os nomes de pastas e arquivos seguem um padrão sem espaços, acentos ou caracteres especiais. Os commits foram feitos ao longo das aulas, conforme cada tarefa era concluída, para manter o histórico do desenvolvimento.

## Conteúdo

### Unidade_01

| Pasta | Conteúdo |
|---|---|
| `aula_pratica_01/` | `exercicio_aula01.ipynb` (aula 1: ferramentas, ambiente e versionamento) e `exercicio_aula02.ipynb` (aula 2: introdução aos dados tabulares) |
| `aula_pratica_02/` | `exercicio_aula_03.ipynb` (aula 3: análise de vendas do Online Retail) |
| `Tarefa_Unidade_1/` | Atividade prática com a base de imóveis de São Paulo |
| `Professores_ufrn/` | Projeto próprio: análise exploratória dos docentes da UFRN |

### Unidade_02

| Pasta | Conteúdo |
|---|---|
| `aula_pratica_06/` | Imputação e normalização de dados |
| `aula_pratica_07/` | Inferência estatística |
| `aula_pratica_08/` | Testes paramétricos |
| `aula_pratica_09/` | Testes não paramétricos |
| `aula_pratica_10/` | Regressão linear |
| `aula_pratica_11/` | Aprendizado não supervisionado |
| `data/` | Bases usadas nas aulas da unidade (ver seção Dados) |

## Como executar

```
uv venv
.venv\Scripts\activate
uv pip install -r requirements.txt
```

Os notebooks usam caminhos relativos à própria pasta, então devem ser abertos e executados a partir de onde estão.

As aulas 1 e 2 registram os comandos de terminal usados para montar o projeto (git, uv, download dos dados) e não foram feitas para serem executadas de novo.

## Dados

As pastas `data/` não são versionadas, com exceção de `Unidade_02/data/tcga/`.

**Online Retail (Unidade_01, aulas 2 e 3).**
Dataset Online Retail (UCI Machine Learning Repository, id 352).
Licença CC BY 4.0. Citação: Chen, D. (2015). Online Retail. UCI.
Download: https://archive.ics.uci.edu/dataset/352/online+retail
Após baixar, descompacte em `Unidade_01/data/` e renomeie para `online_retail.xlsx`.

**Bases da Unidade_02 (aulas 6 a 9).**
Fornecidas nos materiais da disciplina. Devem ficar em `Unidade_02/data/` com estes nomes:

- `imoveis_sao_paulo.csv` (mesmo arquivo de `Unidade_01/Tarefa_Unidade_1/`)
- `mtcars.csv`
- `iris.csv`
- `penguins - penguins.csv`
- `sleep - sleep.csv`
- `titanic - titanic.csv`

**California Housing (aula 10).** O próprio notebook baixa a base pelo scikit-learn (`fetch_california_housing`) e salva em `Unidade_02/data/california_housing.csv`.

**TCGA-BRCA (aula 11).** Já está no repositório, em `Unidade_02/data/tcga/`. O script `preparar_dados.py` mostra como os arquivos foram gerados.

**Docentes da UFRN.** Instruções no README de `Unidade_01/Professores_ufrn/`.

## Transparência sobre uso de IA

Foi utilizada a IA Claude para revisar a organização do código, tirar dúvidas do conteúdo e criar o README.