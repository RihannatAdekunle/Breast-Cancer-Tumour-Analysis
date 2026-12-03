# Breast Cancer Tumour Analysis Using Clustering and Regression

## Project Overview

This project investigates patterns within a breast cancer dataset using exploratory data analysis, machine learning, and statistical modelling techniques. The objective is to identify relationships between tumour characteristics, group similar tumours through clustering, and develop predictive models using regression analysis.

The analysis focuses on key tumour measurements including radius, area, texture, smoothness, and concavity.

---

## Research Objectives

The project aims to:

- Analyse the distribution of tumour characteristics.
- Examine relationships between tumour measurements.
- Apply K-Means clustering to identify distinct tumour groups.
- Determine the optimal number of clusters using the Elbow Method and Silhouette Analysis.
- Develop a regression model to predict tumour area from tumour radius.
- Evaluate clustering and regression predictions on unseen observations.

---

## Dataset

**Dataset:** Breast Cancer Wisconsin Dataset

Selected features used in the analysis:

- Diagnosis
- Radius Mean
- Texture Mean
- Perimeter Mean
- Area Mean
- Smoothness Mean
- Concavity Mean

---

## Methodology

### Data Preparation

- Feature selection
- Data validation
- Feature scaling using StandardScaler

### Exploratory Data Analysis

- Histogram of Mean Tumour Area
- Correlation Heatmap
- Statistical relationship analysis

### Regression Analysis

A linear regression model was developed to investigate the relationship between:

```text
Radius Mean → Area Mean
