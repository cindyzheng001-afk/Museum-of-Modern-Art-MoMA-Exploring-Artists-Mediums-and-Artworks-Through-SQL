# Museum of Modern Art (MoMA): Exploring Artists, Mediums, and Artworks Through SQL
 
A SQL-based analysis of the Museum of Modern Art's collection, exploring trends in gender representation, artwork visibility, artist productivity, and medium diversity across 157,630 records.
 
## Project Overview
 
This project uses SQL to uncover patterns in the MoMA dataset, examining the relationships between artists, the mediums they use, and whether their works are on display. The analysis covers a range of SQL techniques including joins, subqueries, CTEs, set operators, and data modification.

## Dataset
 
- **Source:** Maven Analytics Data Playground
- **Tables:**
  - `Artworks` — 30 fields describing works in MoMA's collection
  - `Artists` — 9 fields pertaining to artist identity
  - `MoMA_OnView` — 12 fields on currently displayed works
- **Total Records:** 157,630

## SQL Techniques Used
 
| Technique | Purpose |
|---|---|
| JOIN | Artist and artwork relationships |
| LEFT JOIN | Identifying artists without artworks in the collection |
| Subquery | Running totals and popular mediums per country |
| Common Table Expression (CTE) | Analyzing the gender gap in art acquisition over time |
| Set Operators (INTERSECT) | Comparing historical mediums pre-1950 vs. post-2000 |
| Data Modification (ALTER/UPDATE) | Adding a Life Status column to the Artists table |
| Window Functions (RANK) | Ranking mediums by usage per nationality |
 
## Questions Answered
 
1. What are the top 10 mediums used by female artists?
2. What are the top 10 mediums used by male artists?
3. Are there any artists in the database with no artworks in the collection?
4. What was the age of the artist when their artwork was acquired?
5. What is the yearly gender gap for art acquisition?
6. What is the running total of artworks acquired per year?
7. What are the most popular mediums in each country?
8. Which mediums were used both before 1950 and again after 2000?
9. Can we add a column to identify whether an artist is deceased or living?

## Key Findings
 
- The dataset is dominated by American male artists, which influences many of the results throughout the analysis.
- Gelatin silver print is the most common medium for both male and female artists, though men favored pencil on paper while women favored pencil on tracing paper as their third most common medium.
- MoMA most commonly acquires artwork when artists are between 81 and 90 years old, followed by 41 to 50.
- Male artists dominate acquisition records, though female artist acquisitions began to increase before a broad decline in 2020 and after.
- Non-binary and other gender identities had such low representation that they were not visible in the visualizations.
- Print, paper, and pencil on paper were the most common mediums both before 1950 and after 2000, reflecting the timeless accessibility of these materials.
- 60 artists appear in the database with no artworks in the collection, the majority of whom are American.

## Tools and Technologies
 
- **SQL Server (T-SQL)** — Querying, data exploration, and modification
- **Microsoft SQL Server Management Studio** — Database environment
- **Power BI** — Data visualization
- **.NET Interactive / Polyglot Notebooks** — Notebook environment for running SQL queries

 
## How to Run
 
1. Set up a local SQL Server instance and create a database named `MoMA`
2. Import the three CSV files (`Artworks`, `Artists`, `MoMA_OnView`) as tables
3. Run the SQL scripts in order, following the question sections in the project
4. Connect Power BI to the database to reproduce the visualizations
