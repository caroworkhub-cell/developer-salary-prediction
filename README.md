**Developer Salary Prediction**

Predicts developers' annual salaries (USD) from Stack Overflow Developer Survey data.

**Features used**

Country, years of coding, education level, employment type and number of programming languages.

**Approach**
1. Exploratory analysis in notebooks/01_eda.ipynb
2. Cleaning: keeps salaries from $10,000 to $500,000, groups categories and keeps the top 15 countries
3. A scikit-learn pipeline that imputes, scales and encodes the features
4. An XGBoost regression model, tested on a 20% hold-out set

**Tools**

Python, pandas, scikit-learn, XGBoost, Matplotlib, Seaborn

**Run it**

`bash`

`git clone https://github.com/caroworkhub-cell/developer-salary-prediction.git`

`cd developer-salary-prediction`

`pip install -r requirements.txt`

Download the 2025 survey from Stack Overflow, save it as `data/raw/developer-survey-2025.csv`, then run:

`bash`
`python src/train.py`
