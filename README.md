# Quora Duplicate Question Pairs

## Overview
This project focuses on identifying whether two questions are semantically duplicate, inspired by the Kaggle **Quora Duplicate Question Pairs** competition.  
The objective is to explore how different text representations and feature engineering techniques impact the performance of machine learning models on an NLP similarity task.

The project emphasizes **progressive feature engineering**, starting from basic Bag-of-Words representations and extending to more advanced, handcrafted textual features.

## Problem Statement
Given two questions, determine whether they convey the same meaning despite differences in wording or structure.  
This is a common real-world NLP problem with applications in search engines, Q&A platforms, and content deduplication systems.

## Approach

The solution is built incrementally through multiple experiments:

### 1. Exploratory Data Analysis
- Understanding question length distributions
- Analyzing duplicate vs non-duplicate class imbalance
- Identifying common linguistic patterns

### 2. Feature Engineering Strategies
- **Only Bag of Words**
  - Basic BoW representation of questions
- **BoW with Basic Features**
  - Question length
  - Word count differences
  - Common word ratios
- **BoW with Advanced Features**
  - Token-level similarity measures
  - Structural and overlap-based features
  - Enhanced textual representations for semantic similarity

Each approach is implemented and evaluated separately to observe performance improvements.

## Project Structure
- `Initial_EDA.ipynb` – Exploratory analysis of the dataset
- `Only_BoW.ipynb` – Baseline model using Bag-of-Words features
- `BoW_with_basic_features.ipynb` – BoW combined with basic handcrafted features
- `BoW-with-advanced-features.ipynb` – Enhanced feature engineering for improved similarity detection

## Tech Stack
- **Programming Language:** Python
- **Data Processing:** Pandas, NumPy
- **NLP:** NLTK
- **Machine Learning:** scikit-learn
- **Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

## Learning Outcomes
- Understanding semantic similarity problems in NLP
- Practical experience with feature engineering for text data
- Evaluating the impact of progressively richer features on model performance
- Working with large-scale, real-world NLP datasets
