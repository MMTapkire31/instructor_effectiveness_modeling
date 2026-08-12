# Instructor Effectiveness Modeling — EdTech Analysis

## Overview
Analyzes learner outcome, engagement, and feedback data across course batches to
define and predict instructor effectiveness in an EdTech setting. Batch-level
records are aggregated to the instructor level, combined into a custom-weighted
effectiveness score, bucketed into Low/Medium/High tiers, and used to train a
classification model.

## Approach
- **EDA**: distribution and correlation analysis across 2000 batch records (120 instructors, 25 courses)
- **Effectiveness Score**: custom weighted formula across learner outcomes (50%), feedback (30%), and engagement (20%), after min-max scaling
- **Aggregation**: batch-level metrics averaged to instructor level
- **Model**: Decision Tree classifier predicting effectiveness tier from instructor-level features
- **Evaluation**: accuracy, precision/recall, confusion matrix
- **Interpretation**: feature importance analysis, plus discussion of confounds, limitations, and real-world risks of using such a model for evaluation

## Tools
Python, pandas, numpy, scikit-learn, matplotlib, seaborn

## Notes
Built as a take-home data science screening assignment. Model choice and accuracy
were secondary to reasoning, feature engineering decisions, and interpretation —
per the assignment's own guidance.