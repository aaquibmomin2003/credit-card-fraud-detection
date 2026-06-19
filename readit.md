Observation:

The Amount feature contains many outliers in both classes.

Normal transactions reach values above $25,000, while fraudulent transactions reach approximately $2,100.

The median fraud transaction amount is lower than the median normal transaction amount, indicating that many fraudulent transactions involve relatively small amounts.

Therefore, high transaction amount alone is not a reliable indicator of fraud.


2-->>
Observation:

The Amount feature is heavily right-skewed.

Most transactions involve small amounts, while a small number of transactions have extremely large values (above $25,000).

This indicates the presence of outliers and suggests that feature scaling may be required before model training.


Observation:

The features V17 (-0.326), V14 (-0.303), V12 (-0.261), and V10 (-0.217) show the strongest correlation with fraudulent transactions.

These correlations are stronger than the positive correlations observed in the dataset, suggesting that unusually low values of these features are associated with fraud.

Since V1–V28 are PCA-transformed variables, their exact business meaning is unknown, but they appear to capture important transaction patterns useful for fraud detection.