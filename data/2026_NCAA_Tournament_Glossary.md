# 2026 NCAA Tournament Data — Column Glossary

This glossary defines every column in `2026_NCAA_Tournament_Data.csv`. Use it to understand what each data point measures, its source, and how to interpret it when making predictions.

---

## 🏷️ BRACKET IDENTITY

| Column | Definition |
|--------|------------|
| **Team** | Official team name |
| **Overall_Seed** | The NCAA Selection Committee's true ranking of all 68 teams from 1 (best) to 68 (worst). Determines bracket placement. |
| **Region** | The region of the bracket the team is assigned to: East, West, Midwest, or South. The regional champion advances to the Final Four. |
| **Region_Seed** | The team's seed within their region, 1–16. A 1-seed plays a 16-seed in Round 1, a 2-seed plays a 15-seed, etc. |
| **Conference** | The athletic conference the team competes in during the regular season (e.g., ACC, Big Ten, SEC, Big 12). |
| **Bid_Type** | How the team qualified: `Auto` = won their conference tournament (automatic bid); `At-Large` = selected by the committee based on overall resume. |
| **First_Four** | `Y` = team must play a First Four game (play-in game in Dayton) to enter the main bracket. `N` = team starts directly in the Round of 64. |
| **R1_Opponent** | The team's Round 1 opponent. For First Four teams, this indicates who they play in Dayton and who the winner faces. |

---

## 📊 SEASON RECORD

| Column | Definition |
|--------|------------|
| **Wins** | Total regular season wins (Division I opponents only, per Kaggle data). |
| **Losses** | Total regular season losses (Division I opponents only). |
| **Conf_Record** | Win-loss record in conference play only. Reflects performance against the team's direct conference competition. |
| **Home_Record** | Win-loss record in home games. Home teams typically have a 3–4 point advantage. |
| **Road_Record** | Win-loss record in away games. Road wins are weighted more heavily by the NCAA selection committee as quality wins. |
| **Neutral_Record** | Win-loss record on neutral courts (neither team's home gym). Tournament games are all played at neutral sites. |
| **NonCon_Record** | Win-loss record against non-conference opponents. Reflects strength of scheduling and performance against teams outside the team's regular competition. |
| **Last_10** | Win-loss record in the final 10 regular season games. A momentum/form indicator going into the tournament. |
| **Conf_Tourney_Finish** | How far the team advanced in their conference tournament: Champion, Runner-Up, Semifinals, Quarterfinals, Second Round, First Round, or Did Not Play. Conference tournament champion receives an automatic bid. |

---

## 🧮 KENPOM EFFICIENCY METRICS
*Source: kenpom.com — Ken Pomeroy's adjusted efficiency ratings. All metrics are adjusted for opponent strength and pace of play.*

| Column | Definition |
|--------|------------|
| **KenPom_Rank** | Overall KenPom ranking (1 = best team in the country). Based on Adjusted Efficiency Margin. |
| **AdjEM** | Adjusted Efficiency Margin. Points scored per 100 possessions minus points allowed per 100 possessions, adjusted for opponent strength. Higher = better. KenPom's primary efficiency metric. A team with AdjEM of +30 is exceptional; +15 is tournament-caliber. |
| **AdjO** | Adjusted Offensive Efficiency. Points scored per 100 possessions, adjusted for opponent defense. National average is approximately 105–108. |
| **AdjO_Rank** | National rank in Adjusted Offensive Efficiency (1 = best offense). |
| **AdjD** | Adjusted Defensive Efficiency. Points allowed per 100 possessions, adjusted for opponent offense. Lower = better defense. |
| **AdjD_Rank** | National rank in Adjusted Defensive Efficiency (1 = best defense). |
| **AdjT** | Adjusted Tempo. Estimated number of possessions per 40 minutes, adjusted for opponent. Higher = faster pace. National average is approximately 67–69. |
| **AdjT_Rank** | National rank in pace of play (1 = fastest). Useful for predicting game totals and style matchups. |
| **Luck** | KenPom Luck rating. Measures how a team's record compares to what their efficiency metrics would predict. Positive = team won more close games than expected (potentially unsustainably lucky); Negative = team lost more close games than efficiency suggests (potentially unlucky). Range is typically -0.15 to +0.15. |
| **Luck_Rank** | National rank in Luck (1 = luckiest). Teams with very high luck ratings may be due for regression in the tournament. |

---

## 🗺️ STRENGTH OF SCHEDULE
*Source: kenpom.com*

| Column | Definition |
|--------|------------|
| **SOS_Net_Rating** | Average adjusted efficiency margin of all opponents faced. Higher = harder overall schedule. The primary measure of how difficult a team's full schedule was. |
| **SOS_Rank** | National rank in overall Strength of Schedule (1 = hardest schedule). |
| **NonCon_SOS_Net** | Average adjusted efficiency margin of non-conference opponents only. Reflects how aggressively a team scheduled outside their conference. Important because teams control their non-conference schedule. |
| **NonCon_SOS_Rank** | National rank in non-conference Strength of Schedule (1 = hardest non-conf schedule). |

---

## 🏆 QUADRANT RECORDS
*Source: WarrenNolan.com — The NCAA Selection Committee uses quadrant records as the primary framework for evaluating team resumes.*

**Quadrant definitions (based on opponent NET rank and game location):**
- **Q1:** Home vs. NET 1–30 | Neutral vs. NET 1–50 | Away vs. NET 1–75 *(hardest wins)*
- **Q2:** Home vs. NET 31–75 | Neutral vs. NET 51–100 | Away vs. NET 76–135
- **Q3:** Home vs. NET 76–160 | Neutral vs. NET 101–200 | Away vs. NET 136–240
- **Q4:** Home vs. NET 161–365 | Neutral vs. NET 201–365 | Away vs. NET 241–365 *(easiest wins)*

| Column | Definition |
|--------|------------|
| **Q1_Record** | Win-loss record in Quadrant 1 games. The most important metric the committee uses. Q1 wins are the highest-quality wins; Q1 losses are excusable. A team with many Q1 wins and few Q1 losses has a strong resume. |
| **Q2_Record** | Win-loss record in Quadrant 2 games. Good wins, but expected. Q2 losses hurt a resume. |
| **Q3_Record** | Win-loss record in Quadrant 3 games. Wins here are expected; losses are damaging. |
| **Q4_Record** | Win-loss record in Quadrant 4 games. Wins are expected and don't help the resume; losses are very damaging. |
| **Avg_NET_Wins** | Average NET rank of teams this team defeated. Lower = beat better opponents on average. |
| **Avg_NET_Losses** | Average NET rank of teams this team lost to. Lower = lost to better opponents on average. High Avg_NET_Losses with low Avg_NET_Wins indicates a team that beat weak opponents and lost to good ones. |

---

## 📈 MULTI-SYSTEM RANKINGS
*Source: WarrenNolan.com comparison table + Kaggle MMasseyOrdinals.csv. These are independent computer rating systems, each using different methodologies. Lower rank = better team in all cases.*

| Column | Definition |
|--------|------------|
| **NET_Rank** | NCAA Evaluation Tool. The official ranking system used by the NCAA Selection Committee since 2019. Combines game results, opponent quality, game location, scoring margin, and efficiency. The committee's primary tool for seeding decisions. |
| **RPI_Rank** | Rating Percentage Index. An older metric (pre-2019) based on win percentage, opponent win percentage, and opponent's opponent win percentage. Still tracked as historical context. |
| **ELO_Rank** | WarrenNolan's ELO rating. An Elo-style system adapted from chess rankings. Adjusts for win/loss outcomes relative to expectations; does not factor in margin of victory. |
| **KPI_Rank** | Key Performance Index. Focuses on game-by-game performance relative to expectations, adjusted for opponent quality and location. Used by the committee as a supplementary metric. |
| **SOR_Rank** | Strength of Record. Measures how impressive a team's record is given the difficulty of their schedule. Directly answers: "How hard was it to achieve this record?" Used by the committee as a supplementary metric. |
| **WAB_Rank** | Wins Above Bubble. Measures total wins relative to how many wins the average bubble team would have accumulated against the same exact schedule. A team with high WAB beat their schedule more convincingly than a bubble team would. |
| **BPI_Rank** | ESPN Basketball Power Index. ESPN's proprietary predictive model. Estimates team strength based on game-by-game performance. Factors in game location, opponent strength, and margin of victory. |
| **TRank** | BartTorvik T-Rank. Similar to KenPom but uses slightly different methodology. Includes "garbage time" adjustments (discounts blowout margins). Highly respected among analytics community. |
| **Sagarin_Rank** | Jeff Sagarin's computer rating. One of the oldest and most respected systems, used by the NCAA since 1984. Combines a pure results-based Elo component with a point-margin predictor. Source: Kaggle MMasseyOrdinals.csv (system code: MAS), final pre-tournament rankings. |

---

## 🏛️ PROGRAM & COACH HISTORY
*Source: Kaggle MTeamCoaches.csv + MNCAATourneyCompactResults.csv + dbwoerner.com*

| Column | Definition |
|--------|------------|
| **Coach_Name** | Current head coach's name. |
| **Coach_Tourney_Wins** | Head coach's all-time NCAA tournament wins across their entire career (all programs). Measures tournament experience and ability to prepare teams for March. |
| **Coach_Tourney_Losses** | Head coach's all-time NCAA tournament losses across their entire career. |
| **Historical_Tourney_Appearances** | Number of times this program has appeared in the NCAA tournament historically (through 2025). Programs with more appearances typically have more experience navigating tournament pressure. |
| **Historical_Tourney_Win_Pct** | The program's all-time win percentage in NCAA tournament games (through 2025). Higher = more tournament success historically. |

---

## 💰 MARKET SIGNALS
*Source: DraftKings Sportsbook (as of Selection Sunday, March 15, 2026).*

| Column | Definition |
|--------|------------|
| **Championship_Odds_DK** | DraftKings moneyline odds to win the national championship. Format: `+333` means a $100 bet wins $333. Shorter odds (e.g., +325) = bigger favorite. Longer odds (e.g., +50000) = heavy underdog. These odds encode the market's probability estimate of each team winning it all. |
| **R1_Spread** | Opening point spread for the team's Round 1 game. Negative = favorite (e.g., -14.5 means favored by 14.5 points). Positive = underdog (e.g., +14.5 means getting 14.5 points). |
| **R1_OU** | Opening over/under total for the Round 1 game. The predicted combined score of both teams. Reflects expected pace, offensive efficiency, and defensive strength of the matchup. |

---

## 📍 CONTEXT & INTANGIBLES

| Column | Definition |
|--------|------------|
| **Distance_to_R1_Site_Miles** | Driving distance in miles from the team's campus to their Round 1 tournament site. Source: bauertology.com. Teams playing close to home typically enjoy significant fan support, which can create a quasi-home-court advantage even on a neutral floor. Teams playing far from home may feel more isolated. |
| **Hist_Seed_R1_Win_Pct** | Historical first-round win percentage for teams with this same seed, from 1985–2025. Example: 1-seeds have won 98.7% of Round 1 games; 12-seeds have won 36.1%. Provides a base rate prior for upset probability. |
| **Key_Injury_Notes** | ⚠️ *INCOMPLETE — best-effort, not available for all 68 teams.* Notable injuries or roster availability issues as of Selection Sunday, March 15, 2026. Only populated where credible reports exist. Absence of a note does not mean a team is fully healthy — it means no notable injury news was publicly reported. |

---

## 📌 NOTES FOR MODELS

1. **All rankings are as of Selection Sunday (March 15, 2026)** unless otherwise noted. Rankings may differ slightly from mid-season snapshots.
2. **Lower rank number always means better** for all ranking columns (NET_Rank, KenPom_Rank, Sagarin_Rank, etc.).
3. **First Four teams** (First_Four = Y) must win a play-in game before their "Round 1" game. They face extra fatigue and travel. Their R1_Spread and R1_OU reflect the game they would play *if they advance* from the First Four.
4. **Overall_Seed vs Region_Seed:** Overall_Seed (1–68) is the committee's true ranking across all teams. Region_Seed (1–16) is the seed within their specific region. A team can be Overall_Seed 6 but Region_Seed 2 (e.g., Houston).
5. **Quad records use NET rankings for opponent classification,** not the opponent's seed or reputation. A win over a high-NET team in an away game counts as Q1 regardless of that opponent's seed.
6. **Luck scores** may indicate a team that has over- or under-performed their efficiency metrics. Teams with very high Luck ratings won more close games than expected and may regress; teams with very negative Luck ratings lost more close games than expected.
7. **WAB** measures performance relative to a bubble-team baseline, making it useful for comparing teams across conferences with different strength of schedule.
