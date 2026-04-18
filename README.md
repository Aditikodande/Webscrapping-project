♟️ Chess Olympiad Data Analysis (2014–2022)

📌 Project Overview

This project focuses on analyzing team performance in the Chess Olympiad using data scraped from multiple Olympiad editions.
The goal is to extract meaningful insights about team performance, trends, and key factors influencing rankings.

🎯 Objectives
Analyze team performance across different Olympiad years
Compare Open and Women sections
Identify key factors affecting rankings (Wins, Losses, TieBreak)
Perform Exploratory Data Analysis (EDA)
Visualize trends and patterns using Python
📊 Dataset Summary
Total Records: 1319
Open Section: 696 teams
Women Section: 623 teams
Years Covered: 2014, 2016, 2018, 2022
Key Features:
Team
Year
Section
Games_Played
Wins
Draws
Losses
TieBreak
🌐 Data Collection (Web Scraping)
Data was scraped from the official chess results website using:
requests
BeautifulSoup
pandas.read_html()
Extracted structured tables for each year and section
Combined all datasets into a single CSV file for analysis
🧹 Data Cleaning Steps
Removed special characters and unwanted columns
Standardized column names
Converted data types to numeric format
Handled missing values using median imputation
Verified and retained meaningful outliers
📈 Exploratory Data Analysis (EDA)
🔹 Univariate Analysis
Histograms (Games Played, Wins, Losses, TieBreak)
Boxplot (Wins Distribution)
Violin Plot (Losses Distribution)
Count Plot (Section Distribution)
Pie Chart (Section Participation)
🔹 Bivariate Analysis

Continuous vs Continuous

Scatter Plot (Wins vs TieBreak, Wins vs Losses)
Joint Plot
Line Plot (Wins Trend over Years)

Categorical vs Continuous

Bar Plot (Average Wins by Year & Section)
Box Plot (Wins Distribution by Section)
Violin Plot (Losses by Section)

Categorical vs Categorical

Count Plot (Team Participation by Year & Section)
Bar Plot (Top 10 Teams by Wins)
Bar Plot (Top 5 Teams – Wins by Section)
📊 Multivariate Analysis
Correlation Heatmap
Year vs Section Participation Heatmap
Pairplot (Relationships between all numerical features)
🔍 Key Insights
Most teams played 10–11 matches, showing consistent tournament format
Majority teams achieved 4–6 wins
Wins strongly influence TieBreak scores
Losses negatively impact rankings, while draws have minimal effect
A few teams consistently dominate across years
🛠️ Tools & Technologies
Python 🐍
Pandas
NumPy
Matplotlib
Seaborn
BeautifulSoup

📧 [aditikodande9@gmail.com](mailto:aditikodande9@gmail.com)
🔗 [https://linkedin.com/in/aditi-kodande](https://linkedin.com/in/aditi-kodande)
