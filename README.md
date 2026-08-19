# When Bigger Variation Doesn't Mean More Variability

### Understanding the difference between absolute and relative dispersion through Standard Deviation and Coefficient of Variation.

## Overview

Standard Deviation (SD) tells us how much data varies around its mean. But when two datasets have very different scales, comparing their Standard Deviations alone can be misleading.

This project explores the difference between **absolute variability** and **relative variability** using:

* Standard Deviation (SD)
* Coefficient of Variation (CV)
* Mean
* Variance
* Data distribution

The goal is to understand why a dataset with a larger Standard Deviation does **not necessarily** have greater relative variability.

## What This Project Demonstrates

Through a simple dataset comparison, this analysis shows:

* How Standard Deviation measures absolute spread.
* Why Standard Deviation depends on the scale of the data.
* How Coefficient of Variation normalizes Standard Deviation relative to the mean.
* Why CV is useful when comparing datasets with different units or scales.
* How the same concept can lead to different conclusions depending on the measure of dispersion used.

## Key Formula

### Standard Deviation

$$
SD = \sqrt{\frac{\sum (x_i-\bar{x})^2}{n}}
$$

### Coefficient of Variation

$$
CV = \frac{SD}{\bar{x}} \times 100
$$

Where:

* (SD) = Standard Deviation
* (\bar{x}) = Mean

## Tools Used

* Python
* NumPy
* Pandas
* Matplotlib
* Jupyter Notebook

## Repository Contents

* `SD_vs_CV.ipynb` — Complete analysis and calculations
* Dataset used for the comparison
* Visualizations comparing the distributions
* Calculations of Mean, Variance, Standard Deviation and CV

## Key Takeaway

**Standard Deviation tells us how much data varies in absolute terms.**

**Coefficient of Variation tells us how much data varies relative to its mean.**

So, when comparing datasets on different scales, **bigger Standard Deviation does not automatically mean bigger relative variability.**

---

### Related Article

This analysis is part of my **Descriptive Statistics** series, where I explore statistical concepts through practical examples and data.

**Article:** *When Bigger Variation Doesn't Mean More Variability*
