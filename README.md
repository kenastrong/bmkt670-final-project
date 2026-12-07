# Predicting Los Angeles Dodgers Home Game Attendance 

## Business Question
How many fans will attend an upcoming Los Angeles Dodgers home game at Dodger Stadium?

## Target Variable
Game Attendance

## Prediction Unit
One row in my ML feature table = one Dodgers 2025 regular-season home game at Dodger Stadium

## Data Sources
| Source | What it provides | Access |
|---|---|---|
| MLB Stats API | game ID, date, start time, game type, home/away team names and IDs, venue, day/night, doubleheader game number, probable starting pitcher | Free JSON API pulled from https://statsapi.mlb.com/api/v1/schedule?sportId=1&teamId=119&season=YEAR&hydrate=probablePitcher
| Baseball-Reference | date, opponent, home/away, W/L, runs for and against, division rank, streak, attendance | Hand-downloaded CSV on October 20, 2026, URL: https://www.baseball-reference.com/teams/LAD/YEAR-schedule-scores.shtml, scroll to Team Game-by-Game Schedule, Share & Export, Get table as CSV, Copy CSV text, paste into new file in data/manual as bballref_dodgers_2025.csv |
| Baseball Savant (Statcast) | pitches, game_date, game_PK, whiff%, pitch velocity, pitcher run value, and opponents hits, batting average, and slugging against Dodgers pitchers | Hand-downloaded CSV on October 20, 2026, URL: https://baseballsavant.mlb.com/statcast_search?hfGT=R%7C&hfSea=2026%7C2025%7C2024%7C2023%7C2022%7C&player_type=pitcher&hfTeam=119%7C&group_by=team-date&sort_col=pitches&sort_order=desc#results, Player Type = Pitchers, Season = 2022-2026, Season Type = Regular Season, Team = Dodgers, Group By: Team & Game, exported as CSV and saved in data/manual as savant.csv |


## How to Run
1. Clone the github repository and move into the folder 
    clone link: https://github.com/kenastrong/bmkt670-final-project.git
    folder name: bmkt670-final-project
2. Create and activate a virtual environment
3. Install packages: pip install -r requirements.txt
4. Create an .env file by copying example set up in .env.example and filling in DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD, and ANTHROPIC_API_KEY (do not commit)
5. Create an empty PostgreSQL database named "dodgers_attendance"
6. Pull the data: run each script in etl/ (python etl/extract_mlb_api.py, python etl/check_bball_ref.py, python etl/check_savant.py)
7. Build the database: run sql/schema.sql in pgAdmin or psql inside your empty dodgers_attendance database
8. Confirm it worked: python db_check.py (should print all 7 table names)
9. Rebuild database: python run_pipeline.py (extract -> transform -> load -> quality checks -> train and test model and save predictions -> generate AI summaries)
10. Create/run dashboard: streamlit run dashboard/app.py (may have to open in Google Chrome by copying the link it provides if you are attempting to use Safari and it is showing a blank white page)

## Folder Map
```
bmkt670-final-project/
├── README.md             # this file that explains the project and how to run it
├── requirements.txt      # required packages that must be installed to run all programs 
├── .gitignore            # the files ignored by github
├── .env.example          # variable names to fill in for .env
├── .env                  # your personal settings and keys (not committed)
├── data/manual           # hand-downloaded Baseball-Reference and Savant CSVs
├── docs/                 # data_flow.png, field_sources.md, missing_data.md, model_report.md, dashboard_notes.md, figures/
├── etl/                  # extract, source checks, transform, load, quality checks
├── model/                # train_model.py (saved model is not committed)
├── ai/                   # generate_summaries.py
├── dashboard/            # app.py (Streamlit dashboard)
├── sql/schema.sql        # star schema, ML table, predictions, ai_summaries
├── db_check.py           # lists the tables in the database
└── run_pipeline.py       # runs the full pipeline in order
```

## AI Usage
I used Claude to help me troubleshoot my Git and Postgres setup, help plan what variables to pull from each of my data sources, help draft starter scripts and help draft my field-source table. Claude helped me plan how to clean and combine the sources for the database and ML table and helped draft the code for this process in the transform.py. It gave me ideas on how to handle my missing-data and explained some of the complex code line by line for I could understand what each line of code in each program does in the full scope of my project. Claude helped me understand and use random forest and gradient boosting during model comparison and helped me draft code for comparing, testing and examining these models which I manually adjusted and analyzed. For the dashboard, Claude helped me plan out the four pages, taught me about Streamlit code, helped me draft the Streamlit code for the charts, filters, and prediction tool, and write the script that generated AI summaries. I chose the charts I wanted to use, wrote the captions for the charts, picked the recommendations and limi, chose which inputs to use for the prediction tool, and checked the summaries against my data manually. The summaries themselves are generated by Claude Haiku 5.5 through an Anthropic API. I also used Claude to help when VS code threw errors to find where my mistakes were, many of which were small spelling errors deep in the code. I chose the final variables, related them to their respective tables, tested, ran, and adjusted everything from this help myself manually.