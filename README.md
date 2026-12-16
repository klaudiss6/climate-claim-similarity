# Climate Claim Analysis Pipeline

A Jupyter notebook pipeline for exploring, cleaning, embedding, and analysing climate-related claims and reviews from a ClimateSense SQLite database.

## Notebooks

Run the notebooks in order:

1. `01_claim_eda.ipynb` — explore the raw database.
2. `02_data_cleaning.ipynb` — clean claims and reviews and generate comparison texts.
3. `03_candidate_pairs.ipynb` — create embeddings and find candidate claim pairs.
4. `04_pairs_analysis.ipynb` — analyse coverage, languages, fact-checkers, similarity, hubs, and review dates.

The default scope is `climate`, but it can be changed in each notebook.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab

Install the Python dependencies:

```bash
pip install pandas numpy matplotlib pyarrow langdetect ftfy sentence-transformers
```

## Database setup

The SQLite database is not included in this repository.

Place the database in one of these locations:

- `data/climatesense.sqlite`
- `climatesense.sqlite` in the project root
- `~/Downloads/climatesense.sqlite`

You can also set the `DATABASE` variable directly in the notebook configuration.

The database is opened read-only.

## Generated structure

```text
.
├── 01_claim_eda.ipynb
├── 02_data_cleaning.ipynb
├── 03_candidate_pairs.ipynb
├── 04_pairs_analysis.ipynb
├── data/
│   ├── clean/<scope>/
│   ├── dates/
│   └── pairs/<scope>/
└── output/
```

SQLite databases and generated `data/` and `output/` directories are excluded by `.gitignore`.

## Configuration

Key settings are defined in each notebook:

- `CLIMATE_SCOPE` or `SCOPE`: `climate`, `non_climate`, or `all`
- `MIN_CLAIM_WORDS` and `MIN_CLAIM_CHARS`: short-claim thresholds
- `MIN_LANGUAGE_PROB`: confidence for detected claim languages
- `MODEL_NAME`: multilingual sentence-transformer model
- `MIN_SIMILARITY`: minimum similarity retained for candidate pairs
- `THRESHOLD`: similarity threshold used for evaluation
