<!-- ============================================================ -->
<!--                  🇧🇷  VERSÃO EM PORTUGUÊS                   -->
<!-- ============================================================ -->

<div align="center">

# 🏥 ETL & Análise Estatística — Dataset de Saúde (Healthcare)

**Pipeline de tratamento de dados, engenharia de atributos e análise estatística aplicados ao setor de saúde.**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

</div>

---

## 📋 Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Pré-requisitos e Instalação](#-pré-requisitos-e-instalação)
- [Como Executar](#-como-executar)
- [Estrutura do Pipeline](#-estrutura-do-pipeline)
- [Autor](#-autor)

---

## 📖 Sobre o Projeto

Este projeto demonstra a construção de um pipeline de ETL (Extração, Transformação e Carga) integrado a uma análise estatística descritiva e visualização de dados de admissões hospitalares. O pipeline processa registros de pacientes, realiza tratamento de dados brutos e plota a distribuição demográfica dos pacientes atendidos.

---

## ✨ Funcionalidades

- **Ingestão de dados brutos** — Clonagem do repositório público contendo o dataset (`healthcare_dataset.csv`) e leitura via Pandas.
- **Transformação e Limpeza de Dados:**
  - Padronização de nomes de pacientes no formato padrão capitalizado (Title Case).
  - Conversão de strings de data para objetos `datetime`.
  - Criação da coluna derivada `Days Hospitalized` (tempo total de hospitalização em dias).
  - Arredondamento do valor de faturamento (`Billing Amount`) para 2 casas decimais.
  - Eliminação de registros duplicados e tratamento de anomalias de faturamento.
- **Carga (Load)** — Exportação do DataFrame higienizado para um novo arquivo CSV (`healthcare_clean.csv`).
- **Análise Estatística** — Geração de resumos descritivos (numéricos e de categorias) com `describe()`.
- **Visualização de Dados** — Histograma estilizado com curva de densidade estimada (KDE) da idade dos pacientes utilizando um degradê dinâmico na paleta `flare`.

---

## 🛠️ Tecnologias Utilizadas

| Ferramenta / Biblioteca | Finalidade |
|---|---|
| **Python 3.x** | Linguagem base do projeto |
| **Jupyter Notebook** | Ambiente de desenvolvimento interativo |
| **Pandas** | Manipulação, limpeza e transformação de dados |
| **NumPy** | Operações matriciais e tratamento de dados ausentes |
| **Matplotlib** | Engine de plotagem gráfica |
| **Seaborn** | Estilização avançada e gráficos estatísticos (KDE/Hist) |

---

## 📦 Pré-requisitos e Instalação

### 1. Clonar o repositório

```bash
git clone https://github.com/Pedro-Bonavita/data-engineering-core.git
cd data-engineering-core/pipelines
```

### 2. Configurar o ambiente virtual (recomendado)

```bash
# Criar ambiente virtual
python -m venv venv

# Ativar — Windows
venv\Scripts\activate

# Ativar — Linux/macOS
source venv/bin/activate
```

### 3. Instalar dependências de execução

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

---

## 🏃 Como Executar

Abra o notebook Jupyter localmente:

```bash
jupyter notebook etl_statistics_healthcare.ipynb
```

Execute as células em ordem sequencial de cima para baixo.

---

## 🛣️ Estrutura do Pipeline

O notebook está organizado da seguinte forma:

```
[1] EXTRACT   ──► Clonagem do repositório do dataset & leitura do CSV bruto
        │
[2] TRANSFORM ──► Capitalização de nomes (Title Case)
        │          Conversão de tipos de data para datetime
        │          Engenharia de features (Dias de Hospitalização)
        │          Tratamento de casas decimais e remoção de duplicatas
        │
[3] LOAD      ──► Exportação para healthcare_clean.csv
        │
[4] ANALYZE   ──► Geração de resumos estatísticos (describe)
        │
[5] VISUALIZE ──► Histograma de idades estilizado com degradê 'flare'
```

---

## 👤 Autor

**Pedro Bonavita**  
[![GitHub](https://img.shields.io/badge/GitHub-@Pedro--Bonavita-181717?logo=github)](https://github.com/Pedro-Bonavita)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?logo=linkedin)](https://linkedin.com/in/pedro-bonavita)

---

<!-- ============================================================ -->
<!--                  🇺🇸  ENGLISH VERSION                        -->
<!-- ============================================================ -->

<div align="center">

# 🏥 ETL & Statistical Analysis — Healthcare Dataset

**Data cleaning pipeline, feature engineering, and statistical analysis applied to the healthcare sector.**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

</div>

---

## 📋 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Prerequisites & Installation](#-prerequisites--installation)
- [How to Run](#-how-to-run)
- [Pipeline Structure](#-pipeline-structure)
- [Author](#-author)

---

## 📖 About the Project

This project showcases the implementation of an ETL (Extract, Transform, and Load) pipeline coupled with descriptive statistical analysis and visualization on hospital admission records. The pipeline cleans messy patient records, computes features, and plots patient demographics.

---

## ✨ Features

- **Raw Data Ingestion** — Clones the public repository containing the raw CSV dataset (`healthcare_dataset.csv`) and loads it using Pandas.
- **Data Transformation & Cleaning:**
  - Guest names capitalization standardizing (Title Case).
  - Date string columns converted to `datetime` objects.
  - Created derived feature `Days Hospitalized` (total days between admission and discharge).
  - Rounds `Billing Amount` to 2 decimal places.
  - Duplicate record removal and billing anomaly cleanup.
- **Load** — Exports the clean DataFrame to a new CSV file (`healthcare_clean.csv`).
- **Statistical Analysis** — Generates numeric and categorical statistical summaries using `describe()`.
- **Data Visualization** — Styled frequency distribution histogram and estimated probability density function (KDE) of patient age using a dynamic color gradient matching the `flare` palette.

---

## 🛠️ Tech Stack

| Tool / Library | Purpose |
|---|---|
| **Python 3.x** | Core programming language |
| **Jupyter Notebook** | Interactive development environment |
| **Pandas** | DataFrame manipulation, cleaning, and transformation |
| **NumPy** | Vectorized operations and missing data handling |
| **Matplotlib** | Plotting engine |
| **Seaborn** | Advanced styling and statistical graphs (KDE/Hist) |

---

## 📦 Prerequisites & Installation

### 1. Clone the repository

```bash
git clone https://github.com/Pedro-Bonavita/data-engineering-core.git
cd data-engineering-core/pipelines
```

### 2. Set up virtual environment (recommended)

```bash
# Create
python -m venv venv

# Activate — Windows
venv\Scripts\activate

# Activate — Linux/macOS
source venv/bin/activate
```

### 3. Install required packages

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

---

## 🏃 How to Run

Open the Jupyter notebook locally:

```bash
jupyter notebook etl_statistics_healthcare.ipynb
```

Execute all cells in order from top to bottom.

---

## 🛣️ Pipeline Structure

The notebook stages are structured as follows:

```
[1] EXTRACT   ──► Clone repository and read raw CSV dataset
        │
[2] TRANSFORM ──► Standardize names to Title Case
        │          Convert date columns to datetime
        │          Feature engineering (Days Hospitalized)
        │          Float precision rounding and duplicates removal
        │
[3] LOAD      ──► Export to healthcare_clean.csv
        │
[4] ANALYZE   ──► Generate descriptive summaries (describe)
        │
[5] VISUALIZE ──► Age histogram styled with Seaborn 'flare' color gradient
```

---

## 👤 Author

**Pedro Bonavita**  
[![GitHub](https://img.shields.io/badge/GitHub-@Pedro--Bonavita-181717?logo=github)](https://github.com/Pedro-Bonavita)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin)](https://linkedin.com/in/pedro-bonavita)
