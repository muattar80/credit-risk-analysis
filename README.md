
# 💳 Credit Risk & Behavioral Analytics
**End-to-End Analysis: Identifying Loan Default Drivers using SQL & Python**

## 📌 Project Overview
This project identifies high-risk borrower patterns by analyzing a dataset of 21,000+ loan applications. By moving beyond traditional demographics and investigating "Alternative Data"—such as mobile account tenure and spending stability—I developed a predictive framework to identify specific "Risk Spikes" in the portfolio and automate credit decision-making.

## 🛠️ Tech Stack
- **Database:** PostgreSQL (SQLAlchemy)
- **Data Analysis:** Pandas, Seaborn, Matplotlib
- **Machine Learning:** Scikit-Learn (Decision Trees)
- **Security:** `python-dotenv` for managing DB credentials

---

## 📊 Dashboard 1: Default Rate Cohort Analysis

### Featured Insight: The Income Paradox (The most actionable finding)
**The Data:** High-Income earners have the highest default rate (6.5%), while Low-Income earners have the lowest (5.3%).

**The Insight:** This defies the common assumption that wealthier customers are safer bets. This often happens when a financial institution is too generous with credit limits for high earners, allowing them to become over-leveraged. Conversely, low-income earners might be subjected to much stricter borrowing caps, keeping their default rates artificially low.

**Recommendation:** Review the credit limit assignment policy for the High-Income tier. Consider tightening the loan-to-income ratio requirements for these customers to prevent over-borrowing.

![Dashboard 1: Income vs Default Risk](images/dashboard1.png)

### Additional Analysis in Dashboard 1:
* **Ghost Profiles Introduce Measurable Risk:** Customers with no prior loan history ("Ghost Profiles") default at a rate of 6.2%, compared to 5.8% for established customers. A lack of historical data is indeed a risk factor.

* **The "Young Borrower" Myth is Busted:** Default rates across all age groups remain relatively flat (5.6% – 6.1%). Age is not a primary driver of default risk in this portfolio.

---

## 📉 Dashboard 2: Financial Behavior & Risk

### Featured Insight: The "Burner Phone" Red Flag (The strongest predictor)
**The Data:** Customers with a "New" mobile phone tenure (less than 1 month) have a massive 9.3% default rate. The risk drops consistently as the phone ages, plummeting to virtually 0.0% for phones older than 6 months.

**The Insight:** This is a classic indicator of potential fraud or high financial instability. Fraudsters often buy new SIM cards to apply for digital loans. Alternatively, highly transient individuals who change numbers frequently represent a much higher credit risk.

**Recommendation:** Implement a hard rule: Any applicant with a phone age of less than 30 days must either be automatically rejected or routed to a manual underwriter for identity verification and income proof.

![Dashboard 2: Phone Tenure vs Default Risk](images/dashboard2.png)

### Additional Analysis in Dashboard 2:
* **The "Clean History" Anomaly:** Customers with "0 Overdue" actually have a higher default rate (6.1%) than those with "Minor Overdue" (3.4%) because "0 Overdue" often masks "Ghost Profiles" with no credit history.
* **The Spending Indicator:** Low Spenders have the highest default rate (6.8%), while High Spenders are the safest (5.2%). Consistent spending indicates strong, regular cash flow.

---

## 🤖 Predictive Model Results
I utilized a **Decision Tree Classifier** to extract automated, explainable business rules from the data.

- **Top Risk Driver:** The model identified `ovrd_tot_ovrd_amnt_max_l180d` (Max Overdue Amount) as the single most important feature.
- **Critical Threshold:** A total overdue amount exceeding **$6,238** is the primary mathematical predictor of default.
- **Explainability:** By using a tree-based model, the underwriting process remains transparent, allowing for regulatory-compliant justifications for loan rejections.

---

## 🚀 How to Run
1. **Clone the repository:**
   ```bash
   git clone https://github.com/muattar80/credit-risk-analysis.git
---
2. **Install Dependencies:**
   Run the following command in your terminal to install all necessary Python libraries:
   ```bash
   pip install -r requirements.txt
   ```
---
3. **Environment Setup:**
   Create a .env file in the root directory and add your PostgreSQL credentials to ensure a secure database connection:
   ```Plaintext
    DB_USER=your_username
    DB_PASSWORD=your_password
    DB_HOST=your_host_address
    DB_PORT=db_port_number
    DB_NAME=your_database_name
   ```
---
4. **Execute:**
Open ```credit_analysis.ipynb``` in Jupyter Lab or VS Code to view the full analysis, data visualizations, and model outputs.