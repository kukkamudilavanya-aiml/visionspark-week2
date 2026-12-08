# Week 02 - Study-time Statistics & Gradient Descent

## Data Provenance
Self-created synthetic sample of 8 paired observations (`study_hours` and `quiz_marks`).

## How to Run
1. Install NumPy: `pip install numpy`
2. Run the script: `python untitled5.py`

## Variance Convention
All variance and standard deviation values use the **population convention (`ddof=0`)**.

## Key Observations
1. **Outlier Sensitivity:** Changing the last study hour from `5.0` to `25.0` caused the mean (`2.81` to `5.31`) and variance (`1.5586` to `56.2461`) to jump sharply, while the median (`2.75`) remained unchanged.
2. **Constant Vector:** A constant vector `[5, 5, ..., 5]` has zero standard deviation, so correlation is undefined and handled safely to avoid division by zero.
3. **Gradient Descent Learning Rate:** `lr = 0.1` reduced the loss much faster over 10 iterations (`9.0` down to `0.1611`) compared to `lr = 0.01` (`9.0` down to `6.2435`).
4. **Correlation vs. Causation:** Although `study_hours` and `quiz_marks` show a strong positive correlation (`0.9950`), correlation alone does not prove direct causation.
  
