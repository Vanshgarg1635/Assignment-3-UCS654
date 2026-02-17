# India Air Quality Data — Probability Density Estimation

## Overview

This notebook performs a **Gaussian probability density function (PDF) estimation** on NO₂ (Nitrogen Dioxide) air pollution data from India. It loads real-world air quality measurements, applies a student-specific transformation to the data, and then fits and visualizes a Normal distribution over the result.

---

## Dataset

- **Source:** [India Air Quality Data](https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data) (Kaggle)
- **File:** `data.csv`
- **Key columns used:**

| Column | Description |
|---|---|
| `no2` | **Nitrogen Dioxide concentration** ← *used in analysis* |

---

## Data Transformation

The raw NO₂ values (`x`) are transformed into a new signal `z` using a **sinusoidal perturbation** based on a student registration number `r`:

```
r     = 102353012
a_r   = 0.05 × (r mod 7)   →  0.05 × 5 = 0.25
b_r   = 0.3  × (r mod 5 + 1) →  0.3 × 3  = 0.9

z = x + a_r × sin(b_r × x)
```

This introduces a small non-linear distortion to the original NO₂ readings, producing the transformed variable `z`.

---

## Computed Parameters

A **Gaussian (Normal) PDF** is fitted to the transformed data `z`. The three parameters computed are:

| Parameter | Formula | Value |
|---|---|---|
| **μ (Mu)** | `mean(z)` | **25.801** |
| **σ (Sigma)** | `std(z)` | *(used internally)* |
| **λ (Lambda)** | `1 / (2σ²)` | **0.001459** |
| **c** | `1 / √(2πσ²)` | **0.021549** |

The full PDF is expressed as:

```
P(z) = c × exp(-λ × (z - μ)²)
```

---

## Graph: Histogram + Fitted PDF

The notebook produces a single plot:

**"Histogram of z and Learned Probability Density Function"**

- **X-axis:** Values of the transformed NO₂ variable `z`
- **Y-axis:** Probability density
- **Blue bars (histogram):** The empirical distribution of `z` across ~27,000+ data points, using 50 bins
- **Orange curve (PDF):** The fitted Gaussian curve overlaid on the histogram

### What the graph shows:
The distribution is **right-skewed** — most NO₂ readings cluster at lower values (near the mean ~25.8), but there is a long tail extending to higher concentrations. This is typical of pollution data, where most areas have moderate levels but some industrial or high-traffic zones record much higher values. The fitted Gaussian approximates the central peak reasonably well but may not perfectly capture the skewed tail.

---

## Dependencies

```
pandas
numpy
matplotlib
kagglehub
```

---

## How to Run

1. Ensure you have a Kaggle API key configured for `kagglehub`.
2. Install dependencies: `pip install pandas numpy matplotlib kagglehub`
3. Run all cells sequentially in the notebook.
