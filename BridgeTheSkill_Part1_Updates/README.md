# BridgeTheSkill

BridgeTheSkill compares your current skills with a target career and recommends up to three courses. The sample SQLite catalog includes five roles, 24 skills, and 20 courses. The recommendation engine ranks course text with TF-IDF and cosine similarity using scikit-learn.

## Install and run

Use Python 3.12. Open a terminal in the project folder and run:

```sh
python -m venv .venv
```

Activate with ` .\\.venv\\Scripts\\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash. Then run:

```sh
python -m pip install -r requirements-ui.txt
python init\_db.py
python -m streamlit run app.py
```

Open the Local URL shown in the terminal. The initializer uses `data/seed.json` and `schema.sql` to populate a new sample database.

## User guide

1. Choose a target career and select any skills you already have.
2. Select **Analyze skills** to see the gaps and recommended courses.
3. Read the explanation under each course to see which gaps it addresses. If you already have every required skill, the app reports that no gap-based courses are needed.

For a sample run, select **Data Analyst** and **SQL**. Expect four missing skills and three course recommendations.

```



