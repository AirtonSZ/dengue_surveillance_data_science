# Dengue Surveillance: Data Science for Public Health

## Overview

This project applies Data Science and Machine Learning techniques to Brazil's dengue surveillance data, aiming to identify municipalities and epidemiological weeks at higher risk of severe dengue cases.

Using notifications from the Brazilian Notifiable Diseases Information System (SINAN), the project explores epidemiological patterns, characterizes the distribution of dengue cases across Brazilian regions, and develops predictive models to anticipate municipalities with a high proportion of severe cases.

The ultimate goal is to demonstrate how data-driven approaches can support epidemiological surveillance, improve risk assessment, and help public health authorities prioritize monitoring efforts.

## Methodology

The project is organized into two main stages:

### 1. Exploratory Data Analysis and Epidemiological Characterization

The first stage focuses on data preparation, cleaning, feature engineering, and exploratory analysis.

Key analyses include:
- Distribution of confirmed and severe dengue cases by Brazilian state.
- Weekly epidemiological trends and temporal patterns.
- Monthly distribution of cases across states.
- Dengue serotype distribution by geographical region.
- Proportion of severe cases and hospitalizations across age groups.

### 2. Predictive Modeling

The second stage develops classification models to anticipate municipalities with a high proportion of severe dengue cases in subsequent epidemiological weeks.

The modeling pipeline includes:

- Data filtering and preparation.
- Municipality-level and epidemiological-week aggregation.
- Feature engineering using historical case counts, severity proportions, temporal patterns, and demographic indicators.
- Construction of training and testing datasets based on chronological separation.
- Model training and comparison.
    - **Logistic Regression:** A statistical classification baseline.
    - **Random Forest:** An ensemble learning model capable of capturing nonlinear relationships.
    - **Persistence Baseline:** A reference approach based on the continuation of previously observed high-severity patterns.

## Repository Structure

```text
dengue_surveillance_data_science/
│
├── download_data.ipynb      # Downloads and extracts the SINAN dataset
├── characterization.ipynb   # Epidemiological characterization and EDA
├── modelling.ipynb          # Feature engineering and predictive modeling
├── requirements.txt         # Python dependencies
└── README.md                # Project documentation
```

## Technologies

- **Python:** Main programming language.
- **Pandas & NumPy:** Data manipulation and numerical processing.
- **Matplotlib & Seaborn:** Data visualization.
- **Scikit-learn:** Machine learning pipelines, classification models, and evaluation metrics.
- **Tableau:** Data visualization and dashboard development using exported datasets.
- **Jupyter Notebook:** Interactive development and analysis.

## Getting Started

### Prerequisites

- Python 3.9 or later (adjust according to your tested environment).
- Jupyter Notebook or JupyterLab.
- Access to the required SINAN dengue notification dataset.

### Installation

Clone the repository:

```bash
git clone https://github.com/AirtonSZ/dengue_surveillance_data_science.git

cd dengue_surveillance_data_science
```

Prepare the virtual environment:

```bash
python -m venv .venv
source .venv/Scripts/activte
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### Data Acquisition

The project includes an automated data acquisition notebook that downloads the 2026 SINAN dengue notification dataset directly from the Brazilian Ministry of Health's public data repository.

The notebook retrieves the compressed CSV file and extracts it into the `dengue_sinan/` directory.

Source:
[DATASUS – SINAN Dengue Dataset](https://s3.sa-east-1.amazonaws.com/ckan.saude.gov.br/SINAN/Dengue/csv/DENGBR26.csv.zip)

The resulting dataset is saved as:

```text
dengue_sinan/DENGBR26.csv
```

No manual dataset download is required.

### Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Execute the notebooks in the following order:

1. `download_data.ipynb` – Downloads and extracts the raw SINAN dengue notification dataset.
2. `characterization.ipynb` – Performs data preparation, epidemiological characterization, and generates datasets for Tableau.
3. `modelling.ipynb` – Performs municipality-level aggregation, feature engineering, classification, and model evaluation.

The generated datasets are organized into the following directories:

- `dengue_sinan/`: Raw dengue notification data downloaded from SINAN.
- `tableau_data/`: Processed datasets, epidemiological summaries, model comparison results, and data for Precision-Recall and ROC curves.

## Data Source

The project uses dengue notification records from Brazil's Notifiable Diseases Information System (SINAN).

Official data source:

[DATASUS – Brazilian Health Informatics Department](https://datasus.saude.gov.br/)

## Disclaimer

This project is intended for educational, research, and analytical purposes. The predictive models are exploratory tools and should not be interpreted as clinical diagnostic systems or official epidemiological forecasts.

Model predictions do not replace epidemiological expertise or public health decision-making.

---

**Authors:**
- [Airton de Souza Oliveira](https://github.com/AirtonSZ)
- [Daniel Marçal Nogueira](https://github.com/1nog)
- [Tarabey Brito](https://github.com/tarabeybrito)

**Project:** Data Science | Machine Learning | Public Health | Epidemiological Surveillance