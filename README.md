# Expedia Recommendation Competition: A Ranking Model Approach
# Project Summary
This project was a collaborative effort to develop a hotel recommendation model for a replica of the Expedia competition on Kaggle. The primary objective was to predict the likelihood of a user clicking on or booking a hotel, thereby improving the ranking of hotels in a user's search results. 
Following the CRISP-DM process model, we explored related work, prepared the data, and experimented with several machine learning models. We ultimately placed 14th out of 205 teams in the Vrije Universiteit, Amsterdam's in-class competition. 
A comprehensive report detailing the methodology, results, and discussion can be found in the repository in the ["Report"](/Report) folder.

# Research Question
The core research question of this project was to determine which features and machine learning models are most effective in accurately ranking hotels to maximize user engagement (clicks and bookings) in a competitive search environment.

# Data
The project used a dataset from the Expedia Hotel Recommendations competition on Kaggle. The dataset contained user interaction data, including search queries, hotel properties, and user engagement metrics (clicks and bookings), as well as various hotel-related features.
Due to the size of the dataset, it was not able to be uploaded to Github.

# Methodology
1. Data Preparation
- Exploratory Data Analysis (EDA): We analyzed the provided data to understand its structure, identify trends, and discover key features.
- Feature Engineering: We created several new features based on a user's search history, hotel properties, and the position of hotels in the search results. Key engineered features included aggregation statistics per property and a measure of a hotel's distance to other properties in the query.

2. Modeling
- Related Work Analysis: We reviewed approaches from the top competitors from the original competition to inform our choice of models, with a focus on Gradient Boosted Decision Trees (GBDTs) and LambdaMART.
- Model Implementation: We implemented and evaluated various ranking models to predict user engagement.
- Evaluation: Models were evaluated based on their ability to rank hotels effectively, using metrics relevant to recommender systems.

# Key Findings and Conclusions
Our analysis revealed that position bias is a significant challenge in this type of ranking problem. We found that the position of a hotel in the search results heavily influences user clicks and bookings, creating a feedback loop where models trained on this data learn to perpetuate existing biases rather than accurately identifying the best hotels. 
We concluded that a successful model would need to explicitly account for or adjust for this bias during training. Despite this challenge, we found that traditional classifiers like Gradient Boosted Decision Trees consistently outperformed more complex models.

# Authors
Urban Sirca

Matus Halak

Kieran Keesmaat
