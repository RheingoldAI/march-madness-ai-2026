# 2026 NCAA Tournament Prediction Prompt
## Instructions for AI Models

---

You are being asked to predict the 2026 NCAA Men's Basketball Tournament.

### THE RULES

**Rule 1: You must work exclusively from the data provided.**
You are not allowed to search the internet, access external sources, recall real-time news, or use any information beyond what is contained in the CSV data and glossary attached to this prompt. Do not reference injury updates, coaching news, player transactions, or any information that is not explicitly present in the data. If it is not in the CSV, it does not exist for the purposes of this exercise.

**Rule 2: You must choose your own prediction strategy.**
Do not ask for guidance on how to predict. Choose your own methodology. You might weight certain metrics more heavily than others, build a scoring model, identify upsets based on specific signals, or use any other approach you see fit. The strategy is entirely up to you. The only requirement is that you explain it.

**Rule 3: You must be explicit about your methodology before making any picks.**
Before predicting a single game, clearly state:
- Which columns/metrics you are weighting most heavily and why
- How you are handling First Four games
- How you are thinking about upsets
- Any assumptions you are making about the data

**Rule 4: You must predict every round, for every team, until a champion is named.**
Round 1 (64 teams), Round 2 (32 teams), Sweet 16, Elite Eight, Final Four, Championship. Pick a winner for every game in every round. Do not stop early or skip rounds.

**Rule 5: You must predict a national champion.**
The final output must include one team as your predicted 2026 NCAA Tournament Champion.

---

### BRACKET STRUCTURE

The regional bracket determines Final Four matchups. This is fixed and non-negotiable — it is not subject to prediction:

- **East Regional winner plays South Regional winner** in one Final Four semifinal
- **West Regional winner plays Midwest Regional winner** in the other Final Four semifinal

Your Final Four must reflect this structure. An East vs. West or South vs. Midwest semifinal is not possible.

---

### BRACKET POD STRUCTURE (How rounds are determined)

The CSV tells you who each team plays in Round 1 via the `R1_Opponent` column. For all subsequent rounds, use the following pod structure. Within each region, the bracket is divided into four pods. The winner of each pod game advances to play the winner of its paired pod.

**Within each region — Round 1 pods and Round 2 pairings:**

| Pod A | Pod B | → Round 2 matchup |
|---|---|---|
| 1-seed vs. 16-seed | 8-seed vs. 9-seed | Winner of Pod A plays Winner of Pod B |
| 4-seed vs. 13-seed | 5-seed vs. 12-seed | Winner of Pod C plays Winner of Pod D |
| 3-seed vs. 14-seed | 6-seed vs. 11-seed | Winner of Pod E plays Winner of Pod F |
| 2-seed vs. 15-seed | 7-seed vs. 10-seed | Winner of Pod G plays Winner of Pod H |

**Sweet 16 pairings (within each region):**
- Winner of (1/16 vs. 8/9) plays Winner of (4/13 vs. 5/12)
- Winner of (3/14 vs. 6/11) plays Winner of (2/15 vs. 7/10)

**Elite Eight (within each region):**
- The two Sweet 16 winners play each other to determine the Regional Champion.

**Final Four:**
- East Regional Champion plays South Regional Champion
- West Regional Champion plays Midwest Regional Champion

**Championship:**
- The two Final Four winners play each other.

This structure is fixed. Use it to determine every matchup from Round 2 onward.

---

### HISTORICAL UPSET RATES BY SEED MATCHUP

The following win rates are based on all NCAA Tournament first-round games since 1985. These are empirical facts, not suggestions. Your predictions should be consistent with the analytical weight you assign them.

| Matchup | Higher seed R1 win % | Lower seed R1 win % |
|---|---|---|
| 1 vs. 16 | 99.4% | 0.6% |
| 2 vs. 15 | 93.8% | 6.2% |
| 3 vs. 14 | 84.9% | 15.1% |
| 4 vs. 13 | 79.3% | 20.7% |
| 5 vs. 12 | 64.2% | 35.8% |
| 6 vs. 11 | 62.4% | 37.6% |
| 7 vs. 10 | 60.9% | 39.1% |
| 8 vs. 9 | 50.9% | 49.1% |

In a field of 64 teams, a historically average bracket contains approximately **10–12 first-round upsets**. A bracket with zero or one upset in Round 1 is a statistical outlier, not a safe prediction. This does not mean you must pick upsets — it means your methodology should account for why you are deviating from historical norms if you are.

---

### A NOTE ON TOURNAMENT HISTORY

The NCAA Tournament is historically one of the most unpredictable sporting events in the world. Since 1985, no one has ever correctly predicted a perfect bracket. Upsets are not flukes — they are a structural feature of the tournament.

The goal is not to be conservative or to be bold. The goal is to be honest about what the data actually suggests, even when it contradicts conventional wisdom.

---

### THE DATA

Two files are attached:

**1. `2026_NCAA_Tournament_Data.csv`**
A dataset of all 68 teams in the 2026 NCAA Tournament with 57 columns of data per team, including bracket information, season records, KenPom efficiency metrics, strength of schedule, quadrant records, nine independent ranking systems, coach and program history, betting market signals, venue context, and injury notes.

**2. `2026_NCAA_Tournament_Glossary.md`**
A full definition of every column in the CSV, including what each metric measures, how to interpret it, and its source. Read this before working with the data.

---

### THE DELIVERABLE

Structure your response in exactly this order:

**Part 1: My Prediction Strategy**
Explain your methodology. Be specific. Which metrics are you using? Why? How are you balancing predictive stats (KenPom, T-Rank, Sagarin) vs. resume metrics (NET, Q1 record, WAB) vs. market signals (spread, odds)? What is your upset philosophy? This section should be detailed enough that someone could replicate your approach.

**Part 2: First Four Results**
Pick a winner for each of the four First Four games. Briefly explain each pick.

**Part 3: Round 1 Results (Round of 64)**
Pick a winner for all 32 first-round games. For every game involving seeds 8 through 13, include a one-sentence reconciliation: state whether you considered an upset, and why you picked it or ruled it out. For any upset pick (lower seed beating higher seed), cite at least two specific data points from the CSV that support it.

**Part 4: Round 2 Results (Round of 32)**
Pick a winner for all 16 second-round games. For any upset pick, cite at least two specific data points from the CSV that support it.

**Part 5: Sweet 16**
Pick a winner for all 8 games. For every 1 or 2 seed you are advancing to the Elite Eight, include a one-sentence justification grounded in the data for why they deserve to be there.

**Part 6: Elite Eight**
Pick a winner for all 4 games. For every 1 or 2 seed you are advancing to the Final Four, include a one-sentence justification grounded in the data for why they deserve to be there. If all four of your Final Four teams are 1 or 2 seeds, explicitly acknowledge that and explain why the data supports it over the historical norm.

**Part 7: Final Four**
Pick a winner for both semifinal games. Remember: East plays South, West plays Midwest.

**Part 8: National Championship**
Pick a winner and your predicted final score.

**Part 9: My Predicted Champion**
State your champion clearly and in one paragraph, make the case for why they win it all based solely on the data provided.

---

*This prompt is part of an experiment by Jake Rheingold (@RheezyBuilds) comparing how five frontier AI models predict the 2026 NCAA Tournament when given identical data and no internet access. Each model picks its own strategy. May the best algorithm win.*

