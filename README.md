# Parent Perceptions of Online Gaming

A data-analysis project exploring how parents perceive online gaming, including its benefits, risks, family impact, and the role of parent engagement and household rules.

[![Python](https://img.shields.io/badge/Python-3.14-blue)](#tech-stack)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)](#project-files)
[![License](https://img.shields.io/badge/License-Not%20specified-lightgrey)](#license)

## Overview

This repository contains a reproducible analysis of **100 parent survey responses** collected in **December 2020**. The survey examines whether children play online games, parents’ attitudes toward gaming, fears and perceived family impact, and the rules used at home.

A major limitation of the form is branching: **33 respondents** said their child does not play online games, so the detailed attitude, fear, impact, and parent-role sections apply to **67 gaming households** (45 “Yes” and 22 “Sometimes”).

## Key statistics

| Metric | Result |
|---|---:|
| Total responses | 100 |
| Gaming households | 67 |
| Children play online games — Yes | 45% |
| Children play online games — Sometimes | 22% |
| Children do not play online games | 33% |
| Mean benefit-belief score | 3.03 / 5 |
| Mean risk-belief score | 3.68 / 5 |
| Parents reporting medium/high addiction fear | 94% |
| Parents reporting academic-performance fear | 91% |
| Parents who co-play with their children | 32% |
| Parents who consider rules necessary | 65% |
| Respondents reporting no household rules | 20% |

### Notable findings

- **Risk-first mindset:** 86.6% agree that gaming can be distracting and 71.6% believe it requires parental supervision.
- **Widespread fear:** 94% report medium or high fear of addiction, while 88.1% worry about age-inappropriate content.
- **Parent engagement:** Greater engagement is associated with lower fear (`r ≈ -0.32`). Fear is lower among co-playing parents (2.14 vs. 2.42), though this association is observational.
- **Rules:** Specific limits are unevenly applied—only 25–40% report a particular type of rule.
- **Family impact:** 80.6–91.0% report at least some frustration, conflict, or parent–child strain.
- **Popular mentions:** Candy Crush (13), PUBG (12), Among Us (8), and Free Fire (7).

See [`FINDINGS.md`](FINDINGS.md) for the complete analysis brief and suggested public-facing narrative.

## Tech stack

- **Language:** Python
- **Environment:** Jupyter Notebook
- **Data analysis:** pandas and NumPy
- **Visualization:** Matplotlib and Seaborn
- **Data format:** CSV and JSON
- **Report output:** PNG and PDF

## Project files

| File | Description |
|---|---|
| [`01_survey_analysis.ipynb`](01_survey_analysis.ipynb) | Loads the survey, maps response scales, calculates summary statistics, and writes `stats.json`. |
| [`02_generate_deliverables.ipynb`](02_generate_deliverables.ipynb) | Creates the infographic and supporting findings PDFs. |
| [`yourdost_survey.csv`](yourdost_survey.csv) | Raw 2020 survey export (100 responses, 38 columns). |
| [`stats.json`](stats.json) | Machine-readable calculated statistics. |
| [`FINDINGS.md`](FINDINGS.md) | Summary of key findings, methodology, limitations, and recommendations. |
| [`requirements.txt`](requirements.txt) | Python package dependencies. |

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/rishig2003/Parent-Gaming-survey_analysis.git
cd Parent-Gaming-survey_analysis
```

### 2. Create and activate a virtual environment

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install jupyter
```

## Usage

### Run the analysis

Launch Jupyter:

```bash
jupyter notebook
```

Open and run [`01_survey_analysis.ipynb`](01_survey_analysis.ipynb) first. It reads `yourdost_survey.csv` and generates `stats.json`.

### Generate deliverables

Open and run [`02_generate_deliverables.ipynb`](02_generate_deliverables.ipynb) after the data is available. The notebook searches for the CSV and generates:

- `parents_online_gaming_infographic.png`
- `parents_online_gaming_infographic.pdf`
- `parents_online_gaming_findings.pdf`

## Methodology

- **Agreement items** are mapped from 1 (`Strongly Disagree`) to 5 (`Strongly Agree`).
- **Fear items** are mapped from 0 (`No fear`) to 3 (`High fear`).
- **Family-impact items** are mapped from 0 (`No impact`) to 3 (`High impact`).
- Responses marked “Yes” or “Sometimes” when asked whether a child plays games are grouped as **gaming households**.
- The engagement score combines positive role measures and subtracts reported lack of interest.
- The project reports descriptive and correlational results; it does not establish causation.

## Limitations

- The survey uses a convenience sample and may be metro-skewed.
- It is a small, self-reported dataset collected in December 2020.
- Gaming-attitude results are limited to 67 gaming households.
- Demographic fields contain missing values.
- Some child-age categories are ambiguous, including “Adults (18 years and above).”
- Associations do not prove that co-play or other engagement directly changes fear or family conflict.

## Deliverables

- Analysis notebook
- Structured statistics in JSON
- Social/print infographic
- Three-part findings PDF
- Written research brief

## Contributing

Contributions are welcome. Potential improvements include adding a `pyproject.toml`, pinning dependency versions, improving notebook path handling, adding unit tests for calculations, or publishing a cleaned dataset schema.

## License

No license has been specified for this repository. All rights remain with the repository owner unless a license is added.
