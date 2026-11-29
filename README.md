🏏 End-to-End Cricket Data Analysis Using SQL and Python
A data analytics project that explores cricket player-level match
performances using Python, SQL, and data visualization. The project
focuses on batting, bowling, player contributions, team performance,
match results, formats, years, and venues.
Dataset note: This README is based on the supplied project
specification. The specification describes a workbook named
cricket_data_analysis_dataset1.xlsx, with a sheet named
Cricket_Data, 400 rows, and 15 columns. Confirm these details
against the exact dataset you commit to the repository.

📌 Project Overview
The goal of this project is to transform raw cricket performance data
into useful insights through an end-to-end analytics workflow:
1. Understand the dataset and its structure.
2. Check data quality and clean inconsistent values.
3. Use SQL to answer analytical questions.
4. Use Python for exploratory data analysis (EDA).
5. Create visualizations to communicate findings.
6. Summarize the results and identify meaningful patterns.
The analysis should use only the records in the supplied dataset.
Missing values or unavailable statistics must not be invented.
🎯 Objectives
- Identify leading run scorers and wicket takers.
- Compare batting and bowling performance.
- Analyze player contributions by role and match format.
- Compare team performance and match results.
- Explore performance trends by year and venue.
- Use SQL aggregations, joins where appropriate, CTEs, and window
  functions.
- Build clear charts and communicate evidence-based insights.
📂 Dataset
File: cricket_data_analysis_dataset1.xlsx
Worksheet: Cricket_Data
Rows and columns: 400 rows × 15 columns (as described in the
supplied specification)
Formats: Test, ODI, T20I
Match results: Won, Lost, Draw
Data Dictionary
  Column                  Description             Expected data type
  Match_ID              Identifier for a match  String

  Match_Date            Date on which the match Date
was played              

  Year                  Match year              Integer

  Format                Match format: Test,     String
ODI, or T20I            

  Venue                 Stadium and/or city     String
where the match was
played                  

  Team                  Team represented by the String
player in the row       

  Opponent              Opposing team           String

  Player                Player name             String

  Role                  Player role, such as    String
Batsman, Bowler,
All-rounder, or
Wicketkeeper            

  Runs_Scored           Runs scored by the      Integer
player in the match     

  Balls_Faced           Balls faced by the      Integer
player                  

  Strike_Rate           Batting strike rate     Decimal

  Wickets_Taken         Wickets taken by the    Integer
player                  

  Runs_Conceded         Runs conceded while     Integer
bowling                 
Match_Result          Result from the row's   String
team's perspective
Important Data-Grain Note
Each row represents one player's performance in one match, not a
complete match scorecard. Keep this in mind when calculating match-level
and team-level statistics.

For example, calculate team runs per match by first grouping by
Match_ID and Team, then aggregate those match totals. Do not treat
the sum of every player row as a unique match total without checking the
intended level of analysis.
🧰 Tools and Technologies
  Tool / Library       Purpose
  Python               Main programming language for analysis
Pandas               Loading, cleaning, and transforming data
NumPy                Numerical operations
Matplotlib           Charts and plots
Seaborn              Statistical visualizations
SQLite (sqlite3)   Storing and querying the cleaned data with SQL
OpenPyXL             Reading Excel workbooks with Pandas
⚙️ Project Workflow
1. Data Loading and Inspection
- Load the Excel worksheet into a Pandas DataFrame.
- Inspect the first and last records.
- Check the number of rows and columns.
- Review column names, data types, and descriptive statistics.
- Identify unique teams, players, venues, roles, and formats.
2. Data Cleaning and Validation
The following checks are included in the project workflow:
- Identify missing values.
- Identify exact duplicate rows.
- Convert Match_Date to a date type.
- Validate numeric columns.
- Check for negative runs, balls faced, wickets, or runs conceded.
- Recalculate or validate Strike_Rate.
- Standardize inconsistent text values.
- Normalize Batter and Batsman to one consistent role label if
  both occur.
Do not automatically delete or replace records without checking why the
values are missing or unusual. Keep a record of any changes made.
3. SQL Analysis
Load the cleaned DataFrame into an SQLite table named cricket_data.
Use SQL to perform:
- SELECT, WHERE, ORDER BY
- GROUP BY and HAVING
- Aggregations such as SUM, AVG, COUNT, MIN, and MAX
- Conditional calculations with CASE WHEN
- Common Table Expressions (CTEs)
- Window functions such as RANK, DENSE_RANK, and ROW_NUMBER
4. Python Exploratory Data Analysis
Use Pandas and NumPy to calculate player, team, format, year, and venue
summaries. Use Matplotlib and Seaborn to visualize the results.
🔎 Key Analytical Questions
Batting Analysis
- Who are the top 10 run scorers?
- Which players have the highest average runs per appearance?
- Which players have the highest strike rates?
- Which teams have accumulated the most player-recorded runs?
- How does batting performance vary between Test, ODI, and T20I?
Bowling Analysis
- Who are the leading wicket takers?
- Which players have the lowest bowling average, where the required
  data is available?
- Which teams have the highest recorded wicket totals?
- How does bowling performance differ by format?
- Which players contribute in both batting and bowling?
Team and Match Analysis
- What is the distribution of match results?
- Which teams have the most wins in the available records?
- How do teams perform against different opponents?
- How do results vary by year and format?
- Which venues have hosted the most matches?
Player Performance
- How do players perform in winning and losing records?
- Which players contribute through both runs and wickets?
- How does player performance vary across formats and years?
- Which players have consistent contributions across their recorded
  appearances?
