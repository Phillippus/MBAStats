# MBAStats

Streamlit apps for simple statistical analysis of survey or research datasets.

## Included Apps

- `01_korelacia.py` - Spearman correlation analysis
- `02_porskup.py` - group comparison with Mann-Whitney U or Kruskal-Wallis
- `03_cronbach_alpha.py` - Cronbach's alpha for scale reliability
- `04_partest.py` - Wilcoxon paired test

## Requirements

Install dependencies with:

```bash
pip install -r requirements.txt
```

## Run Locally

Start any app with Streamlit:

```bash
streamlit run 01_korelacia.py
streamlit run 02_porskup.py
streamlit run 03_cronbach_alpha.py
streamlit run 04_partest.py
```

## Deploy To Streamlit Community Cloud

1. Push this repository to GitHub.
2. In Streamlit Community Cloud, create a new app from this repository.
3. Choose the branch `main`.
4. Set the main file to one of these:
   - `01_korelacia.py`
   - `02_porskup.py`
   - `03_cronbach_alpha.py`
   - `04_partest.py`
5. Deploy.

If you want all four analyses online at the same time, create four separate Streamlit apps that point to the same repository but use different main files.
