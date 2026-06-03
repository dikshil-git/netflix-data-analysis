# Netflix Data Analysis

This project performs an Exploratory Data Analysis (EDA) on Netflix's content catalog to uncover trends, patterns, and insights about movies and TV shows available on the platform.

The objective of this project is to analyze Netflix data and answer business-related questions using Python, Pandas, and data visualization techniques. The analysis focuses on understanding content distribution, growth trends, ratings, genres, countries, and other factors that influence Netflix's content library.

This project demonstrates essential Data Analytics and Data Science skills such as data cleaning, preprocessing, visualization, exploratory analysis, and insight generation.

---

## Problem Statement

Netflix is one of the world's largest streaming platforms with thousands of movies and TV shows available across different countries and genres.

The goal of this analysis is to answer important business questions such as:

* What type of content dominates Netflix?
* Which countries contribute the most content?
* How has Netflix's content library grown over time?
* Which genres are most popular?
* What ratings are most commonly assigned to content?
* Which directors have produced the most content on Netflix?

By answering these questions, we can better understand Netflix's content strategy and distribution patterns.

---

## Dataset Information

### Dataset Name

Netflix Titles Dataset

### Source

Kaggle

### Dataset Description

The dataset contains information about movies and TV shows available on Netflix, including:

* Show ID
* Type (Movie or TV Show)
* Title
* Director
* Cast
* Country
* Date Added
* Release Year
* Rating
* Duration
* Genre (Listed In)
* Description

The dataset provides a comprehensive view of Netflix's content catalog and is suitable for performing exploratory data analysis.

---

## Technologies Used

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

### Version Control

* Git
* GitHub

---

## Project Structure

```text
netflix-data-analysis/
│
├── data/
│   └── netflix_titles.csv
│
├── notebooks/
│   └── netflix_analysis.ipynb
│
├── reports/
│   ├── movie_tv_distribution.png
│   ├── top_countries.png
│   ├── ratings_distribution.png
│   └── content_growth.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Data Cleaning and Preprocessing

Before performing analysis, the dataset was cleaned and prepared.

### Steps Performed

#### Handling Missing Values

The following columns contained missing values:

* Director
* Cast
* Country
* Rating

Missing values were replaced with appropriate placeholders such as "Unknown" or "Not Rated" to ensure smooth analysis.

#### Date Conversion

The "Date Added" column was converted into datetime format to analyze yearly content growth.

#### Feature Creation

A new column called "Year Added" was created from the "Date Added" column to study trends over time.

---

## Exploratory Data Analysis (EDA)

Several analyses were performed to understand Netflix's content distribution and growth.

### 1. Movies vs TV Shows Analysis

Objective:
Determine whether Netflix hosts more movies or TV shows.

Method:

* Counted the number of records for each content type.
* Visualized using a bar chart.

Result:
Movies significantly outnumber TV shows on Netflix.

---

### 2. Country-wise Content Analysis

Objective:
Identify the countries contributing the most content.

Method:

* Counted content entries for each country.
* Selected the top 10 countries.
* Visualized using a bar chart.

Result:
The United States contributes the largest amount of Netflix content, followed by other major entertainment-producing countries.

---

### 3. Content Rating Analysis

Objective:
Analyze content ratings across the platform.

Method:

* Counted occurrences of each rating category.
* Created a distribution chart.

Result:
TV-MA and TV-14 ratings are among the most common, indicating a large amount of mature and teenage-focused content.

---

### 4. Content Growth Analysis

Objective:
Study how Netflix's catalog has expanded over time.

Method:

* Extracted the year from the "Date Added" field.
* Counted content additions per year.
* Visualized growth trends.

Result:
Netflix experienced rapid growth after 2015, showing aggressive expansion of its content library.

---

### 5. Director Analysis

Objective:
Identify directors with the highest number of titles on Netflix.

Method:

* Counted occurrences of directors.
* Ranked top contributors.

Result:
A small number of directors appear frequently, contributing multiple titles to the platform.

---

### 6. Genre Analysis

Objective:
Determine the most common genres available on Netflix.

Method:

* Split genre categories.
* Counted occurrences.
* Visualized top genres.

Result:
Drama, International Movies, and Comedy-related genres dominate the platform.

---

## Visualizations Generated

The following visualizations were created:

1. Movies vs TV Shows Distribution
2. Top 10 Content-Producing Countries
3. Content Ratings Distribution
4. Netflix Content Growth Over Time
5. Top Directors Analysis
6. Genre Distribution

These visualizations help communicate findings effectively and support data-driven conclusions.

---

## Key Insights

### Insight 1

Movies make up the majority of Netflix's content catalog.

### Insight 2

The United States is the leading contributor of Netflix content.

### Insight 3

Netflix's content library expanded rapidly after 2015.

### Insight 4

TV-MA and TV-14 are the most frequently assigned ratings.

### Insight 5

Drama and International Movies are among the most popular genres.

### Insight 6

Netflix maintains a diverse catalog spanning multiple countries, genres, and audience categories.

---

## Skills Demonstrated

This project demonstrates the following Data Science and Data Analytics skills:

* Data Cleaning
* Data Preprocessing
* Exploratory Data Analysis (EDA)
* Data Visualization
* Statistical Analysis
* Business Insight Generation
* Python Programming
* Pandas Data Manipulation
* Git and GitHub Version Control
* Documentation and Reporting

---

## Learning Outcomes

Through this project, the following concepts were learned and applied:

* Reading and handling real-world datasets
* Cleaning incomplete data
* Creating meaningful visualizations
* Identifying trends and patterns
* Drawing business insights from data
* Organizing a professional Data Science project
* Using GitHub for project management

---

## Future Improvements

Potential enhancements for this project include:

* Interactive dashboards using Power BI or Tableau
* Streamlit web application for data exploration
* Predictive analytics using Machine Learning
* Sentiment analysis on Netflix descriptions
* Recommendation system integration

---

## Conclusion

This project successfully analyzed Netflix's content catalog and uncovered meaningful insights regarding content distribution, growth patterns, ratings, genres, and country-wise contributions.

The analysis demonstrates how data can be transformed into actionable insights through cleaning, visualization, and exploratory techniques. It serves as a strong beginner-to-intermediate Data Analytics project and provides a solid foundation for more advanced Machine Learning and Data Science projects.
