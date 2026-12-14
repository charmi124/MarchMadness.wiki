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


| Before | After |
|---|---:|
| W01 | 1 |
| X05 | 5 |
| Y12 | 12 |


- **Winning Percentage:** How often a team won its games.
- **Average Points Scored:** How many points a team typically scored per game.
- **Average Points Allowed:** How many points a team typically gave up per game.

| Statistic | Calculation |
|---|---|
| Winning Percentage | Games Won / Total Games Played |
| Average Points Scored | Total Points Scored / Total Games Played |
| Average Points Allowed | Total Points Allowed / Total Games Played |

For example, if a team won 24 out of 30 regular-season games, its winning percentage would be 80%.

These statistics allow us to summarize each team's overall, offensive, and defensive performance.



### 3.2 Our Four Predictor Variables

### 3.3 Splitting Matchups
