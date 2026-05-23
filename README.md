# Anime Recommendation System using Cosine Similarity

This repository contains a machine learning recommendation system project that suggests similar anime based on cosine similarity. The project includes data preprocessing, feature extraction, similarity computation, recommendation generation, and performance analysis using the Anime dataset.

## File Included
- `Recommendation System.ipynb` – Complete recommendation system implementation in Jupyter Notebook

---

# Project Objective

The objective of this project is to build an Anime Recommendation System that recommends similar anime titles using cosine similarity based on features such as:
- Genre
- Ratings
- Episodes
- Broadcast type
- Community popularity

---

# Dataset Overview

The Anime dataset contains information about various anime titles.

## Dataset Features
- Anime ID
- Anime Title
- Broadcast Type (TV, Movie, OVA, etc.)
- Genre
- Number of Episodes
- Average Rating
- Community Members / Popularity

---

# Tasks Performed

## 1. Data Preprocessing

Prepared the dataset for recommendation analysis.

### Steps Included
- Loaded dataset using Pandas
- Checked dataset structure
- Handled missing values
- Removed duplicate entries
- Explored dataset attributes

---

# 2. Exploratory Data Analysis (EDA)

Performed analysis to understand anime feature distributions and trends.

## Analysis Included
- Most common genres
- Rating distributions
- Popular anime categories
- Episode count analysis

## Visualizations Used
- Histograms
- Bar charts
- Distribution plots
- Correlation heatmaps

---

# 3. Feature Extraction

Selected relevant features for similarity computation.

## Features Used
- Genre
- Ratings
- Episodes
- Broadcast Type
- Popularity metrics

---

# 4. Data Transformation

Converted categorical and text features into numerical representations.

## Techniques Applied
- One-Hot Encoding
- Text vectorization
- Feature normalization

### Purpose
- Improve similarity calculations
- Standardize feature scales

---

# 5. Cosine Similarity Recommendation System

Implemented cosine similarity to identify similar anime titles.

## Workflow
- Created feature vectors
- Computed cosine similarity matrix
- Ranked anime based on similarity scores

---

# 6. Recommendation Function

Designed a recommendation function that:
- Accepts a target anime title
- Calculates similarity scores
- Returns top recommended anime

---

# 7. Threshold Tuning & Analysis

Experimented with different similarity thresholds to:
- Adjust recommendation list size
- Improve recommendation quality
- Reduce irrelevant recommendations

---

# 8. Performance Analysis

Analyzed strengths and limitations of the recommendation system.

## Areas Evaluated
- Recommendation relevance
- Similarity quality
- Scalability considerations
- Potential improvements

---

# Technologies & Libraries Used
- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# Machine Learning Concepts Covered
- Recommendation Systems
- Cosine Similarity
- Feature Engineering
- Text Processing
- One-Hot Encoding
- Similarity Metrics
- Data Preprocessing
- Exploratory Data Analysis (EDA)

---

# Learning Outcomes
This project helped develop understanding of:
- Recommendation system design
- Similarity-based machine learning
- Feature extraction techniques
- Text and categorical data processing
- Cosine similarity implementation
- Personalized content recommendation

---

# Conclusion
The project demonstrates how cosine similarity can be used to build an effective anime recommendation system based on content similarity and feature relationships.

---

# Future Scope
- Collaborative filtering implementation
- Hybrid recommendation systems
- Deep learning-based recommenders
- User-personalized recommendations
- Deployment using Streamlit or Flask

---

# Author
Sahithi