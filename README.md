# Labor Market Returns to Education & Experience

**Analyzing how education and work experience affect earnings using NLSY97 data**

---

## Non-Technical Summary

This project examines how years of education and work experience influence people’s annual earnings, using real-world survey data from over 3,500 Americans tracked over time.

**Key takeaways for business leaders and talent professionals:**

- Each additional year of education is associated with approximately **17% higher earnings** when someone is just starting their career.
- The financial return on education **declines significantly** as people gain more work experience — suggesting education and on-the-job experience act as partial substitutes.
- Even after accounting for education, experience, and cognitive ability, a **substantial gender earnings gap** (roughly 35–40%) remains. This highlights the continued importance of pay equity and compensation strategy work.

These findings have direct implications for **talent development ROI**, **skills-based hiring**, **compensation design**, and **pay equity initiatives** — particularly relevant for financial services and large organizations focused on workforce strategy.

---

## Key Findings (Business-Relevant)

| Finding | Business Implication |
|---------|----------------------|
| ~17% earnings premium per year of education at career entry | Strong ROI for early-career tuition assistance and graduate education programs |
| Returns to education decline with experience | Education matters most early in careers; experience becomes relatively more valuable later |
| Persistent ~35–40% gender earnings gap after controlling for education, experience & cognitive ability | Highlights need for ongoing compensation audits, transparent promotion criteria, and family-support policies |
| Cognitive ability (AFQT) has strong independent effect on earnings | Valuable signal for talent identification and development investments |

---

## Technical Overview

- **Dataset**: NLSY97 (National Longitudinal Survey of Youth 1997) — 3,570 individuals after cleaning
- **Methodology**: Multivariate OLS regression with interaction effects (`education × experience`)
- **Key Diagnostics Performed**: VIF (multicollinearity), Breusch-Pagan (heteroskedasticity), residual analysis
- **Tools**: Python (`pandas`, `statsmodels`, `matplotlib`, `seaborn`)

**Full technical details** are available in the Jupyter notebook.

---

## Key Variables

The analysis uses the following core variables from the cleaned NLSY97 sample (n = 3,570). All variables were inspected for missing values, distributions, and multicollinearity as part of the modeling process.

For the complete data dictionary (including raw/source variables like `TotalWeeksExp`, `annual_income`, and `gender`), see [`data/data_dictionary.csv`](data/data_dictionary.csv).

| Variable     | Description                                              | Type        | Notes / Derivation |
|--------------|----------------------------------------------------------|-------------|--------------------|
| `log_income` | Natural logarithm of annual earnings                     | Continuous  | Dependent variable. Enables percentage interpretations of coefficients. |
| `educ`       | Years of education completed                             | Continuous  | Primary independent variable of interest (human capital). |
| `exper`      | Years of work experience                                 | Continuous  | Derived: `TotalWeeksExp / 52`. |
| `exper_educ` | Interaction term: `exper × educ`                         | Continuous  | Created to test whether returns to education decline as experience increases (partial substitutes). |
| `male`       | Binary gender indicator                                  | Binary      | 1 = male, 0 = female. Controls for persistent earnings differences. |
| `AFQT`       | Armed Forces Qualification Test score (cognitive ability)| Continuous  | Standardized measure of aptitude/problem-solving ability. |
| `m_college`  | Mother completed college                                 | Binary      | 1 = yes, 0 = no. Proxy for family background and intergenerational human capital. |
---

## Repository Structure

```
nlsy97-labor-market-returns/
├── README.md
├── data/
│   ├── NLSY97.xlsx
│   └── data_dictionary.csv
├── notebooks/
│   └── Project 1 Analyzing Labor Market Returns.ipynb
├── images/                  # Key output visualizations (no code execution needed)
├── requirements.txt
└── docs/
    └── Non_Technical_Summary.md
```

---

## Quick Start (For Recruiters & Reviewers)

You do **not** need to run the code to understand the project.

1. Read this README
2. Review the key findings and visuals in the `images/` folder
3. (Optional) Open the Jupyter notebook for full methodology and diagnostics

---

## Setup Instructions (If You Want to Run the Notebook)

```bash
# 1. Clone the repository
git clone https://github.com/Slada1/nlsy97-labor-market-returns.git
cd nlsy97-labor-market-returns

# 2. Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate          # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook notebooks/Project 1 Analyzing Labor Market Returns.ipynb
```

---

## Key Visuals & Outputs

Here are the main outputs from the analysis:

### Regression Results Table
![Regression Results](images/regression_results_table.png)

### Model Diagnostics (Residuals vs Fitted)
![Residuals vs Fitted](images/residuals_vs_fitted.png)

### Income by Gender
![Log Annual Income by Gender](images/income_by_gender_boxplot.png)

---

## Limitations & Scope

- Results are **correlational**, not causal
- Based on a specific cohort (individuals born in the early 1980s)
- Self-reported income data
- Experience measured in years, not quality or intensity of work

---

## Author

**Sean Lada**  
Senior Economics student at Arizona State University (Expected May 2027)  
GitHub: [@Slada1](https://github.com/Slada1)  
Email: sean.a.lada@gmail.com

---

## License

This project is shared for portfolio and educational purposes.

---

*This project demonstrates end-to-end data analysis skills: data cleaning, feature engineering, econometric modeling, statistical diagnostics, and translating technical results into actionable business strategy.*
