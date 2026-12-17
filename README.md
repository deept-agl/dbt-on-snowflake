# dbt Projects on Snowflake: build a dbt project from zero inside Snowflake (step by step)

**Build, test, deploy and schedule a full dbt project without leaving Snowflake.** No local dbt install, no profiles with passwords. A cricket league's ball-by-ball data goes from raw tables to a batting leaderboard with staging views, a seed, a dimension, an incremental fact, tests, a deployed `DBT PROJECT` object and a nightly task.

[![Watch the build on YouTube](https://img.youtube.com/vi/U6aLYDri1Qs/maxresdefault.jpg)](https://youtu.be/U6aLYDri1Qs)

▶️ **Video walkthrough:** [Build a dbt Project from Zero Inside Snowflake: Step-by-Step](https://youtu.be/U6aLYDri1Qs)

---

## What this project does

A fictional 8-team cricket league plays 28 matches. The scoring app writes messy raw data (`'runs'`, `'Runs '`, `' RUNS'`, role codes like `' Ar'`). The league website needs a clean season leaderboard.

You grow a dbt project called `cricket_dbt` one file at a time inside a Snowsight **Workspace**, run it on a `DEV` schema, then deploy it as a versioned `DBT PROJECT` object that a task runs every night against `PROD`.

The bonus script shows why `dbt build` beats `dbt run` + `dbt test`: with `run`, a bad row reaches the website before the tests fail. With `build`, the failing test stops the downstream models.

## Architecture

```mermaid
flowchart LR
    subgraph RAW["LEAGUE_DB.RAW"]
        T[(TEAMS)]; P[(PLAYERS)]; M[(MATCHES)]; B[(BALLS)]
    end
    subgraph STG["staging (views)"]
        st[stg_teams]; sp[stg_players]; sm[stg_matches]; sb[stg_balls]
    end
    SEED[["seed: player_roles.csv"]]
    subgraph MARTS["marts (tables)"]
        D[dim_players]
        F["fct_balls<br/>incremental, unique_key ball_id"]
        L["batting_leaderboard"]
    end
    T --> st; P --> sp; M --> sm; B --> sb
    sp --> D; st --> D; SEED --> D
    sb --> F; sm --> F
    F --> L; D --> L
    L --> W(["League website"])
    TASK["Task NIGHTLY_LEADERBOARD<br/>23:30 IST<br/>EXECUTE DBT PROJECT build --target prod"] -.-> MARTS
```

## Prerequisites

- A Snowflake account (a free trial works) with a role that can use `ACCOUNTADMIN` once, to grant `EXECUTE TASK`.
- Snowsight with **Workspaces** (Projects > Workspaces) and dbt Projects on Snowflake available in your region.
- Nothing to install locally. All tests are built-in dbt tests, so no `dbt deps` and no external network access is needed.

## Setup and run order

```bash
git clone https://github.com/deept-agl/dbt-on-snowflake.git
```

| # | Where | Step | What happens |
|---|---|---|---|
| 1 | Worksheet | `00_setup.sql` | Creates `LEAGUE_WH`, `LEAGUE_DB` with schemas `RAW`, `DEV`, `PROD`, and generates the raw data: 8 teams, 88 players, 28 matches, 6,720 balls. |
| 2 | Workspace | Create a workspace with an empty `cricket_dbt/` folder | This is where the dbt project lives. |
| 3 | Workspace | [`build_steps/`](build_steps/README.md) steps 01 to 05 | Copy each file into `cricket_dbt/` (every file's first line says where it goes). `compile`, then `run` creates 4 staging views in `LEAGUE_DB.DEV`, `seed` loads `player_roles`, `run` builds `dim_players`. |
| 4 | Workspace | Step 06, `fct_balls.sql` | `run` builds the incremental fact table (6,720 rows). |
| 5 | Worksheet + workspace | `01_new_match_incremental.sql` | Inserts match 29 (240 balls). `run` again: the fact grows to 6,960, and `QUERY_HISTORY` shows a `MERGE` of only the new rows. |
| 6 | Workspace | Steps 07 and 08 | Adds `batting_leaderboard`, the schema tests and the singular test `assert_runs_off_bat_in_range`. `build` runs every model and test in DAG order. |
| 7 | Worksheet + workspace | `02_deploy_and_schedule.sql` | Checks the dev output, then **Connect > Deploy dbt project** as `LEAGUE_DB.PROD.CRICKET_DBT`. Runs `seed` and `build --target prod` with `EXECUTE DBT PROJECT`, and creates task `NIGHTLY_LEADERBOARD` (cron 23:30 Asia/Kolkata). |
| 8 | Optional | `03_scoreboard_goes_backwards.sql` | Injects a typo'd outcome and a `-4` run. Compare `run` then `test` with `build`. |
| 9 | Worksheet | `04_cleanup.sql` | Suspends the task and drops everything. |

**Config and secrets:** none. `profiles.yml` has `account: 'not needed'` and no password, because dbt Projects on Snowflake runs inside your Snowflake session. Targets: `dev` → `LEAGUE_DB.DEV`, `prod` → `LEAGUE_DB.PROD`, both with `SYSADMIN` and `LEAGUE_WH`.

## Expected output

- After step 3: views `STG_TEAMS`, `STG_PLAYERS`, `STG_MATCHES`, `STG_BALLS` in `LEAGUE_DB.DEV`, and `BALL_OUTCOME` has only 4 clean values.
- `FCT_BALLS`: 6,720 rows, then 6,960 after the new match, loaded with a `MERGE`.
- `build`: all models and tests pass. `BATTING_LEADERBOARD` has one row per batter with runs, balls faced, strike rate, fours, sixes and times out.
- `SHOW DBT PROJECTS IN SCHEMA LEAGUE_DB.PROD` lists `CRICKET_DBT`, and `TASK_HISTORY` shows `NIGHTLY_LEADERBOARD` succeeded.
- Bonus: with `run`, player 701's runs drop by 4. With `build`, the staging tests fail, the marts are skipped and the leaderboard stays correct.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Insufficient privileges` creating or resuming the task | Run the `GRANT EXECUTE TASK ON ACCOUNT TO ROLE SYSADMIN` line in `00_setup.sql` as `ACCOUNTADMIN`. |
| `dbt deps` or package errors | This project uses no packages on purpose. A trial account has no external network access for `dbt deps`. |
| `ref('player_roles')` not found | Run `seed` before building `dim_players`. |
| Fact table didn't grow after the new match | Make sure you ran `01_new_match_incremental.sql` and then `run` in the workspace with target `dev`. |
| Task fails to run dbt | The task must be in the same database and schema as the dbt project object and must use a warehouse. Serverless tasks can't run dbt. |
| Shipping a new version wipes run history | Use `ALTER DBT PROJECT ... ADD VERSION`, not `CREATE OR REPLACE`. |

## Cleanup

Run `04_cleanup.sql`: it suspends `NIGHTLY_LEADERBOARD` and drops `LEAGUE_DB` (with the dbt project object and the task) and `LEAGUE_WH`. Delete the workspace under Projects > Workspaces if you no longer need it.

## What you'll learn

- dbt Projects on Snowflake and Snowsight Workspaces
- Sources, staging views, seeds, `ref()` and the lineage graph
- Incremental models with `is_incremental()` and `unique_key`
- Schema tests, singular tests, and why `dbt build` protects downstream tables
- Deploying a `DBT PROJECT` object and scheduling `EXECUTE DBT PROJECT` with a task
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
