# Titanic Exploratory Data Analysis (EDA)

Exploratory data analysis of the classic Titanic passenger dataset (`891` rows, `15` columns) using **Python**, **pandas**, and **seaborn** to clean missing data and compare survival patterns across passenger demographics.

---

## Project Files
- **`titanic_eda.ipynb`** — Full Jupyter Notebook with step-by-step code, explanations, and outputs
- **`titanic_eda.html`** — Exported static HTML report ([View Live Report](https://keer05thi07ka-alt.github.io/Titanic-eda/titanic_eda.html))

---

## Questions Explored
1. How did survival rates differ between female and male passengers?
2. Was ticket class (`pclass`) associated with passenger survival?
3. How did survival rates vary across different age bands?

---

## Data Cleaning Summary
- **Age (`177` missing / `19.87%`):** Imputed using the median age within each `(pclass, sex)` group to preserve demographic differences across class and gender.
- **Embarked & Embark Town (`2` missing / `0.22%`):** Imputed with the mode (`S` / `Southampton`).
- **Deck (`688` missing / `77.22%`):** Dropped because more than three-quarters of the values were missing.
- **Duplicates & Types:** Checked duplicate rows and verified numeric, boolean, and categorical column types before analysis.

---

## Key Findings
Overall survival rate across the `891` passengers was **38.4%**.

1. **Sex:** Female passengers had a **74%** survival rate (`n=314`), compared with **19%** for male passengers (`n=577`).
2. **Ticket Class:** Survival was highest in 1st class at **63%** (`n=216`), followed by 2nd class at **47%** (`n=184`) and 3rd class at **24%** (`n=491`).
3. **Age Band:** Children (`0–12`) had the highest survival rate at **58%** (`n=69`), followed by teens (`12–18`) at **43%** (`n=70`), middle-aged passengers (`40–60`) at **39%** (`n=128`), adults (`18–40`) at **36%** (`n=602`), and seniors (`60–100`) at **23%** (`n=22`).

> *Note: These results reflect observed associations in the historical dataset rather than direct causal claims.*

---

## Tools Used
- Python 3.13
- pandas
- seaborn
- Jupyter Notebook & nbconvert
