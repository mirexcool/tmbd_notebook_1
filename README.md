# Football Match Dynamics — HMM and EWMA

Group project for **Técnicas Matemáticas para Big Data (TMBD), 2026/2027**, University of Aveiro.

## Overview

This notebook compares Gaussian Hidden Markov Models (HMM) trained on raw and Exponentially Weighted Moving Average (EWMA) features to identify home dominance, balanced play and away dominance in football matches. The study uses event-level data from the 2025–2026 English Premier League season, with a chronological 80/20 match split. Shots and expected goals (xG) are used as external validation indicators, not training features.

## Requirements

- Python 3.14.7 (original notebook environment)
- pip and Jupyter
- The three prepared Parquet datasets described below

## Installation

```bash
git clone https://github.com/mirexcool/tmbd_notebook_1.git
cd tmbd_notebook_1
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name tmbd-notebook-1 --display-name "Python (TMBD Notebook 1)"
```

On Windows, activate the environment using `.venv\Scripts\activate`. The supplied requirements are a snapshot of the original macOS environment; platform-specific dependencies may need adjustment on other systems.

## Dataset

Source: [PannaData — Opta football event data](https://github.com/peteowen1/pannadata/releases/tag/opta-latest).

The notebook expects prepared EPL 2025–2026 data in the following locations, relative to the repository root:

```text
data/raw/events.parquet
data/raw/shots.parquet
data/raw/fixtures.parquet
```

Create the directory with `mkdir -p data/raw` and copy the prepared files into it. The original notebook reports 380 completed matches, 647,451 events and 9,543 shots. The source release contains broader historical data; downloading the release alone does not reproduce the prepared subset. Dataset preparation scripts are not included in the supplied project archive.

## Run the notebook

From the repository root, with the virtual environment activated:

```bash
python -m jupyter lab
```

Open `Football_HMM_EWMA_short.ipynb`, select **Python (TMBD Notebook 1)** as the kernel, then choose **Run → Run All Cells**.

Alternatively, execute the notebook from the terminal:

```bash
python -m jupyter nbconvert --to notebook --execute Football_HMM_EWMA_short.ipynb --output Football_HMM_EWMA_executed.ipynb --ExecutePreprocessor.kernel_name=tmbd-notebook-1 --ExecutePreprocessor.timeout=600
```

## Configuration

The notebook uses three hidden states, EWMA alpha = 0.3, a random seed of 42, and a chronological 80/20 train/test split. Features are aggregated into one-minute intervals; match halves are treated as independent sequences. Viterbi decoding is retrospective, not real-time forecasting.

## Project structure

```text
.
├── Football_HMM_EWMA_short.ipynb
├── requirements.txt
├── README.md
├── data/
│   └── raw/
│       ├── events.parquet
│       ├── shots.parquet
│       └── fixtures.parquet
└── outputs/
    └── figures/
```

## References

- [hmmlearn documentation](https://hmmlearn.readthedocs.io/en/latest/)
- [pandas EWMA documentation](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.ewm.html)
- [scikit-learn StandardScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html)
- [PannaData](https://github.com/peteowen1/pannadata)
