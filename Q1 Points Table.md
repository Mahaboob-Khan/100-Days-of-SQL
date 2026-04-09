# Q1 Points Table
## Write SQL query to identify the no of matches played, won, lost by each team?
<details>
  <summary>Table Schema & Data Load</summary>
  
  `icc_world_cup` **Table**
  
  | Column Name   | Type         |
  | :------------ |:-------------|
  | Team_1        | VARCHAR(20)  |
  | Team_2        | VARCHAR(20)  |
  | Winner        | VARCHAR(20)  |

  **Table Creation DDL:**
  ```sql
  CREATE TABLE icc_world_cup (
    Team_1 VARCHAR(20),
    Team_2 VARCHAR(20),
    Winner VARCHAR(20)
  );
  ```

  **Data Load:**
  ```sql
  INSERT INTO icc_world_cup(Team_1, Team_2, Winner) VALUES
  ('India','SL','India'),
  ('SL','Aus','Aus'),
  ('SA','Eng','Eng'),
  ('Eng','NZ','NZ'),
  ('Aus','India','India') ;
  ```
</details>

<details>
  <summary>Sample Input & Sample Output </summary>

  **Sample Input:**
  `icc_world_cup`
  
  | Team_1  | Team_2  | Winner  |
  | :--- | :--- | :--- |
  | India | SL | India |
  | SL | Aus | Aus |
  | SA | Eng | Eng |
  | Eng | NZ | NZ |
  | Aus | India | India |

  **Sample Output:**
  | team_name | no_of_matches_played | no_of_matches_won | no_of_losses |
  | :---  | :--- | :--- | :--- |
  | India | 2 | 2 | 0 |
  | Eng   | 2 | 1 | 1 |
  | Aus   | 2 | 1 | 1 |
  | SA    | 1 | 0 | 1 |
  | NZ    | 1 | 1 | 0 |
  | SL    | 2 | 0 | 2 |
</details>

<details>
  <summary>Solution </summary>

  `Method 1`
  ```sql
  WITH
  teams_played AS (
    SELECT team_1 AS team_name FROM icc_world_cup
    UNION ALL
    SELECT team_2 AS team_name FROM icc_world_cup
  ),
  matches_played AS (
    SELECT team_name, COUNT(*) AS no_of_matches_played FROM teams_played GROUP BY team_name
  ),
  winners AS (
    SELECT Winner, COUNT(*) AS matches_won FROM icc_world_cup GROUP BY Winner
  )
  SELECT
    team.team_name,
    team.no_of_matches_played,
    COALESCE(win.matches_won,0) AS no_of_matches_won,
    team.no_of_matches_played - COALESCE(win.matches_won,0) AS no_of_losses
  FROM matches_played team
  LEFT JOIN winners win ON team.team_name = win.Winner
  ```

`Method 2`
  ```sql
  WITH
  points_table AS (
    SELECT team_1 AS team_name, CASE WHEN team_1 = winner THEN 1 ELSE 0 END AS win_flag FROM icc_world_cup
    UNION ALL
    SELECT team_2 AS team_name, CASE WHEN team_2 = winner THEN 1 ELSE 0 END AS win_flag FROM icc_world_cup
  )
  SELECT
    team_name,
    COUNT(1) AS no_of_matches_played,
    SUM(win_flag) AS no_of_matches_won,
    COUNT(1) - SUM(win_flag) AS no_of_losses
  FROM points_table
  GROUP BY team_name;
  ```
</details>