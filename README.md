# NBA 2024 Shots Analysis

**Author:** Esha More  
**GitHub:** [https://github.com/mteshmore/NBA-Analysis](#)  
**Description:** Analysis of NBA 2024 shot data to explore team performance, player positions, shot types, and scoring correlations using Python.

---

## Project Overview
This project analyzes NBA 2024 shot data to answer questions such as:

- Which teams scored the most points over the season?
- How do different player positions contribute to scoring?
- How do action types and shot types correlate with points scored and shot success?

The project demonstrates an end-to-end workflow including **data cleaning, feature engineering, statistical analysis, and visualization**.

---

## Data
- **Source:** `NBA_2024_Shots.csv` (local file in the repo)  
- **Key Columns:**
  - `TEAM_NAME` – NBA team name
  - `POSITION` – Player position
  - `ACTION_TYPE` – Type of shot
  - `SHOT_TYPE` – 2PT or 3PT
  - `SHOT_MADE` – Boolean indicating if the shot was made
  - `ZONE_NAME` – Location of the shot

---

## Dependencies
- Python 3.x
- `pandas`
- `matplotlib`
- `math`

Install dependencies via pip:

```bash
pip install pandas matplotlib
