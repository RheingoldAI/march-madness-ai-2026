# 2026 NCAA Tournament Prediction

## Part 1: My Prediction Strategy

I’m weighting this bracket in four layers. First is predictive strength: `AdjEM` is the anchor, with `AdjO`, `AdjD`, `KenPom_Rank`, `TRank`, `Sagarin_Rank`, and `BPI_Rank` carrying the most weight because they are the cleanest indicators of how good a team actually is independent of resume noise. Second is resume quality: `NET_Rank`, `Q1_Record`, `Q2_Record`, `SOR_Rank`, `WAB_Rank`, and `SOS_Rank` matter because they tell me whether a team has proven that quality against tournament-level competition. Third is market and tournament context: `Championship_Odds_DK`, `R1_Spread`, `Neutral_Record`, `Road_Record`, `Last_10`, `Distance_to_R1_Site_Miles`, and `Key_Injury_Notes` help me separate close calls. Fourth is March-specific stability: `Coach_Tourney_Wins` and `Historical_Tourney_Win_Pct` are tie-breakers, not drivers.

My basic rule is: if the higher seed clearly wins both the predictive profile and resume profile, I stay chalk. If the lower seed is close in predictive metrics and has at least two supporting context signals, I’ll take the upset. That leads me to a bracket that is still fairly top-heavy because Duke, Arizona, Michigan, and Florida all rate like true title teams in this dataset, but I still took several Round 1 lower-seed wins where the numbers were genuinely close or favored the underdog.

For the First Four, I pick those games first, then apply a small fatigue/travel penalty to the play-in winner in the Round of 64, per the glossary note. My upset philosophy is concentrated mostly in the `8/9`, `7/10`, `6/11`, and one `5/12`-adjacent zone, because that is where the data shows the smallest true quality gaps. My main assumptions are that blank injury notes are neutral rather than "fully healthy," that all rankings are equally current as of Selection Sunday, and that bracket paths follow the pod structure exactly as described in the prompt.

## Part 2: First Four Results

- `NC State over Texas` because NC State is better in `NET_Rank` (36 vs 42), `KPI_Rank` (22 vs 48), and `WAB_Rank` (30 vs 40), with a major edge in `Coach_Tourney_Wins` (22 vs 5).
- `SMU over Miami OH` because SMU’s predictive profile is much stronger: `KenPom_Rank` 42 vs 93, `NET_Rank` 37 vs 64, and `SOS_Rank` 51 vs 269.
- `UMBC over Howard` because UMBC is slightly better almost everywhere, including `AdjEM` (-1.67 vs -3.19), `NET_Rank` (162 vs 175), and `Last_10` (10-0 vs 9-1).
- `Lehigh over Prairie View A&M` because Lehigh has the better `KenPom_Rank` (284 vs 288), `NET_Rank` (208 vs 218), and a small coaching-history edge.

## Part 3: Round 1 Results (Round of 64)

### East

- `Duke over Siena`
- `Ohio State over TCU` because I considered the 9-over-8, but Ohio State has the better `AdjEM` (22.24 vs 17.59), `NET_Rank` (30 vs 38), and a much shorter trip to site (394 vs 1243 miles).
- `Kansas over Cal Baptist` because I considered the 13-over-4 only briefly; Kansas has a massive edge in `SOS_Rank` (12 vs 204), `Coach_Tourney_Wins` (57 vs 0), and every major power rating.
- `St. John's over Northern Iowa` because I considered the 12-over-5, but St. John's owns a huge advantage in `ELO_Rank` (5 vs 91), `NET_Rank` (20 vs 71), and plays just 97 miles from site.
- `Michigan State over North Dakota State`
- `Louisville over South Florida` because I considered the 11-over-6, but Louisville is better in `KenPom_Rank` (19 vs 47), `NET_Rank` (15 vs 49), and `BPI_Rank` (10 vs 65).
- `UCF over UCLA` as an upset because UCF is materially better in `KPI_Rank` (27 vs 64), `SOR_Rank` (33 vs 45), and `WAB_Rank` (33 vs 46), while also being much closer to the site (212 vs 1163 miles).
- `UConn over Furman`

### West

- `Arizona over LIU`
- `Utah State over Villanova` as an upset because Utah State is better in `NET_Rank` (27 vs 35), `TRank` (24 vs 29), and `BPI_Rank` (27 vs 31), plus it has a huge site-distance edge (941 vs 2698 miles).
- `Arkansas over Hawaii` because I considered the 13-over-4 only in theory; Arkansas has the superior `AdjEM` (26.05 vs 5.97), `AdjO` (127.76 vs 107.12), and `NET_Rank` (16 vs 105).
- `Wisconsin over High Point` because I considered the 12-over-5, but Wisconsin’s edge in `KenPom_Rank` (22 vs 92), `Q1_Record` (7-5 vs 0-0), and `Sagarin_Rank` (21 vs 91) is too large.
- `Gonzaga over Kennesaw State`
- `BYU over NC State` because I considered the 11-over-6, but BYU is better in `KenPom_Rank` (23 vs 34), `NET_Rank` (23 vs 36), and `WAB_Rank` (21 vs 30).
- `Purdue over Queens`
- `Miami FL over Missouri` because I considered the 10-over-7, but Miami is clearly better in `AdjEM` (20.68 vs 15.39), `NET_Rank` (32 vs 58), and `Q1_Record` (5-5 vs 2-7).

### Midwest

- `Michigan over UMBC`
- `Saint Louis over Georgia` as an upset because Saint Louis is better in `NET_Rank` (29 vs 33), `ELO_Rank` (24 vs 52), and `TRank` (22 vs 45), and it is much closer to the site (447 vs 1643 miles).
- `Alabama over Hofstra` because I considered the 13-over-4 only lightly; Alabama has a massive edge in `AdjEM` (25.72 vs 9.49), `SOS_Rank` (2 vs 173), and `AdjO` (129.03 vs 114.68).
- `Texas Tech over Akron` because I considered the 12-over-5, but even with the `JT Toppin` injury note, Texas Tech still leads decisively in `KenPom_Rank` (20 vs 64), `NET_Rank` (18 vs 54), and `TRank` (13 vs 71).
- `Virginia over Wright State`
- `Tennessee over SMU` because I considered the 11-over-6, but Tennessee is better in `KenPom_Rank` (16 vs 42), `NET_Rank` (19 vs 37), and `Sagarin_Rank` (17 vs 47).
- `Santa Clara over Kentucky` as an upset because Santa Clara has the better `AdjO` (123.62 vs 120.53), much better `Last_10` (7-3 vs 4-6), and four more wins overall (25 vs 21) in a game lined only `+2.5`.
- `Iowa State over Tennessee State`

### South

- `Florida over Lehigh`
- `Iowa over Clemson` as an upset because Iowa is better in `KenPom_Rank` (25 vs 36), `AdjEM` (22.44 vs 19.24), and `NET_Rank` (26 vs 34).
- `Nebraska over Troy` because I considered the 13-over-4, but Nebraska is much better in `KenPom_Rank` (14 vs 143), `NET_Rank` (13 vs 125), and `AdjD_Rank` (7 vs 166).
- `Vanderbilt over McNeese` because I considered the 12-over-5, but Vanderbilt’s power profile is overwhelming: `KenPom_Rank` 12 vs 68, `NET_Rank` 14 vs 56, and `Q1_Record` 9-5 vs 0-1.
- `Illinois over Penn` because I considered the 14-over-3 only briefly; Illinois has huge edges in `AdjO` (131.22 vs 107.42), `KenPom_Rank` (7 vs 150), and `NET_Rank` (8 vs 122).
- `VCU over North Carolina` as an upset because VCU enters `9-1` in `Last_10` versus UNC’s `6-4`, UNC has `Caleb Wilson (hand, out for season)`, and the spread is only `North Carolina -2.5`.
- `Houston over Idaho`
- `Saint Mary's over Texas A&M` because I considered the 10-over-7, but Saint Mary's is better in `KenPom_Rank` (24 vs 39), `NET_Rank` (22 vs 43), and `Last_10` (8-2 vs 4-6).

## Part 4: Round 2 Results (Round of 32)

- `Duke over Ohio State`
- `Kansas over St. John's`
- `Michigan State over Louisville`
- `UConn over UCF`
- `Arizona over Utah State`
- `Arkansas over Wisconsin`
- `Gonzaga over BYU`
- `Purdue over Miami FL`
- `Michigan over Saint Louis`
- `Alabama over Texas Tech`
- `Virginia over Tennessee`
- `Iowa State over Santa Clara`
- `Florida over Iowa`
- `Vanderbilt over Nebraska` as an upset because Vanderbilt has the better `KenPom_Rank` (12 vs 14), much stronger `AdjO` (126.87 vs 118.55), and shorter title odds (`+5000` vs `+10000`).
- `Illinois over VCU`
- `Houston over Saint Mary's`

## Part 5: Sweet 16

- `Duke over Kansas`
- `UConn over Michigan State` because UConn deserves the Elite Eight as a 2-seed with `KenPom_Rank` 11, `NET_Rank` 10, and a strong `7-2` `Q1_Record`.
- `Arizona over Arkansas` because Arizona deserves the Elite Eight as a 1-seed with `KenPom_Rank` 2, `AdjEM` 37.66, and `15-2` in `Q1_Record`.
- `Purdue over Gonzaga` because Purdue deserves the Elite Eight as a 2-seed with the nation’s No. 1 `AdjO`, a top-10 `NET_Rank`, and `Championship_Odds_DK` of `+3500`.
- `Michigan over Alabama` because Michigan deserves the Elite Eight as a 1-seed with `TRank` 1, `SOR_Rank` 1, and `14-2` in `Q1_Record`.
- `Iowa State over Virginia` because Iowa State deserves the Elite Eight as a 2-seed with `KenPom_Rank` 6, `NET_Rank` 7, and `BPI_Rank` 6.
- `Florida over Vanderbilt` because Florida deserves the Elite Eight as a 1-seed with `KenPom_Rank` 4, `NET_Rank` 4, and `SOS_Rank` 5.
- `Houston over Illinois` because Houston deserves the Elite Eight as a 2-seed with `Sagarin_Rank` 4, `AdjD_Rank` 5, and `Coach_Tourney_Wins` 31.

## Part 6: Elite Eight

- `Duke over UConn` because Duke deserves the Final Four as a 1-seed with the best `KenPom_Rank`, best `NET_Rank`, best `AdjO`, and `15-2` in `Q1_Record`.
- `Arizona over Purdue` because Arizona deserves the Final Four as a 1-seed with `Sagarin_Rank` 1, `KenPom_Rank` 2, and `Championship_Odds_DK` of `+425`.
- `Michigan over Iowa State` because Michigan deserves the Final Four as a 1-seed with `ELO_Rank` 1, `KPI_Rank` 1, `SOR_Rank` 1, and a perfect `11-0` road record.
- `Florida over Houston` because Florida deserves the Final Four as a 1-seed with `KenPom_Rank` 4, `NET_Rank` 4, and top-7 marks in `BPI_Rank`, `TRank`, and `Sagarin_Rank`.

All four of my Final Four teams are 1-seeds, which is chalkier than the historical norm, but the data supports it because all four are top-4 teams nationally in both overall seeding and title-market pricing, and none has a glaring predictive weakness relative to its region.

## Part 7: Final Four

- `Duke over Florida`
- `Michigan over Arizona`

## Part 8: National Championship

- `Michigan over Duke, 74-72`

## Part 9: My Predicted Champion

`Michigan` is my 2026 national champion because it has the cleanest all-around profile in the dataset: `KenPom_Rank` 3, `NET_Rank` 2, `ELO_Rank` 1, `KPI_Rank` 1, `SOR_Rank` 1, `WAB_Rank` 1, `TRank` 1, `Sagarin_Rank` 3, a `14-2` `Q1_Record`, an `11-0` road record, and the shortest `Championship_Odds_DK` at `+325`. Duke is a totally defensible pick, but Michigan’s combination of elite predictive strength, best-in-field resume metrics, and stronger schedule gives it the most complete championship case in the data provided.
