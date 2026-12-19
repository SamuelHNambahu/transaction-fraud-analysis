# Transaction Fraud Analysis

Analysis of 6.3 million simulated mobile money transactions (PaySim, from Kaggle) to find where fraud occurs and build simple rules to detect it. The data is simulated, so the results show the method rather than real bank fraud.

## Key findings
- Fraud occurs only in TRANSFER and CASH_OUT transactions.
- Fraud is rare (0.13% of transactions) and involves much larger amounts, with a median of about 441,000 against about 74,700 for normal transactions.
- Two simple rules based on account balances together flagged 7,414 transactions, all of them fraud. This caught 90.27% of the 8,213 fraud cases.
- Flagging every emptied account instead caught 97.55% of fraud, but flagged over a million transactions, of which only 0.67% were fraud.

## Limitations
- The data is simulated, and real fraud is unlikely to be this clean.
- The rules were tested on the same data they were built from.
- 799 fraud cases were still missed.

## How to run
Download the data from Kaggle, save it as `payments.csv` next to the notebook, and run `fraud_analysis.ipynb`.

Tools: Python, pandas, Jupyter Notebook

Samuel Nambahu, BSc Data Science, University of Namibia
