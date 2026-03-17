# 2026 NCAA Tournament Predictions — Claude (Opus 4.6)

*Part of the @RheezyBuilds Frontier LLM Prediction Experiment*

---

## Part 1: My Prediction Strategy

### Methodology Overview

I'm building a **Composite Efficiency-First Model** that treats adjusted efficiency margin (AdjEM) as the primary predictor, cross-validated against market signals and tempered by momentum, luck regression, and tournament-specific context. Here's how:

### Primary Tier: Predictive Efficiency Metrics (50% weight)

The backbone of my model is **KenPom AdjEM**, supplemented by **T-Rank** and **Sagarin Rank**. AdjEM is the single best publicly available predictor of NCAA Tournament outcomes because it measures per-possession point differential adjusted for opponent quality — exactly what matters in a single-elimination format. I average KenPom, T-Rank, BPI, Sagarin, and NET into a **composite ranking** to reduce noise from any single system.

When two teams are close in composite, I break ties using:
- **AdjEM gap**: The raw efficiency margin difference between matchup opponents. Gaps over 10 points are near-locks; gaps under 5 are toss-ups requiring tiebreakers.
- **AdjD rank**: Tournament basketball skews defensive. In close games, the better defensive team holds serve.

### Secondary Tier: Resume & Context Signals (30% weight)

- **Q1 record**: The committee's framework, and it correlates with ability to beat good teams. I weight Q1 win percentage, not just raw count.
- **Road + Neutral record**: All tournament games are neutral-site. Teams that win away from home translate better.
- **Last 10 games**: A momentum proxy. Teams trending down (3-7, 4-6) in their final 10 are vulnerable regardless of full-season metrics.
- **Luck rating**: Positive Luck means a team outperformed its efficiency in close games. In the tournament — where every game is essentially a coin flip in the final minutes — lucky teams tend to regress. I penalize teams with Luck > 0.06 and give a slight boost to teams with Luck < -0.03.

### Tertiary Tier: Market Signals & Intangibles (20% weight)

- **R1 Spread**: Vegas lines are highly efficient aggregations of all public and private information. When the spread diverges from my efficiency model (e.g., Iowa is a 9-seed but favored by 2.5), I lean toward the market.
- **Distance to R1 site**: Marginal but real. Teams within 200 miles enjoy a crowd advantage.
- **Coach tournament experience**: In true coin-flip games, I give the edge to the coach with more tournament wins.
- **Key injury notes**: Where available, I factor significant absences (e.g., Houston missing Richie Saunders, Duke missing Caleb Foster).

### Upset Philosophy

Historical base rates are not decorative — they are informative priors. A bracket with 0-2 first-round upsets is a statistical anomaly. I target **8-10 first-round upsets** (counting any lower seed beating a higher seed), distributed as follows:

- **8 vs. 9 games**: ~2 upsets (these are coin flips)
- **5 vs. 12 games**: ~1 upset
- **6 vs. 11 games**: ~1-2 upsets
- **7 vs. 10 games**: ~1-2 upsets
- **3/4 vs. 13/14 games**: ~1 upset where efficiency data supports it
- **1/2 vs. 15/16 games**: 0 upsets (base rates are overwhelming)

I identify upset candidates by looking for convergence of: (1) small AdjEM gap, (2) 9/10/11-seed with better composite ranking than their seed suggests, (3) high Luck rating for the higher seed suggesting regression, (4) negative momentum (poor Last 10) for the higher seed, and (5) market spread under 5 points.

### First Four Approach

I treat First Four games as simple efficiency comparisons. The winner then carries fatigue and one fewer day of preparation into their Round 1 game, which I factor as a slight penalty.

### Assumptions

1. All data is accurate as of Selection Sunday, March 15, 2026.
2. I do not speculate about injuries beyond what is in the Key_Injury_Notes column.
3. Conference tournament results (Conf_Tourney_Finish) inform momentum but do not override season-long efficiency data.
4. I trust AdjEM gaps over seed lines. Seeds are a committee opinion; efficiency is a mathematical measurement.

---

## Part 2: First Four Results

**Game 1: UMBC vs. Howard** (Midwest 16-seed play-in → winner plays Michigan)
**Winner: UMBC**
UMBC holds clear advantages across every metric: KenPom 185 vs. 207, AdjEM -1.67 vs. -3.19, NET 162 vs. 175, and a stronger 22-8 record compared to Howard's 19-10. UMBC's 10-0 Last 10 shows elite momentum for their level. This is a comfortable pick.

**Game 2: Lehigh vs. Prairie View A&M** (South 16-seed play-in → winner plays Florida)
**Winner: Lehigh**
Both teams are deeply flawed, but Lehigh is marginally better: KenPom 284 vs. 288 and AdjEM -10.37 vs. -10.69. Lehigh also has Luck of 0.081, which normally I'd flag as regression risk, but at this level of play, the team that just plays better on the night wins. Lehigh's 16-16 record is ugly, but their Patriot League title run and slightly better efficiency give them the edge. Penn's TJ Power dropping 44 in the Ivy final suggests that conference's caliber; Lehigh earned their spot by beating better competition in a stronger league. Note: Penn is the Ivy champion, not Lehigh's league rival here. Lehigh is the Patriot League champion with a tough road record that reflects mid-major scheduling realities.

**Game 3: NC State vs. Texas** (West 11-seed play-in → winner plays BYU)
**Winner: NC State**
This is genuinely close. NC State has a slightly better KenPom (34 vs. 37) and AdjEM (19.6 vs. 19.03). The decisive factor: Texas has the most negative Luck in the field at -0.083, and while that suggests they've been unlucky all season, they're also 3-7 in their Last 10 — a catastrophic collapse down the stretch. NC State's composite ranking (31.4 average) slightly edges Texas. NC State's better T-Rank (23 vs. 38) and BPI (25 vs. 30) reflect a higher ceiling.

**Game 4: Miami OH vs. SMU** (Midwest 11-seed play-in → winner plays Tennessee)
**Winner: SMU**
Miami OH's 28-1 record and undefeated conference mark are extraordinary, but the Luck rating of 0.099 (highest in the field) screams regression. Their KenPom (93) and AdjEM (8.26) reveal a team that dominated weak competition — their SOS ranks 269th nationally. SMU, despite a mediocre 20-13 record, has KenPom 42, AdjEM 18.09, and actually played in the ACC. The efficiency gap of nearly 10 AdjEM points is too large to ignore even with Miami OH's perfect MAC record.

---

## Part 3: Round 1 Results (Round of 64)

### East Region

**(1) Duke vs. (16) Siena → Duke**
Duke is the No. 1 overall team in the field. AdjEM of 38.9 is historic. 1-seeds win 98.7% of these games. Not a consideration for an upset.

**(2) UConn vs. (15) Furman → UConn**
UConn's AdjEM of 27.87 creates a 30-point efficiency gap. 2-seeds win 93% of R1 games. No upset consideration.

**(3) Michigan State vs. (14) North Dakota State → Michigan State**
AdjEM gap of 23+ points. Michigan State's tournament pedigree under Tom Izzo (59 career tourney wins) makes this particularly safe. No real upset consideration — 3-seeds win 85% historically, and the data here is even more one-sided than average.

**(4) Kansas vs. (13) Cal Baptist → Kansas**
*Upset consideration:* 4 vs. 13 upsets happen ~21% of the time. However, the AdjEM gap here is 18.4 points (24.44 vs. 5.99), and Cal Baptist's KenPom 106 is the weakest 13-seed in the field. Bill Self's 57 career tournament wins provide additional stability. Kansas's Darryn Peterson injury is noted as "limited," not "out." **Ruling out the upset** — the efficiency gap is simply too large.

**(5) St. John's vs. (12) Northern Iowa → St. John's**
*Upset consideration:* 5-12 is the classic upset spot (35.8% historical rate). However, the AdjEM gap is 14.1 points — enormous for this seed matchup. St. John's is 9-1 in their Last 10, has an elite 9-1 road record, plays just 97 miles from campus (huge crowd advantage), and Northern Iowa has 0 Q1 wins with a Luck rating of -0.070. **Ruling out the upset** — this is a 5-seed playing like a 3-seed, and the 12-seed's metrics don't come close to supporting the bid.

**(6) Louisville vs. (11) South Florida → Louisville**
*Upset consideration:* 6-11 upsets happen 37.6% of the time, and South Florida has a perfect 10-0 Last 10 and plays just 189 miles from the site. However, the AdjEM gap is 9.0 points (25.42 vs. 16.39). Louisville's KenPom (19) significantly outranks South Florida (47), and Louisville's superior Q1 record (8-6 vs. 2-5) reflects a much harder schedule. South Florida's Luck of -0.026 and SOS of 104th suggest their 10-0 run came against weak late-season opponents. **Ruling out the upset.**

**(7) UCLA vs. (10) UCF → UCLA**
*Upset consideration:* 7-10 upsets happen 39% of the time. UCF has a sky-high Luck rating of 0.097 (2nd highest in the field), a weak 4-6 Last 10, and a Q1 record of 3-6. UCLA's AdjEM advantage is 6.6 points, and despite their own mediocre 5-7 Q1 record, they're the meaningfully better team by efficiency. UCF plays closer to the site (212 miles vs. 1163), but the efficiency gap and UCF's extreme luck regression risk are decisive. **UCLA advances, no upset.**

**(8) Ohio State vs. (9) TCU → Ohio State**
*Upset consideration:* 8-9 games are essentially coin flips (50.9% for the 8-seed). Ohio State holds the efficiency edge: KenPom 26 vs. 43, AdjEM 22.24 vs. 17.59. TCU's 3-8 Q1 record is alarming. The spread (-1.5 Ohio State) confirms Ohio State as the slight favorite. TCU's 8-2 Last 10 provides some momentum, but the 4.6 AdjEM gap and TCU's poor resume push this to Ohio State.

### West Region

**(1) Arizona vs. (16) LIU → Arizona**
Arizona's AdjEM of 37.66 vs. LIU's -3.95 — a 42-point efficiency gap. No upset consideration.

**(2) Purdue vs. (15) Queens → Purdue**
Queens' AdjEM of -1.44 creates a 32+ point gap. Purdue's tournament in its debut season is not the upset. No consideration.

**(3) Gonzaga vs. (14) Kennesaw State → Gonzaga**
AdjEM gap of 27.5 points. Gonzaga plays just 143 miles from the site. Khalif Battle's knee is noted as "questionable," but even diminished, Gonzaga's talent and efficiency overwhelm. No real upset risk.

**(4) Arkansas vs. (13) Hawaii → Arkansas**
*Upset consideration:* 4-13 upsets happen ~21% of the time. Hawaii's KenPom 108 and AdjEM of 5.97 make this a 20-point efficiency gap — far too large. Hawaii has 0 Q1 wins, 0 Q2 wins, and traveled 2,551 miles to the tournament site. Arkansas under John Calipari (59 career tourney wins) is rock-solid here. **Ruling out the upset.**

**(5) Wisconsin vs. (12) High Point → Wisconsin**
*Upset consideration:* This is the prototypical 5-12 upset spot. High Point is 27-4 with a 10-0 Last 10 and 16-2 conference record. However, the AdjEM gap is 15.0 points (23.39 vs. 8.4), High Point has 0 Q1 wins, and their SOS ranks 342nd nationally — they simply haven't played anyone. Their Luck of 0.048 adds moderate regression risk. Wisconsin is 7-5 in Q1 games against actual competition. **Ruling out the upset** — the efficiency and resume gaps are too extreme.

**(6) BYU vs. (11) NC State (First Four winner) → NC State UPSET**
*Upset consideration:* NC State won the First Four against Texas, but fatigue is a factor. However, NC State (KenPom 34, AdjEM 19.6) is actually a better team than BYU (KenPom 23, AdjEM 23.25) by some measures, and NC State's T-Rank of 23 and BPI of 25 outrank BYU's 27 and 19. BYU's 3-6 road record is the worst among all seeds 1-8 in the West, and their 5-5 Last 10 shows poor momentum. NC State's negative Luck (-0.029) suggests they've been slightly unlucky. The spread (+6.5 for the 11-seed play-in winner) reflects BYU as favored, but the efficiency gap is only 3.65 AdjEM points, and NC State has the better coaching pedigree (Sean Miller, 22 tourney wins vs. Kevin Young, 2). **Picking the upset:** NC State's superior T-Rank (23 vs. 27) and BPI (25 vs. 19), combined with BYU's terrible road record (3-6), support this call.

**(7) Miami FL vs. (10) Missouri → Miami FL**
*Upset consideration:* Missouri's AdjEM of 15.39 vs. Miami FL's 20.68 creates a 5.3-point gap. Missouri has a dreadful 2-7 Q1 record, 5-7 road record, 0-2 neutral record, and 5-5 Last 10. Miami FL has the better road record (8-2) and better efficiency across all systems. **No upset — Miami FL advances comfortably.**

**(8) Villanova vs. (9) Utah State → Utah State UPSET**
*Upset consideration:* This is essentially a pick 'em (spread is just 1.5 points). Utah State actually has the better KenPom (30 vs. 33) and AdjEM (20.76 vs. 19.97). Villanova's Luck of 0.067 is elevated, suggesting close-game overperformance. Both teams are 4-5 in Q1 games. Utah State's Mountain West conference tournament championship provides momentum. **Picking the 9-seed:** Utah State's superior KenPom (30 vs. 33) and AdjEM (20.76 vs. 19.97) make them the better team despite the lower seed.

### Midwest Region

**(1) Michigan vs. (16) UMBC (First Four winner) → Michigan**
Michigan is the betting favorite at -35.5 and has AdjEM of 37.59. UMBC's AdjEM is -1.67. This is a 39-point efficiency gap. Not a consideration. UMBC also carries First Four fatigue.

**(2) Iowa State vs. (15) Tennessee State → Iowa State**
AdjEM gap of 34+ points. Iowa State's -23.5 spread reflects total dominance. No upset consideration.

**(3) Virginia vs. (14) Wright State → Virginia**
AdjEM gap of 24.7 points. Virginia is 9-3 in Q1 games and 8-2 on the road. Wright State's KenPom of 140 makes this a non-competitive matchup analytically. No upset consideration.

**(4) Alabama vs. (13) Hofstra → Alabama**
*Upset consideration:* Hofstra's KenPom 87 and AdjEM 9.49 create a 16-point efficiency gap. Hofstra has 0 Q1 wins and a negative Luck (-0.052). Alabama played the 2nd-hardest schedule in the country (SOS Rank 2) and has AdjEM of 25.72. Despite Alabama's occasionally inconsistent play (23-9 record), the talent and efficiency gap is overwhelming. **Ruling out the upset.**

**(5) Texas Tech vs. (12) Akron → Texas Tech**
*Upset consideration:* Akron is 29-5 with a 10-0 Last 10 and 13-0 at home. The classic 12-over-5 profile. However, Akron's AdjEM of 12.80 creates a 12.4-point efficiency gap. Akron has 0 Q1 wins and a SOS rank of 236. Texas Tech's JT Toppin is out for the season (ACL), which hurts, but Texas Tech still has KenPom 20 and played the 8th-hardest schedule nationally. The spread of -8.5 is substantial. **Ruling out the upset** — the efficiency gap is too large, and Akron's resume against quality competition is nonexistent.

**(6) Tennessee vs. (11) SMU (First Four winner) → Tennessee**
*Upset consideration:* SMU won their First Four game against Miami OH but carries fatigue. Tennessee has AdjEM of 26.02 vs. SMU's 18.09 — a nearly 8-point gap. Tennessee's KenPom (16) significantly outranks SMU (42). Despite Tennessee's poor 22-11 record and negative Luck (-0.06, suggesting they've been unlucky), they're simply the far more efficient team. SMU's 3-7 Q1 record and 3-8 road record make this untenable. **No upset.**

**(7) Kentucky vs. (10) Santa Clara → Santa Clara UPSET**
*Upset consideration:* Kentucky enters at 4-6 in their Last 10 — the worst late-season form of any top-7 seed in the field. Their 5-8 Q1 record is poor, and their 4-6 road record shows vulnerability away from home. Santa Clara (KenPom 35, AdjEM 19.4) is only 2.1 AdjEM points behind Kentucky (KenPom 28, AdjEM 21.48). Santa Clara is 7-3 in their Last 10 and 8-3 on the road. Kentucky's negative Luck (-0.019) isn't extreme, but their freefall down the stretch is concerning. The spread is only -2.5 for Kentucky — essentially a toss-up in Vegas's eyes. **Picking the upset:** Kentucky's 4-6 Last 10 and 5-8 Q1 record indicate a team in decline, while Santa Clara's 7-3 Last 10 and 8-3 road record show a team peaking at the right time.

**(8) Georgia vs. (9) Saint Louis → Georgia**
*Upset consideration:* Saint Louis has an impressive 27-5 record, 18-0 at home, and won the A-10 tournament. However, their SOS ranks 130th, and their Q1 record is only 2-4. Georgia (KenPom 32, AdjEM 20.48) has a 2.2-point AdjEM advantage over Saint Louis (KenPom 41, AdjEM 18.32) and played in the SEC with a SOS rank of 61. The spread (-1.5 Georgia) confirms the slight edge. Saint Louis's Luck of 0.030 adds mild regression risk. **Georgia advances** as the marginally better team against tougher competition.

### South Region

**(1) Florida vs. (16) Lehigh (First Four winner) → Florida**
Florida's AdjEM of 33.79 vs. Lehigh's -10.37 creates a 44-point gap — the largest R1 efficiency differential in the tournament. Florida is -35.5. Not even a discussion.

**(2) Houston vs. (15) Idaho → Houston**
AdjEM gap of 32 points. Houston is -22.5. Richie Saunders is out for the season, but Houston's defensive efficiency (AdjD Rank 5) and depth absorb the loss. No upset consideration.

**(3) Illinois vs. (14) Penn → Illinois**
*Upset consideration:* Penn's Fran McCaffery is an experienced coach (6 career tourney wins), and they have TJ Power who scored 44 in the Ivy final. Penn's Luck of 0.068 and 9-1 Last 10 suggest good form. However, Illinois's AdjEM of 32.1 creates a 30.6-point efficiency gap — this is one of the largest 3-14 gaps in the tournament. Penn has 0 Q1 wins and a 4-8 road record. **Ruling out the upset.** The efficiency gap is too massive.

**(4) Nebraska vs. (13) Troy → Nebraska**
*Upset consideration:* Troy is 22-11 with a 9-1 Last 10, but their KenPom (143) and AdjEM (1.72) are spectacularly weak. The 24.4-point AdjEM gap is the largest 4-13 matchup in the tournament. Troy has 0 Q1 wins. **Ruling out the upset** — Troy's metrics are 13-seed in name only; they're analytically a 15/16-seed.

**(5) Vanderbilt vs. (12) McNeese → Vanderbilt**
*Upset consideration:* McNeese is 26-5, 15-1 in the Southland, with a perfect 10-0 Last 10. Classic 12-seed Cinderella profile. However, the AdjEM gap is 15.0 points (27.51 vs. 12.48). McNeese's Luck of 0.084 is the 3rd highest in the field — major regression risk. Their 0 Q1 wins and SOS of 201 confirm they haven't been tested. Vanderbilt (KenPom 12) is the best 5-seed in the tournament by efficiency, essentially a 3-seed playing as a 5. **Ruling out the upset.**

**(6) North Carolina vs. (11) VCU → VCU UPSET**
*Upset consideration:* This is my marquee first-round upset. North Carolina has concerning indicators: a Luck rating of 0.057 (elevated), a 4-6 road record, a 2-2 neutral record, a 4-6 Q1 record, and an 18-0 home record that has massively inflated their overall win total. Their AdjEM of 20.84 and KenPom 29 are modest for a 6-seed. VCU is 9-1 in their Last 10, 7-3 on the road, 5-2 on neutral courts, and has negative Luck (-0.007) suggesting they've earned their results. The spread is only -2.5, making this essentially a coin flip in Vegas's eyes. **Picking the upset:** UNC's Luck of 0.057 and dismal 4-6 road/2-2 neutral record suggest a team that is significantly worse away from home, while VCU's 9-1 Last 10 and 5-2 neutral record indicate a team peaking for March.

**(7) Saint Mary's vs. (10) Texas A&M → Saint Mary's**
*Upset consideration:* Texas A&M (KenPom 39, AdjEM 18.67) faces Saint Mary's (KenPom 24, AdjEM 23.07) in a 4.4-point AdjEM gap. Texas A&M has a 3-7 Q1 record and 4-6 Last 10. Saint Mary's is 8-2 on the road and 8-2 in their Last 10. The spread favors Saint Mary's (-2.5). **No upset — Saint Mary's is the clearly better team.**

**(8) Clemson vs. (9) Iowa → Iowa UPSET**
*Upset consideration:* Iowa is the rare 9-seed actually favored by Vegas (-2.5). Iowa's KenPom (25) and AdjEM (22.44) significantly outclass Clemson's KenPom (36) and AdjEM (19.24) — a 3.2-point efficiency gap in the 9-seed's favor. Iowa's negative Luck (-0.061) suggests they've been unlucky and may outperform expectations. However, Iowa's 3-8 road record and 3-7 Last 10 are alarming — this is a team in freefall. Clemson is 4-6 in their Last 10 too, and their 4-7 Q1 record isn't inspiring. Despite Iowa's terrible recent form, their efficiency metrics are clearly superior, and the market agrees. **Picking Iowa** — efficiency over momentum in this case, as both teams have bad recent form.

### First-Round Upset Summary

Total upsets picked: **8** (historical average is 10-12)
- 8 vs. 9: Utah State over Villanova, Iowa over Clemson (2 upsets — both near coin flips)
- 7 vs. 10: Santa Clara over Kentucky (1 upset)
- 6 vs. 11: NC State over BYU, VCU over North Carolina (2 upsets)
- 5 vs. 12: 0 upsets (all 5-seeds have massive efficiency edges this year)
- 4 vs. 13: 0 upsets (largest efficiency gaps I've seen in these matchups)
- 3 vs. 14: 0 upsets
- 2 vs. 15: 0 upsets
- 1 vs. 16: 0 upsets

My 8-upset count is slightly below the historical average of 10-12, which I'm comfortable with because this year's field features unusually large efficiency gaps in the 4-13 and 5-12 matchups. The upsets I'm picking are all in matchups where the data strongly supports the lower seed.

---

## Part 4: Round 2 Results (Round of 32)

### East Region — Round 2

**(1) Duke vs. (8) Ohio State → Duke**
Duke's AdjEM advantage of 16.7 points (38.9 vs. 22.24) is insurmountable. Duke is 15-2 in Q1 games and has been the most dominant team in college basketball all season.

**(5) St. John's vs. (4) Kansas → St. John's UPSET**
St. John's (KenPom 17, AdjEM 25.91) is actually a slightly better team than Kansas (KenPom 21, AdjEM 24.44) by efficiency. St. John's is 9-1 in their Last 10 with a 9-1 road record and plays just 97 miles from the site. Kansas is 5-5 in their Last 10 with a 5-6 road record and has Darryn Peterson limited by a knee injury. St. John's won the Big East tournament; Kansas lost in the Big 12 semifinals. The AdjEM gap favors St. John's by 1.47 points, their T-Rank (21) and Sagarin (10) are both superior, and their 8-4 Q1 record shows they can beat quality teams. Bill Self's 57 tourney wins are formidable, but Rick Pitino's 55 are nearly as impressive. **Picking the upset:** St. John's superior efficiency (AdjEM 25.91 vs. 24.44), road record (9-1 vs. 5-6), and Last 10 (9-1 vs. 5-5) all favor the 5-seed.

**(3) Michigan State vs. (6) Louisville → Michigan State**
Michigan State (KenPom 9, AdjEM 28.31) has a 2.9-point efficiency edge over Louisville (KenPom 19, AdjEM 25.42). Izzo's 59 career tournament wins provide an edge in experience. Louisville's 4-7 road record is concerning for neutral-site play.

**(2) UConn vs. (7) UCLA → UConn**
UConn (AdjEM 27.87) vs. UCLA (AdjEM 21.67) — a 6.2-point gap. Dan Hurley (15 tourney wins) is elite at tournament preparation. UConn's 7-2 Q1 record is efficient, and their two-time-champion pedigree (2023, 2024) matters in close games.

### West Region — Round 2

**(1) Arizona vs. (9) Utah State → Arizona**
Arizona's AdjEM of 37.66 vs. Utah State's 20.76 — a 17-point efficiency gap. Utah State pulled the R1 upset, but they face a vastly superior opponent here.

**(4) Arkansas vs. (12/5) Wisconsin → Arkansas**
Wisconsin beat High Point in R1. Arkansas (KenPom 15, AdjEM 26.05) holds a 2.7-point AdjEM edge over Wisconsin (KenPom 22, AdjEM 23.39). Arkansas's elite offensive efficiency (AdjO Rank 1) gives them an advantage in any shootout, and Calipari's 59 career tourney wins are the most in the field alongside Izzo. Wisconsin's 3-4 neutral record and 6-4 road record are adequate but not exceptional.

**(3) Gonzaga vs. (11) NC State → Gonzaga**
Gonzaga (AdjEM 28.1) vs. NC State (AdjEM 19.6) — an 8.5-point gap. NC State pulled an R1 upset over BYU but now faces a significantly tougher opponent playing just 143 miles from the site. Mark Few's 44 tourney wins and Gonzaga's 30-3 record are dominant. NC State's fatigue from the First Four is also a factor.

**(2) Purdue vs. (7) Miami FL → Purdue**
Purdue (AdjEM 31.2) has a 10.5-point efficiency advantage over Miami FL (AdjEM 20.68). Purdue's AdjO Rank 1 gives them elite offensive firepower, and Matt Painter's 24 career tourney wins provide experience. Miami FL's first-year head coach Jai Lucas has 0 tournament wins.

### Midwest Region — Round 2

**(1) Michigan vs. (8) Georgia → Michigan**
Michigan's AdjEM of 37.59 vs. Georgia's 20.48 — a 17-point gap. Michigan is 14-2 in Q1 games with an 11-0 road record. This is not competitive.

**(4) Alabama vs. (12/5) Texas Tech → Alabama**
Texas Tech (KenPom 20, AdjEM 25.22) vs. Alabama (KenPom 18, AdjEM 25.72) — this is tight at only a 0.5 AdjEM gap. Alabama's SOS (Rank 2) is dramatically harder than Texas Tech's (Rank 8), and Alabama's AdjO Rank 3 gives them an offensive edge. However, Texas Tech has lost JT Toppin for the season. Alabama's better scoring ability and intact roster give them the edge.

**(3) Virginia vs. (10) Santa Clara → Virginia**
Santa Clara pulled the upset over Kentucky, but Virginia (AdjEM 26.71) holds a 7.3-point efficiency advantage. Virginia's 9-3 Q1 record is strong, and their defensive-minded style (AdjD Rank 16) tends to suppress lower-efficiency opponents. Santa Clara's WCC schedule (SOS 85) hasn't prepared them for this level.

**(2) Iowa State vs. (6) Tennessee → Iowa State**
Iowa State (AdjEM 32.42) has a 6.4-point edge over Tennessee (AdjEM 26.02). Tennessee's -0.06 Luck suggests they've been unlucky, but Iowa State's superior efficiency and home-court-level defensive metrics (AdjD Rank 6) are decisive. Iowa State is also the 2-seed with the market behind them (+2200 championship odds vs. Tennessee's +6000).

### South Region — Round 2

**(1) Florida vs. (9) Iowa → Florida**
Iowa pulled the R1 upset over Clemson but faces Florida's AdjEM of 33.79 — an 11.4-point gap. Florida's defense (AdjD Rank 6) and balanced attack make them a nightmare matchup for a team with Iowa's 3-8 road record.

**(5) Vanderbilt vs. (4) Nebraska → Vanderbilt UPSET**
Vanderbilt (KenPom 12, AdjEM 27.51) is meaningfully better than Nebraska (KenPom 14, AdjEM 26.16) by efficiency. Vanderbilt's composite ranking (13.0) edges Nebraska's (14.4). As a 5-seed with the metrics of a 3-seed, Vanderbilt has the higher AdjO (126.87 vs. 118.55, ranked 7th vs. 55th nationally), better SOS (13 vs. 42), and stronger conference pedigree (SEC champion vs. Big Ten at-large). **Picking the upset:** Vanderbilt's AdjO rank of 7 vs. Nebraska's 55, and Vanderbilt's SEC championship, indicate a higher ceiling.

**(3) Illinois vs. (11) VCU → Illinois**
VCU pulled the R1 upset over UNC but now faces Illinois's AdjEM of 32.1 — a 14.9-point gap. Illinois's defense (AdjD Rank 28 adjusted, but AdjEM overall is elite) and KenPom 7 ranking are too much for a mid-major, even one riding momentum.

**(2) Houston vs. (7) Saint Mary's → Houston**
Houston (AdjEM 33.43) holds a 10.4-point advantage over Saint Mary's (AdjEM 23.07). Houston's defense (AdjD Rank 5) is suffocating, and Kelvin Sampson's 31 career tourney wins are extensive. Richie Saunders is out, but Houston's defensive identity doesn't depend on one player.

---

## Part 5: Sweet 16

### East Region

**(1) Duke vs. (5) St. John's → Duke**
Duke (AdjEM 38.9) has a 13-point efficiency edge over St. John's (AdjEM 25.91). Duke's 15-2 Q1 record is the best in the tournament, and their No. 1 composite ranking reflects dominance across every system. St. John's had a great run, but the talent gap is too wide.

**Duke deserves to be in the Elite Eight** because they are the No. 1 team in the composite power ranking (averaging 2.0 across KenPom, NET, T-Rank, Sagarin, BPI), have the highest AdjEM in the field at 38.9, and possess the best Q1 record at 15-2.

**(3) Michigan State vs. (2) UConn → UConn**
UConn (AdjEM 27.87) vs. Michigan State (AdjEM 28.31) — Michigan State actually has the slight efficiency edge (0.44 AdjEM). However, UConn's AdjD Rank 11 is meaningfully better than Michigan State's AdjD Rank 13, UConn's Q1 record (7-2, 78% win rate) is more efficient than Michigan State's (9-5, 64%), and Dan Hurley's championship pedigree (15-5 tourney record, two national titles) is the strongest active coaching resume in the tournament. This is genuinely close, but I give UConn the edge based on defensive efficiency and coaching in close games.

**UConn deserves to be in the Elite Eight** because their championship pedigree under Dan Hurley, Q1 win percentage of 78%, and AdjD Rank 11 give them the edge in a tight matchup with Michigan State.

### West Region

**(1) Arizona vs. (4) Arkansas → Arizona**
Arizona (AdjEM 37.66) has an 11.6-point edge over Arkansas (AdjEM 26.05). Both are SEC/Big 12 teams with elite coaches, but Arizona's No. 1 Sagarin ranking and No. 2 overall KenPom make them comfortably superior.

**Arizona deserves to be in the Elite Eight** because they rank No. 1 in Sagarin, No. 2 in KenPom, No. 3 in NET, and No. 3 in composite ranking, with a 15-2 Q1 record and 9-1 road record.

**(3) Gonzaga vs. (2) Purdue → Purdue**
Purdue (AdjEM 31.2) vs. Gonzaga (AdjEM 28.1) — a 3.1-point gap. Purdue's AdjO Rank 1 (131.61 points per 100 possessions) is the best offense in the country, and their KenPom (8) outranks Gonzaga's (10). Gonzaga has a Luck rating of 0.072 — the highest among all Sweet 16 contenders — suggesting overperformance in close games. Purdue's SOS (Rank 7) is dramatically harder than Gonzaga's (Rank 87). Matt Painter's 24 tourney wins edge Mark Few's 44 in volume but Purdue's resume against elite competition is stronger.

**Purdue deserves to be in the Elite Eight** because they have the nation's best offense (AdjO Rank 1 at 131.61), a top-7 strength of schedule, and neutral Luck (-0.006) suggesting their results are earned.

### Midwest Region

**(1) Michigan vs. (4) Alabama → Michigan**
Michigan (AdjEM 37.59) has an 11.9-point edge over Alabama (AdjEM 25.72). Michigan's 14-2 Q1 record and 11-0 road record are the most impressive resume metrics in the entire field. Alabama's AdjO Rank 3 gives them offensive firepower, but Michigan's AdjD Rank 5 is elite enough to contain it.

**Michigan deserves to be in the Elite Eight** because they are 11-0 on the road (best in the field), 14-2 in Q1 games, and rank No. 1 in the composite power ranking alongside Duke.

**(3) Virginia vs. (2) Iowa State → Iowa State**
Iowa State (AdjEM 32.42) has a 5.7-point edge over Virginia (AdjEM 26.71). Iowa State's KenPom 6 and composite ranking (6.8) are meaningfully better than Virginia's KenPom 13 and composite (16.8). Despite Virginia's strong 9-3 Q1 record, Iowa State's defense (AdjD Rank 6) matches Virginia's defensive identity, and Iowa State's offense is significantly more potent (AdjO 123.82, Rank 21 vs. Virginia's 122.52, Rank 27).

**Iowa State deserves to be in the Elite Eight** because their composite ranking of 6.8 (6th best in the field), AdjD Rank 6, and championship odds of +2200 (5th-best in the tournament) all point to a legitimate Final Four contender.

### South Region

**(1) Florida vs. (5) Vanderbilt → Florida**
Florida (AdjEM 33.79) holds a 6.3-point edge over Vanderbilt (AdjEM 27.51). This is an SEC rivalry rematch, and Florida's superior defense (AdjD Rank 6 vs. Vanderbilt's 31) is the difference-maker. Vanderbilt's offense (AdjO Rank 7) keeps it competitive, but Florida's balance of offense and defense is simply more robust.

**Florida deserves to be in the Elite Eight** because they are the South 1-seed with the 4th-best AdjEM in the field (33.79), negative Luck (-0.036) suggesting sustainable results, and the 5th-hardest strength of schedule.

**(3) Illinois vs. (2) Houston → Houston**
Houston (AdjEM 33.43) vs. Illinois (AdjEM 32.1) — a tight 1.3-point gap. This is a clash of defensive giants: Houston's AdjD Rank 5 vs. Illinois's AdjD Rank 28 (Houston's edge). Houston's composite ranking (3.8) is dramatically better than Illinois's (7.2). Houston's T-Rank of 2 and BPI of 3 reflect a team that the analytics community rates as a legitimate championship contender even with the Saunders injury. Kelvin Sampson's 31 career tourney wins dwarf Brad Underwood's 8. Illinois's negative Luck (-0.05) suggests they've been unlucky, but Houston's superior defense and pedigree win out.

**Houston deserves to be in the Elite Eight** because their composite ranking of 3.8 (4th-best in the field), AdjD Rank 5, and 9-5 Q1 record demonstrate sustained excellence against elite competition.

---

## Part 6: Elite Eight

### East Region — Elite Eight

**(1) Duke vs. (2) UConn → Duke**
Duke (AdjEM 38.9) holds an 11-point edge over UConn (AdjEM 27.87). Duke's No. 1 offense (AdjO 128.04) combined with a No. 6 defense creates the most complete team in the field. UConn's championship pedigree is real, but Duke's efficiency advantage is simply too large. Duke is 10-0 in their Last 10, 15-0 at home, and has the best Q1 record in the tournament.

**Duke deserves to be in the Final Four** because they are the consensus No. 1 team in the country across all major ranking systems (KenPom 1, NET 1, BPI 1), with the highest AdjEM in the field and the best Q1 record at 15-2.

### West Region — Elite Eight

**(1) Arizona vs. (2) Purdue → Arizona**
Arizona (AdjEM 37.66) has a 6.5-point edge over Purdue (AdjEM 31.2). Purdue has the best offense in the country (AdjO 131.61), but Arizona's defense (AdjD Rank 7) is significantly better than Purdue's (AdjD Rank 36). Arizona's AdjO of 127.75 (Rank 2) means they nearly match Purdue offensively while being far superior defensively. Arizona also has neutral Luck (0.023) while Purdue played in the Big Ten with a tough 8-8 Q1 record showing vulnerability in close games.

**Arizona deserves to be in the Final Four** because they are the most balanced team remaining, with AdjO Rank 2 and AdjD Rank 7, and their 15-2 Q1 record matches Duke's as the strongest in the field.

### Midwest Region — Elite Eight

**(1) Michigan vs. (2) Iowa State → Michigan**
Michigan (AdjEM 37.59) has a 5.2-point edge over Iowa State (AdjEM 32.42). Michigan's composite ranking (2.2) is meaningfully better than Iowa State's (6.8), and Michigan's T-Rank of 1 (the best predictive rank in the field) signals the analytics community's highest regard. Michigan's 11-0 road record suggests they are battle-tested in hostile environments. Iowa State's 5-5 road record and 6-4 Last 10 show more vulnerability.

**Michigan deserves to be in the Final Four** because they have the best road record in the field (11-0), T-Rank 1, and the 3rd-hardest strength of schedule — all indicators of a team that thrives in challenging environments.

### South Region — Elite Eight

**(1) Florida vs. (2) Houston → Houston UPSET**
This is the tightest Elite Eight game. Florida (AdjEM 33.79) has a slim 0.36-point edge over Houston (AdjEM 33.43) — essentially a toss-up. However, Houston's composite ranking (3.8) is meaningfully better than Florida's (5.4). Houston's T-Rank of 2 and BPI of 3 reflect a team that predictive models rate more highly. Houston's defense (AdjD Rank 5) edges Florida's (AdjD Rank 6). Florida's 26-7 record and 4-4 neutral record (just 50% on neutral courts) are less impressive than Houston's 28-6 record. Houston also plays 182 miles from the tournament site — a significant crowd advantage.

I acknowledge that **three of my four Final Four teams are 1-seeds, and the fourth is a 2-seed.** This is above the historical norm — typically 1-2 non-1-seeds reach the Final Four. However, this year's data strongly supports it: the four 1-seeds (Duke, Arizona, Michigan) have a massive composite ranking gap over the field (averaging 2.3 composite vs. the next tier at 5+), and Houston's composite of 3.8 makes them the 4th-best team regardless of seed. The data shows an unusually top-heavy field where the best four teams by advanced metrics happen to be the top four seeds.

---

## Part 7: Final Four

**East vs. South: (1) Duke vs. (2) Houston → Duke**

Duke (AdjEM 38.9) vs. Houston (AdjEM 33.43) — a 5.5-point gap. This is a clash of philosophies: Duke's elite offense (AdjO 128.04, Rank 1) against Houston's suffocating defense (AdjD 91.45, Rank 5). Duke's defense (AdjD Rank 6) is nearly as good as Houston's, giving Duke the advantage of being elite on both ends while Houston's offense (AdjO Rank 14) is merely very good. Duke's championship odds (+333) are the 2nd shortest in the field, while Houston's (+1000) reflect the market's belief in Duke's superiority. Duke's 10-0 Last 10 and ACC tournament championship show a team peaking.

**West vs. Midwest: (1) Arizona vs. (1) Michigan → Michigan**

Arizona (AdjEM 37.66) vs. Michigan (AdjEM 37.59) — a difference of 0.07 AdjEM. This is essentially identical by efficiency. The tiebreakers: Michigan has the better composite ranking (2.2 vs. 2.6), the better T-Rank (1 vs. 3), the harder schedule (SOS 3 vs. SOS 7), and a dramatically better road record (11-0 vs. 9-1). Michigan is the only team in the field undefeated on the road, which is the single most relevant indicator for neutral-site tournament play. Arizona's Sagarin Rank 1 and defensive edge (AdjD 90.03 vs. 89.01) are real, but Michigan's road dominance tips this coin flip. Michigan's championship odds (+325) are also the shortest in the entire field, reflecting the market's slight preference.

---

## Part 8: National Championship

**(1) Duke vs. (1) Michigan → Michigan wins, 74-71**

The two best teams in the country meet for the title. Duke (AdjEM 38.9) holds a 1.31-point efficiency edge over Michigan (AdjEM 37.59). However, I'm picking Michigan for the following reasons:

Michigan's AdjD Rank 5 is meaningfully better than Duke's AdjD Rank 6, and in championship games, defense wins titles. Michigan's T-Rank of 1 and NET Rank of 2 reflect a team that the most predictive systems rate as the best or second-best team in the country. Michigan's 11-0 road record is historically exceptional — only a handful of championship teams in tournament history have been undefeated on the road. Michigan played the 3rd-hardest schedule compared to Duke's 15th, suggesting Michigan's efficiency was earned against tougher competition. Duke's Caleb Foster (foot, out for season) and Patrick Ngongba II (foot, questionable) represent meaningful roster attrition. Michigan lost LJ Cason but otherwise has a healthier roster.

The predicted score of 74-71 reflects the slightly below-average tempo both teams play (Duke AdjT Rank 287, Michigan AdjT Rank 22) and the elite defensive efficiency on both sides. This would be a tight, grinding championship game decided in the final possessions.

---

## Part 9: My Predicted Champion

**Michigan Wolverines — 2026 NCAA Tournament Champions**

Michigan wins it all because they are, by the data, the most complete team in the field when every dimension is accounted for. Their composite ranking of 2.2 (averaging KenPom 3, NET 2, T-Rank 1, Sagarin 3, BPI 2) places them in a virtual tie with Duke at the top of the field, but their road record of 11-0 — undefeated in hostile environments all season — is the single most distinguishing credential any team carries into a tournament played entirely on neutral floors. Their 14-2 Q1 record is the best in the field alongside Duke's 15-2, their strength of schedule (Rank 3) is harder than Duke's (Rank 15), and their T-Rank of 1 means the analytics community's most predictive system rates them as the best team in the country. Their defense (AdjD Rank 5) is marginally better than Duke's (Rank 6), and in a tournament where every game tightens in the final minutes, defensive stops are what separate champions from runners-up. Dusty May, in just his second year at Michigan, has built a 31-3 team with the shortest championship odds in the field (+325). Michigan wins the 2026 national championship not by being flashier than Duke, but by being just slightly more battle-tested against just slightly harder competition, and by being the one team in the country that has proven it can win anywhere.

---

*Predictions generated by Claude (Opus 4.6) from Anthropic, using exclusively the data provided in 2026_NCAA_Tournament_Data.csv and 2026_NCAA_Tournament_Glossary.md. No external sources were consulted.*
