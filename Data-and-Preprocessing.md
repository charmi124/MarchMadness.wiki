A page detailing the data used, including but not limited to: an outline of necessary pre-processing steps

## 1. Our Datasets
Our project utilizes 3 historical NCAA basketball datasets: 
<img width="696" height="171" alt="Screenshot 2026-12-14 at 12 11 20 PM" src="https://github.com/user-attachments/assets/136a820a-e20e-48d6-9a28-c9a24048cc69" />

* The **regular season results** dataset uses past team performance from the season
* The **tournament results** dataset uses data from winners of the NCAA tournament
* The **tournament seeds** dataset uses data from the ranks after the NCAA tournament 

**Data Source:** https://github.com/KernelMcGregor/2026MMMLM?utm 

## 2. Data Relevance and Reliability

The datasets are relevant and believable to our research because they contain actual historical NCAA basketball results from the 1985-2025 seasons. The datasets show how teams performed during the regular season, their tournament rankings, and game results from the past. This information helps us build and test our prediction models. Additionally, the datasets could combine because they use the same team IDs and seasons. 

## 3. Data Preprocessing

The original datasets contained different types of basketball information. Before training our machine learning models, we needed to prepare and combine this information. Our goal was to transform the three original datasets into four meaningful predictor variables that could be used to predict the winner of a tournament matchup.

### 3.1 Calculating our Team Statistics

Before combining our datasets, we looked at the following:
* Dataset dimensions
* Column names
* Missing values
* Duplicate rows
* Years covered

### 3.2 Cleaning data

Tournament seeds were stored as text such as W01 and X08. So we took the numerical part of each seed:
* Example:
* * W01 = 1
* * X08 = 8

The lower seed number represents a higher ranked team. 

### 3.3 Regular Season Team Statistics

We organized our regular season team data to provide a record for every game the team played by grouping it by:
* Total Wins 
* Win Percentage
* Average Points Scored
* Average Points Allowed

We also merged our regular season statistics with the seed dataset using **Season** and **Team ID** to combine our datasets.

### 3.4 Predictor Variables
Created 4 predictor variables: Team A <smaller numerical Team ID> - Team B statistics

* **Seed Difference:** Team A Seed - Team B Seed
*** Win Percentage Difference:** Team A Win % - Team B Win %
* **Points Scored Difference:** Team A Avg. Points Scored - Team B Avg. Points Scored
* **Points Allowed Difference:** Team A Avg. Points Allowed − Team B Avg. Points Allowed

example)
Team A seed is 2 and Team B seed is 5:
`SeedDiff = 2 - 5 = -3`

### 3.5 Target Variable

We used a binary classification strategy to determine if teams would win or if teams would lose with 2 possible outcomes: 

Our Target variable: **Win**
* **1**: team A won
* **0**: team A lost

### 3.6 Splitting our Data

We split up our tournament games into training, validation, and testing sets based on seasons.

<img width="536" height="73" alt="Screenshot 2026-12-15 at 8 42 46 PM" src="https://github.com/user-attachments/assets/f085c9c2-b11e-4137-a1dc-448dbd43a924" />

_**Training**_

* 76.7%
* Seasons: 1985-2015
* * 31 tournaments
* * 1,983 games

We wanted most of our data to be trained to learn patterns from past tournament games. 
The model looks at information like seed differences, win percentage differences, points scored, and points allowed to learn what might help predict a winner. 

_**Validation**_
* 10.4%
* Seasons: 2016-2019
* * 268 games

We needed separate games to compare our K values in order to select the best K for KNN. We tested odd integers to reduce the chances of a tie. Out of the K values that we tested K = 31 had the highest validation accuracy

_**Testing**_
* 12.9%
* Seasons: 2021-2025
* * 334 games

We kept the most recent games separate to evaluate how well our models predicted unseen outcomes. This would give us an more realistic idea of how well our models might perform in the future when we predict future NCAA tournament games.

<img width="1256" height="793" alt="Screenshot 2026-12-15 at 8 35 54 PM" src="https://github.com/user-attachments/assets/77352256-b347-4a15-a767-84a0aa85c717" />
> Note that there was no 2020 NCAA Season
