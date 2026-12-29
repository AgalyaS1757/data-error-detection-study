# Data Error Detection: Fixed Rules vs Machine Learning

**Question:** How do fixed rules compare with Isolation Forest and
Local Outlier Factor at finding errors in tabular data?

## Pilot setup
- Dataset: scikit-learn breast cancer (300 reference rows, rest for testing)
- Errors: missing, negative, multiplied by 10, swapped value
- 10% of test rows get one error; averaged over 20 random seeds

## Results (row level)
| Method | Precision | Recall | F1 |
|---|---|---|---|
| Fixed rules | 0.79 | 0.69 | 0.73 |
| Local Outlier Factor | 0.34 | 0.47 | 0.39 |
| Isolation Forest | 0.12 | 0.14 | 0.13 |

## Limitations
- One dataset, numeric columns only, default model settings
- Rules were written knowing the injected error types
- ML methods received median-filled values, so they could not see missing ones

## Related work
- Raha (Mahdavi et al., 2019)
- REIN benchmark (Abdelaal et al., 2023)

## Next steps
Test a rules + LOF hybrid on more datasets.
