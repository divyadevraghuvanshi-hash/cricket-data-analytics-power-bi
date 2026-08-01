# 🏏 T20 Cricket World Cup 2022 Data Analytics Project

A cricket data analytics and business intelligence project built using **Python, Pandas, and Power BI** to analyze the **2022 T20 Cricket World Cup**.

The project transforms cricket match, batting, bowling, and player information into structured datasets and provides a Power BI dashboard for exploring player and team performance.

---

## 📌 Project Overview

This project analyzes data from the **2022 T20 Cricket World Cup** using Python/Pandas for data preparation and Power BI for interactive visualization.

The project covers:

- Match results
- Winning teams
- Match margins
- Match venues
- Batting performance
- Bowling performance
- Player information
- Player roles
- Batting and bowling styles
- Runs, balls, boundaries, and strike rates
- Wickets, economy, and bowling performance

The project demonstrates an end-to-end analytics workflow:

**Raw Cricket Data → Python/Pandas Transformation → Clean CSV Data → Power BI Dashboard**

---

## 🎯 Project Objectives

The main objectives of this project are to:

- Clean and transform cricket data using Python and Pandas.
- Prepare match-level data for analysis.
- Prepare player information for analysis.
- Connect related datasets using match IDs.
- Analyze batting and bowling performance.
- Identify high-performing players.
- Analyze team and match outcomes.
- Build an interactive Power BI cricket analytics dashboard.

---

## 📊 Dataset

The project contains four processed CSV datasets.

| Dataset | Rows | Columns | Purpose |
|---|---:|---:|---|
| `match_data.csv` | 45 | 7 | Match results and match information |
| `batting_summary.csv` | 699 | 11 | Player batting performance |
| `bowling_summary.csv` | 500 | 14 | Player bowling performance |
| `players_information_with_image.csv` | 219 | 7 | Player profiles and playing information |

### Match Data

`match_data.csv` contains:

| Column | Description |
|---|---|
| `team1` | First team |
| `team2` | Second team |
| `winner` | Match winner |
| `margin` | Winning margin |
| `ground` | Match venue |
| `matchDate` | Match date |
| `matchID` | Unique match identifier |

### Batting Summary

`batting_summary.csv` contains:

| Column | Description |
|---|---|
| `match` | Match name |
| `teamInnings` | Team batting in the innings |
| `battingPos` | Batting position |
| `batsmanName` | Batsman name |
| `runs` | Runs scored |
| `balls` | Balls faced |
| `4s` | Number of fours |
| `6s` | Number of sixes |
| `SR` | Strike rate |
| `Out/Not_Out` | Dismissal status |
| `matchID` | Related match identifier |

### Bowling Summary

`bowling_summary.csv` contains:

| Column | Description |
|---|---|
| `match` | Match name |
| `bowlingTeam` | Team bowling |
| `bowlerName` | Bowler name |
| `overs` | Overs bowled |
| `maiden` | Maiden overs |
| `runs` | Runs conceded |
| `wickets` | Wickets taken |
| `economy` | Economy rate |
| `0s` | Dot balls |
| `4s` | Fours conceded |
| `6s` | Sixes conceded |
| `wides` | Wide balls |
| `noBalls` | No-balls |
| `matchID` | Related match identifier |

### Player Information

`players_information_with_image.csv` contains:

| Column | Description |
|---|---|
| `name` | Player name |
| `team` | Player's team |
| `image` | Player image information |
| `battingStyle` | Batting style |
| `bowlingStyle` | Bowling style |
| `playingRole` | Player role |
| `description` | Player description |

---

## 🛠️ Tools & Technologies

The project contains evidence of the following technologies:

- **Python**
- **Pandas**
- **JSON**
- **Power BI**
- **CSV**
- **Jupyter Notebook**
- **Power BI JSON theme**

### Python Libraries

The notebook explicitly imports:

```python
import pandas as pd
import json
```

---

## 🧹 Data Cleaning & Transformation

The main data preparation work is contained in:

```text
data_cleaning_and_transformation.ipynb
```

### Match Data Transformation

The notebook:

- Loads match information from JSON.
- Converts match summaries into a Pandas DataFrame.
- Renames the `scorecard` field to `matchID`.
- Creates a match-to-ID mapping.
- Supports both team-order combinations of a match.
- Exports the processed data to `match_data.csv`.

### Batting Data Transformation

The notebook:

- Loads batting summary JSON data.
- Combines batting records into one list.
- Converts records into a Pandas DataFrame.
- Creates an `Out/Not_Out` field from dismissal information.
- Removes the original `dismissal` column.
- Cleans unusual characters from player names.
- Removes non-breaking spaces.
- Maps each batting record to a `matchID`.
- Exports the result to `batting_summary.csv`.

### Bowling Data Transformation

The notebook:

- Loads bowling summary JSON data.
- Combines bowling records.
- Converts them into a Pandas DataFrame.
- Maps bowling records to `matchID`.
- Exports the processed data to `bowling_summary.csv`.

### Player Data Transformation

The notebook:

- Loads player information from JSON.
- Converts player information into a Pandas DataFrame.
- Cleans unusual characters from player names.
- Removes non-breaking spaces.
- Exports the processed player information to CSV.

---

## 🔗 Data Relationships

The project uses `matchID` to connect match-level information with batting and bowling records.

Conceptually:

```text
match_data
     │
     │ matchID
     ├──────────────► batting_summary
     │
     └──────────────► bowling_summary
```

Player information provides additional attributes that can be associated with player-level analysis.

---

# 📈 Power BI Dashboard

The project includes the Power BI report:

```text
2022_T20_Cricket_World_Cup_Dashboard-_Best_Final_11_Redesigned.pbix
```

The Power BI report is the primary interactive visualization component of the project.

It can be used to explore the prepared cricket datasets and analyze player and match performance.

### Dashboard Data Sources

The project provides the following prepared datasets for dashboard analysis:

- Match data
- Batting summary
- Bowling summary
- Player information

### Potential Analytical Areas Supported by the Data

The prepared datasets support analysis of:

- Match winners
- Team performance
- Player runs
- Strike rates
- Fours and sixes
- Batting positions
- Wickets
- Bowling economy
- Dot balls
- Bowling discipline
- Player roles
- Batting styles
- Bowling styles

> The `.pbix` file is included in the project, but its internal report structure and DAX metadata are not directly exposed by the project files available for inspection. Therefore, this README does not invent specific dashboard pages, measures, or visuals.

---

## 🎨 Power BI Theme

The project includes:

```text
Cricket_Analytics_Pro_Dark_Theme.json
```

The theme is designed around a dark cricket analytics interface.

The theme configuration includes:

- Dark navy background
- Light text
- Poppins titles
- Rounded visual borders
- Multiple analytical accent colors
- Consistent visual formatting

The theme's primary background is configured as:

```text
#0B1120
```

and visual backgrounds use:

```text
#172033
```

---

# 🔍 Key Analytical Questions

The datasets support questions such as:

### Match Analysis

- Which teams won the most matches?
- What were the winning margins?
- Which grounds hosted the matches?
- Which teams participated in the tournament?
- How many matches were played?

### Batting Analysis

- Which batsmen scored the most runs?
- Which players had the highest strike rates?
- Who hit the most fours?
- Who hit the most sixes?
- Which batting positions produced the most runs?
- How many players were dismissed versus not out?

### Bowling Analysis

- Which bowlers took the most wickets?
- Which bowlers had the best economy rates?
- Who bowled the most dot balls?
- Which bowlers conceded the most fours or sixes?
- Which bowlers delivered the most wides or no-balls?

### Player Analysis

- Which teams had the most player profiles?
- What are the players' batting styles?
- What are their bowling styles?
- What are their playing roles?

---

# 💡 Key Insights from the Processed Data

The following observations are calculated from the supplied processed CSV files.

### 🏆 Match Results

The match dataset contains:

- **45 match records**
- **7 unique grounds**
- **16 participating teams**

Among the recorded match results:

| Team | Wins |
|---|---:|
| England | 5 |
| Pakistan | 4 |
| Netherlands | 4 |
| India | 4 |
| Sri Lanka | 4 |

There are also **3 matches marked as abandoned**.

### 🏏 Batting Performance

The batting summary contains:

- **699 batting records**
- **11,169 total runs** across the supplied batting records.

Top run scorers in the processed batting dataset include:

| Player | Runs |
|---|---:|
| Virat Kohli | 296 |
| Max O'Dowd | 242 |
| Suryakumar Yadav | 239 |
| Jos Buttler(c) | 225 |
| Kusal Mendis | 223 |

### 🎯 Bowling Performance

The bowling summary contains:

- **500 bowling records**
- **515 total wickets** recorded across the supplied bowling records.

Top wicket-takers include:

| Bowler | Wickets |
|---|---:|
| Wanindu Hasaranga de Silva | 15 |
| Bas de Leede | 13 |
| Sam Curran | 13 |
| Blessing Muzarabani | 12 |
| Shaheen Shah Afridi | 11 |

### 👤 Player Information

The player information dataset contains:

- **219 player records**
- **16 teams represented**

The dataset also provides player role, batting style, bowling style, and descriptive information.

---

# 📁 Project Structure

```text
Cricket Data Analytics Project Using Python, Pandas and Power BI/
│
├── 2022_T20_Cricket_World_Cup_Dashboard-_Best_Final_11_Redesigned.pbix
│
├── batting_summary.csv
│
├── bowling_summary.csv
│
├── Cricket_Analytics_Pro_Dark_Theme.json
│
├── data_cleaning_and_transformation.ipynb
│
├── match_data.csv
│
└── players_information_with_image.csv
```

---

# 🚀 How to Use This Project

## 1. Explore the Data

Open the CSV files using Excel, Power BI, Python, or another data-analysis tool.

The four main datasets are:

```text
match_data.csv
batting_summary.csv
bowling_summary.csv
players_information_with_image.csv
```

---

## 2. Run the Python Transformation Notebook

Open:

```text
data_cleaning_and_transformation.ipynb
```

The notebook demonstrates how the cricket JSON data was:

1. Loaded using Python.
2. Converted into Pandas DataFrames.
3. Cleaned and transformed.
4. Connected using match IDs.
5. Exported as CSV datasets.

> The notebook contains original file paths from the development environment, so those paths may need to be changed before running the notebook on another computer.

---

## 3. Open the Power BI Dashboard

Open:

```text
2022_T20_Cricket_World_Cup_Dashboard-_Best_Final_11_Redesigned.pbix
```

The report can be used to interactively analyze the prepared cricket datasets.

---

## 4. Use the Power BI Theme

The project includes:

```text
Cricket_Analytics_Pro_Dark_Theme.json
```

This theme can be imported into Power BI to reproduce the project's dark cricket analytics visual style.

---

# 📌 Skills Demonstrated

This project demonstrates:

- Python
- Pandas
- Data Cleaning
- Data Transformation
- JSON Data Processing
- CSV Data Preparation
- Exploratory Data Analysis
- Power BI
- Data Visualization
- Dashboard Development
- Data Modeling
- Cricket Analytics
- Player Performance Analysis
- Team Performance Analysis
- Business Intelligence

---

# 📚 Conclusion

The T20 Cricket World Cup 2022 Data Analytics Project demonstrates an end-to-end approach to sports data analytics.

Python and Pandas are used to transform raw JSON cricket information into structured datasets covering **matches, batting, bowling, and player profiles**.

The cleaned datasets are then made available for Power BI analysis, allowing users to explore performance from both **team and player perspectives**.

The project demonstrates practical skills in **data cleaning, transformation, data modeling, visualization, and interactive dashboard development**.

---

# 👨‍💻 Author

**Divya Dev Raghuvanshi**
