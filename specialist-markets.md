# IMD PICKS — markets specialist

**Slate** NFL Week 13, 2026. **Research checked** December 5, 2026, 19:32–19:35 UTC. **Assignment** Tier 3, Stage 2 of 3.

## Method and scope

**Observed.** All 12 matchups and kickoffs match the NFL’s schedule. ESPN identifiers are from the request. The ESPN odds page returned a verification screen and its public scoreboard endpoint returned HTTP 403 during the check. Core prices come from a single DraftKings Network (DKN) snapshot labeled **2026-12-05 19:32:10 UTC**. Prop prices come from DKN’s most-bet listing checked in the same research window. That listing has no quote timestamp at the outcome level and shows a subset of the sportsbook menu. [NFL Week 13 schedule][nfl] · [DKN core snapshot, page 4][dk4] · [DKN core snapshot, page 5][dk5] · [DKN props][props]

**Availability.** “Available” means the operator’s public feed displayed the selection with a price. The public sportsbook event and category pages sampled did not render a full orderable board in this check, and DKN says its displayed values may vary by location. Local eligibility, suspension status and the price a customer could actually accept remain unverified. “Unavailable for this report” means the checked sources lacked a usable price, shown as **not observed**. A missing entry can also reflect the most-bet ranking cutoff. Each event excludes live lines, parlays, boosts, futures, novelty markets and additional period, team-total and alternate game lines. The review covers the standard full-game slate and the published standalone player quotes. [DKN scope and location note][dk4] · [DraftKings NFL markets][book] · [DraftKings NFL props][bookprops]

**Quote fields.** Each price is shown as **American / decimal / raw implied probability**. The decimal conversion is `1 + American/100` for positive prices and `1 + 100/abs(American)` for negative prices. Implied is `1/decimal` before rounding and includes bookmaker margin. In a push or void market the break-even interpretation is conditional on the stake being decided. The implied figures supply neither a forecast nor a measure of confidence or value.

**Movement.** DKN’s arrows use the beginning of its recorded window. The original sportsbook opening price is **not observed**. Spread arrows show the point line for the named side and imply the opposite side’s mirrored line. Total arrows apply to both over and under. Historical spread and total juice, the other side’s historical moneyline and unlisted movement are **not observed**. The movement widget can lag the quote table, so both published values are retained when the endpoints differ. The prop sources lack dated price histories. Differences between the indexed prop view and the captured table have no verified time ordering. [DKN movement and quotes][dk4] · [DKN movement and quotes][dk5] · [DKN props][props]

### Settlement rules for the event tables

| Market | Period and outcome settlement |
|---|---|
| Two-way moneyline | Full game including overtime. The chosen team must win outright. A final tie pushes both sides. |
| Point spread | Full game including overtime. Add the listed handicap to the chosen team’s score. An adjusted lead wins, an adjusted deficit loses and equality pushes both sides. Half-point lines cannot tie on an integer score. |
| Game total | Full game including overtime. Over wins above the listed combined score and Under wins below it. Equality at a whole line pushes both sides. Every captured main total is a half-point line. |
| Anytime TD scorer / 2+ TDs | Full game including overtime. The named player must score at least one / at least two qualifying TDs. Passing a TD to another player and scoring on a conversion do not count. A player with no participation is void. No line push applies. |
| First TD scorer | Full game including overtime. The named player must score the game’s first qualifying TD. An unlisted scorer or penalty TD loses the listed selections under the general scorer rule. A player with no participation is void. The public feed did not expose the full list or the no-TD betslip treatment, so the observed quotes are excluded from evaluation. |
| Player yards milestone | Full game including overtime. The league-recorded yardage in the named category must reach the threshold, with equality a win for an `N+` selection. A player with no participation is void. No line push applies to a milestone. |

There are no split-stake settlements on the quoted lines. DraftKings’ football rules also describe a conditional injury/illness void for eligible full-game NFL player selections accepted before the end of the first half, subject to no second-half participation, timely team or league confirmation, and exceptions such as unders and results already determined. Exact ticket terms and jurisdiction-specific rules for suspensions, venue changes and player voids remain unverified. [DraftKings football rules][football] · [DraftKings general tie rules][general] · [DraftKings house rules published by Foxwoods][foxwoods]

**Stage 2 verdict for all 12 events is NO BET.** No independent outcome probabilities were estimated in this seat, so EV and the probability/value tiers are unevaluated. For a binary outcome the handoff formula is `p × decimal − 1`. When a stake can push or be voided, use `win × (decimal − 1) + halfWin × (decimal − 1)/2 − halfLoss/2 − loss` with mutually exclusive settlement probabilities. A push or full void contributes zero. Apply HIGH PROBABILITY at `p ≥ 0.65` and `EV ≥ +1%`, or BEST VALUE at `p ≥ 0.40` and `EV ≥ +3%`, only after verification and independent forecasting.

## 1. San Francisco 49ers at New York Giants

*Kickoff 2026-12-06T18:00Z · ESPN 401873095 · [DraftKings event](https://sportsbook.draftkings.com/event/34118107).*

| Available core market | Outcome and quote | Outcome and quote | Push | DKN movement since Dec 2 17:20 UTC |
|---|---|---|---|---|
| Moneyline | NY Giants **+249 / 3.4900 / 28.65%** | SF 49ers **-307 / 1.3257 / 75.43%** | Final tie | ML SF 49ers -294 → -307 |
| Spread | SF 49ers -6.5 **-111 / 1.9009 / 52.61%** | NY Giants +6.5 **-108 / 1.9259 / 51.92%** | None at this line | not observed |
| Total | Over 46.5 **-105 / 1.9524 / 51.22%** | Under 46.5 **-114 / 1.8772 / 53.27%** | None at this line | Total 45.5 → 46.5 |

Core quotes and movement from [DKN page 4][dk4].

| Player market | Outcome | Quote | Status |
|---|---|---|---|
| Anytime TD Scorer | Christian McCaffrey | -215 / 1.4651 / 68.25% | Available |
| Anytime TD Scorer | George Kittle | +150 / 2.5000 / 40.00% | Available |
| Anytime TD Scorer | Mike Evans | +150 / 2.5000 / 40.00% | Available |
| 2+ TDs | Christian McCaffrey | +255 / 3.5500 / 28.17% | Available |
| First TD Scorer | Christian McCaffrey | +340 / 4.4000 / 22.73% | Excluded from evaluation. Full terms unverified. |
| Anytime TD Scorer | Isaiah Likely | +190 / 2.9000 / 34.48% | Available |

**Evidence.** DKN tracked the total from 45.5 to 46.5 while publishing both sides at 46.5. **Limitation.** Passing TDs and all yardage props are unavailable for this report because their prices are **not observed** in the checked views. Prop movement is **not observed** for every row. [DKN player quotes][props] · [Alternate indexed view][pills]

## 2. Cincinnati Bengals at Cleveland Browns

*Kickoff 2026-12-06T18:00Z · ESPN 401873097 · [DraftKings event](https://sportsbook.draftkings.com/event/34118090).*

| Available core market | Outcome and quote | Outcome and quote | Push | DKN movement since Dec 2 17:20 UTC |
|---|---|---|---|---|
| Moneyline | CLE Browns **+262 / 3.6200 / 27.62%** | CIN Bengals **-325 / 1.3077 / 76.47%** | Final tie | ML CIN Bengals -257 → -325 |
| Spread | CIN Bengals -7 **-110 / 1.9091 / 52.38%** | CLE Browns +7 **-109 / 1.9174 / 52.15%** | CIN Bengals win by exactly 7 | Spread CIN Bengals -6 → -7 |
| Total | Over 40.5 **-106 / 1.9434 / 51.46%** | Under 40.5 **-114 / 1.8772 / 53.27%** | None at this line | Total 46.5 → 40.5 |

Core quotes and movement from [DKN page 4][dk4].

| Player market | Outcome | Quote | Status |
|---|---|---|---|
| Anytime TD Scorer | Ja'Marr Chase | +110 / 2.1000 / 47.62% | Available |
| Anytime TD Scorer | Tee Higgins | +150 / 2.5000 / 40.00% | Available |
| Anytime TD Scorer | Chase Brown | +170 / 2.7000 / 37.04% | Available |
| Rushing yards milestone | Shedeur Sanders 25+ | [+126 / 2.2600 / 44.25%](https://dknetwork.draftkings.com/draftkings-sportsbook-player-props/?itm_content=pills) | Available in indexed view. Quote time **not observed**. |

**Evidence.** DKN tracked the total down six points and the Cincinnati spread to the whole-number line of −7. **Limitation.** First TD, 2+ TDs, passing TDs, passing and receiving milestones, and standard yardage over/unders are unavailable for this report because their prices are **not observed** in the checked views. Prop movement is **not observed** for every row. [DKN player quotes][props] · [Alternate indexed view][pills]

## 3. Detroit Lions at Atlanta Falcons

*Kickoff 2026-12-06T18:00Z · ESPN 401873098 · [DraftKings event](https://sportsbook.draftkings.com/event/34118088).*

| Available core market | Outcome and quote | Outcome and quote | Push | DKN movement since Dec 2 17:20 UTC |
|---|---|---|---|---|
| Moneyline | ATL Falcons **+254 / 3.5400 / 28.25%** | DET Lions **-317 / 1.3155 / 76.02%** | Final tie | ML DET Lions -188 → -317 |
| Spread | DET Lions -6.5 **-112 / 1.8929 / 52.83%** | ATL Falcons +6.5 **-107 / 1.9346 / 51.69%** | None at this line | Spread DET Lions -3.5 → -6.5 |
| Total | Over 53.5 **-114 / 1.8772 / 53.27%** | Under 53.5 **-106 / 1.9434 / 51.46%** | None at this line | Total 49.5 → 53.5 |

Core quotes and movement from [DKN page 4][dk4].

| Player market | Outcome | Quote | Status |
|---|---|---|---|
| Anytime TD Scorer | Jahmyr Gibbs | -400 / 1.2500 / 80.00% | Available |
| 2+ TDs | Jahmyr Gibbs | +135 / 2.3500 / 42.55% | Available |
| Anytime TD Scorer | Amon-Ra St. Brown | -145 / 1.6897 / 59.18% | Available |
| Anytime TD Scorer | Jameson Williams | +135 / 2.3500 / 42.55% | Available |
| First TD Scorer | Jahmyr Gibbs | +270 / 3.7000 / 27.03% | Excluded from evaluation. Full terms unverified. |

**Evidence.** DKN tracked Detroit from −3.5 to −6.5 and the total from 49.5 to 53.5. **Limitation.** Passing TDs and all yardage props are unavailable for this report because their prices are **not observed** in the checked views. Prop movement is **not observed** for every row. [DKN player quotes][props] · [Alternate indexed view][pills]

## 4. Green Bay Packers at New Orleans Saints

*Kickoff 2026-12-06T18:00Z · ESPN 401873099 · [DraftKings event](https://sportsbook.draftkings.com/event/34118171).*

| Available core market | Outcome and quote | Outcome and quote | Push | DKN movement since Dec 2 17:20 UTC |
|---|---|---|---|---|
| Moneyline | NO Saints **+224 / 3.2400 / 30.86%** | GB Packers **-273 / 1.3663 / 73.19%** | Final tie | ML GB Packers -250 → -273 |
| Spread | GB Packers -5.5 **-122 / 1.8197 / 54.95%** | NO Saints +5.5 **+102 / 2.0200 / 49.50%** | None at this line | Spread GB Packers -4.5 → -5.5 |
| Total | Over 43.5 **-109 / 1.9174 / 52.15%** | Under 43.5 **-110 / 1.9091 / 52.38%** | None at this line | Total 46.5 → 43.5 |

Core quotes and movement from [DKN page 4][dk4].

| Player market | Outcome | Quote | Status |
|---|---|---|---|
| Anytime TD Scorer | Christian Watson | +120 / 2.2000 / 45.45% | Available |
| Anytime TD Scorer | Matthew Golden | +115 / 2.1500 / 46.51% | Available |
| Anytime TD Scorer | Josh Jacobs | -115 / 1.8696 / 53.49% | Available |
| Anytime TD Scorer | Tucker Kraft | +200 / 3.0000 / 33.33% | Available |
| Rushing yards milestone | Spencer Rattler 25+ | [+220 / 3.2000 / 31.25%](https://dknetwork.draftkings.com/draftkings-sportsbook-player-props/?tb_edate=n30days&tb_eg=88808&tb_view=2) | Available in indexed view. Quote time **not observed**. |

**Evidence.** DKN tracked Green Bay from −4.5 to −5.5 while the total fell three points. **Limitation.** First TD, 2+ TDs, passing TDs, passing and receiving milestones, and standard yardage over/unders are unavailable for this report because their prices are **not observed** in the checked views. Prop movement is **not observed** for every row. [DKN player quotes][props] · [Alternate indexed view][pills]

## 5. Jacksonville Jaguars at Chicago Bears

*Kickoff 2026-12-06T18:00Z · ESPN 401873100 · [DraftKings event](https://sportsbook.draftkings.com/event/34118040).*

| Available core market | Outcome and quote | Outcome and quote | Push | DKN movement since Dec 2 17:20 UTC |
|---|---|---|---|---|
| Moneyline | CHI Bears **-164 / 1.6098 / 62.12%** | JAX Jaguars **+139 / 2.3900 / 41.84%** | Final tie | ML JAX Jaguars +131 → +136 |
| Spread | CHI Bears -3 **-113 / 1.8850 / 53.05%** | JAX Jaguars +3 **-107 / 1.9346 / 51.69%** | CHI Bears win by exactly 3 | not observed |
| Total | Over 43.5 **-105 / 1.9524 / 51.22%** | Under 43.5 **-114 / 1.8772 / 53.27%** | None at this line | Total 49.5 → 43.5 |

Core quotes and movement from [DKN page 4][dk4].

| Player market | Outcome | Quote | Status |
|---|---|---|---|
| Anytime TD Scorer | D'Andre Swift | +100 / 2.0000 / 50.00% | Available |
| Anytime TD Scorer | Chris Rodriguez Jr. | +140 / 2.4000 / 41.67% | Available |
| Anytime TD Scorer | Luther Burden III | +215 / 3.1500 / 31.75% | Available |
| Anytime TD Scorer | Kyle Monangai | +180 / 2.8000 / 35.71% | Available |

**Evidence.** DKN tracked the total down six points and quoted a whole-number spread of Chicago −3. **Limitation.** First TD, 2+ TDs, passing TDs and all yardage props are unavailable for this report because their prices are **not observed** in the checked views. Prop movement is **not observed** for every row. [DKN player quotes][props] · [Alternate indexed view][pills]

## 6. Los Angeles Chargers at Tampa Bay Buccaneers

*Kickoff 2026-12-06T18:00Z · ESPN 401873101 · [DraftKings event](https://sportsbook.draftkings.com/event/34118159).*

| Available core market | Outcome and quote | Outcome and quote | Push | DKN movement since Dec 2 17:20 UTC |
|---|---|---|---|---|
| Moneyline | TB Buccaneers **-293 / 1.3413 / 74.55%** | LA Chargers **+239 / 3.3900 / 29.50%** | Final tie | ML LA Chargers +211 → +239 |
| Spread | TB Buccaneers -6 **-107 / 1.9346 / 51.69%** | LA Chargers +6 **-112 / 1.8929 / 52.83%** | TB Buccaneers win by exactly 6 | Spread LA Chargers +5.5 → +6 |
| Total | Over 41.5 **-110 / 1.9091 / 52.38%** | Under 41.5 **-109 / 1.9174 / 52.15%** | None at this line | Total 40.5 → 41.5 |

Core quotes and movement from [DKN page 4][dk4].

| Player market | Outcome | Quote | Status |
|---|---|---|---|
| Anytime TD Scorer | Bucky Irving | -205 / 1.4878 / 67.21% | Available |
| 2+ TDs | Bucky Irving | +275 / 3.7500 / 26.67% | Available |
| Anytime TD Scorer | Emeka Egbuka | +200 / 3.0000 / 33.33% | Available |
| First TD Scorer | Bucky Irving | +270 / 3.7000 / 27.03% | Excluded from evaluation. Full terms unverified. |
| Rushing yards milestone | Bucky Irving 70+ | -313 / 1.3195 / 75.79% | Available |
| Anytime TD Scorer | Sean Tucker | +310 / 4.1000 / 24.39% | Available |

**Evidence.** DKN tracked the Chargers from +5.5 to +6 and displayed an Irving rushing milestone. **Limitation.** Passing TDs, passing and receiving milestones, and standard yardage over/unders are unavailable for this report because their prices are **not observed** in the checked views. Prop movement is **not observed** for every row. [DKN player quotes][props] · [Alternate indexed view][pills]

## 7. Washington Commanders at Tennessee Titans

*Kickoff 2026-12-06T18:00Z · ESPN 401873102 · [DraftKings event](https://sportsbook.draftkings.com/event/34118239).*

| Available core market | Outcome and quote | Outcome and quote | Push | DKN movement since Dec 2 17:20 UTC |
|---|---|---|---|---|
| Moneyline | TEN Titans **+168 / 2.6800 / 37.31%** | WAS Commanders **-201 / 1.4975 / 66.78%** | Final tie | ML WAS Commanders -233 → -200 |
| Spread | WAS Commanders -3.5 **-112 / 1.8929 / 52.83%** | TEN Titans +3.5 **-107 / 1.9346 / 51.69%** | None at this line | Spread WAS Commanders -4.5 → -3.5 |
| Total | Over 42.5 **-110 / 1.9091 / 52.38%** | Under 42.5 **-109 / 1.9174 / 52.15%** | None at this line | Total 47.5 → 42.5 |

Core quotes and movement from [DKN page 4][dk4].

| Player market | Outcome | Quote | Status |
|---|---|---|---|
| Anytime TD Scorer | Jacory Croskey-Merritt | -110 / 1.9091 / 52.38% | Available |
| Anytime TD Scorer | Stefon Diggs | +180 / 2.8000 / 35.71% | Available |
| Anytime TD Scorer | Tony Pollard | -115 / 1.8696 / 53.49% | Available |

**Evidence.** DKN tracked Washington from −4.5 to −3.5 and the total from 47.5 to 42.5. **Limitation.** First TD, 2+ TDs, passing TDs and all yardage props are unavailable for this report because their prices are **not observed** in the checked views. Prop movement is **not observed** for every row. [DKN player quotes][props] · [Alternate indexed view][pills]

## 8. Miami Dolphins at Denver Broncos

*Kickoff 2026-12-06T21:05Z · ESPN 401873103 · [DraftKings event](https://sportsbook.draftkings.com/event/34118275).*

| Available core market | Outcome and quote | Outcome and quote | Push | DKN movement since Dec 2 17:20 UTC |
|---|---|---|---|---|
| Moneyline | DEN Broncos **-1520 / 1.0658 / 93.83%** | MIA Dolphins **+880 / 9.8000 / 10.20%** | Final tie | ML MIA Dolphins +710 → +880 |
| Spread | DEN Broncos -16.5 **-122 / 1.8197 / 54.95%** | MIA Dolphins +16.5 **+102 / 2.0200 / 49.50%** | None at this line | Spread MIA Dolphins +14.5 → +16.5 |
| Total | Over 36.5 **-106 / 1.9434 / 51.46%** | Under 36.5 **-113 / 1.8850 / 53.05%** | None at this line | Total 38.5 → 36.5 |

Core quotes and movement from [DKN page 4][dk4].

| Player market | Outcome | Quote | Status |
|---|---|---|---|
| Anytime TD Scorer | Jonah Coleman | -240 / 1.4167 / 70.59% | Available |
| 2+ TDs | Jonah Coleman | +235 / 3.3500 / 29.85% | Available |
| Anytime TD Scorer | Jaylen Waddle | +265 / 3.6500 / 27.40% | Available |
| Rushing yards milestone | Ollie Gordon II 40+ | [-232 / 1.4310 / 69.88%](https://dknetwork.draftkings.com/draftkings-sportsbook-player-props/?tb_edate=n30days&tb_eg=88808&tb_view=2) | Available in indexed view. Quote time **not observed**. |

**Evidence.** DKN tracked Miami from +14.5 to +16.5 while the total fell two points. **Limitation.** First TD, passing TDs, passing and receiving milestones, and standard yardage over/unders are unavailable for this report because their prices are **not observed** in the checked views. Prop movement is **not observed** for every row. [DKN player quotes][props] · [Alternate indexed view][pills]

## 9. Philadelphia Eagles at Arizona Cardinals

*Kickoff 2026-12-06T21:05Z · ESPN 401873104 · [DraftKings event](https://sportsbook.draftkings.com/event/34118116).*

| Available core market | Outcome and quote | Outcome and quote | Push | DKN movement since Dec 3 01:23 UTC |
|---|---|---|---|---|
| Moneyline | ARI Cardinals **+165 / 2.6500 / 37.74%** | PHI Eagles **-197 / 1.5076 / 66.33%** | Final tie | ML PHI Eagles -156 → -195 |
| Spread | PHI Eagles -3.5 **-117 / 1.8547 / 53.92%** | ARI Cardinals +3.5 **-103 / 1.9709 / 50.74%** | None at this line | Spread PHI Eagles -3 → -3.5 |
| Total | Over 37.5 **-116 / 1.8621 / 53.70%** | Under 37.5 **-103 / 1.9709 / 50.74%** | None at this line | not observed |

Core quotes and movement from [DKN page 5][dk5].

| Player market | Outcome | Quote | Status |
|---|---|---|---|
| Anytime TD Scorer | DeVonta Smith | +175 / 2.7500 / 36.36% | Available |
| Anytime TD Scorer | Saquon Barkley | +120 / 2.2000 / 45.45% | Available |
| Anytime TD Scorer | Trey McBride | +220 / 3.2000 / 31.25% | Available |

**Evidence.** DKN tracked Philadelphia from −3 to −3.5 and published both sides at a total of 37.5. **Limitation.** First TD, 2+ TDs, passing TDs and all yardage props are unavailable for this report because their prices are **not observed** in the checked views. Prop movement is **not observed** for every row. [DKN player quotes][props] · [Alternate indexed view][pills]

## 10. Buffalo Bills at New England Patriots

*Kickoff 2026-12-06T21:25Z · ESPN 401873105 · [DraftKings event](https://sportsbook.draftkings.com/event/34118211).*

| Available core market | Outcome and quote | Outcome and quote | Push | DKN movement since Dec 3 01:23 UTC |
|---|---|---|---|---|
| Moneyline | NE Patriots **+389 / 4.8900 / 20.45%** | BUF Bills **-509 / 1.1965 / 83.58%** | Final tie | ML BUF Bills -780 → -509 |
| Spread | BUF Bills -8.5 **-109 / 1.9174 / 52.15%** | NE Patriots +8.5 **-110 / 1.9091 / 52.38%** | None at this line | Spread BUF Bills -12.5 → -8.5 |
| Total | Over 44.5 **-102 / 1.9804 / 50.50%** | Under 44.5 **-117 / 1.8547 / 53.92%** | None at this line | not observed |

Core quotes and movement from [DKN page 5][dk5].

| Player market | Outcome | Quote | Status |
|---|---|---|---|
| Anytime TD Scorer | James Cook | -170 / 1.5882 / 62.96% | Available |
| Anytime TD Scorer | Josh Allen | -155 / 1.6452 / 60.78% | Available |
| Anytime TD Scorer | Rhamondre Stevenson | -115 / 1.8696 / 53.49% | Available |
| Anytime TD Scorer | D.J. Moore | +230 / 3.3000 / 30.30% | Available |
| Receiving yards milestone | Hunter Henry 20+ | [-205 / 1.4878 / 67.21%](https://dknetwork.draftkings.com/draftkings-sportsbook-player-props/?tb_edate=n30days&tb_eg=88808&tb_view=2) | Available in indexed view. Quote time **not observed**. |

**Evidence.** DKN tracked Buffalo from −12.5 to −8.5 and displayed an indexed Henry receiving milestone. **Limitation.** First TD, 2+ TDs, passing TDs, passing and rushing milestones, and standard yardage over/unders are unavailable for this report because their prices are **not observed** in the checked views. Prop movement is **not observed** for every row. [DKN player quotes][props] · [Alternate indexed view][pills]

## 11. Carolina Panthers at Minnesota Vikings

*Kickoff 2026-12-06T21:25Z · ESPN 401873106 · [DraftKings event](https://sportsbook.draftkings.com/event/34118161).*

| Available core market | Outcome and quote | Outcome and quote | Push | DKN movement since Dec 3 01:23 UTC |
|---|---|---|---|---|
| Moneyline | MIN Vikings **-329 / 1.3040 / 76.69%** | CAR Panthers **+266 / 3.6600 / 27.32%** | Final tie | ML CAR Panthers +209 → +266 |
| Spread | MIN Vikings -7 **-107 / 1.9346 / 51.69%** | CAR Panthers +7 **-112 / 1.8929 / 52.83%** | MIN Vikings win by exactly 7 | Spread CAR Panthers +5.5 → +7 |
| Total | Over 44.5 **-107 / 1.9346 / 51.69%** | Under 44.5 **-112 / 1.8929 / 52.83%** | None at this line | Total 43.5 → 44.5 |

Core quotes and movement from [DKN page 5][dk5].

| Player market | Outcome | Quote | Status |
|---|---|---|---|
| Anytime TD Scorer | Chuba Hubbard | -135 / 1.7407 / 57.45% | Available |
| Anytime TD Scorer | Justin Jefferson | -115 / 1.8696 / 53.49% | Available |
| Anytime TD Scorer | Aaron Jones | +125 / 2.2500 / 44.44% | Available |
| Anytime TD Scorer | T.J. Hockenson | +185 / 2.8500 / 35.09% | Available |

**Evidence.** DKN tracked Carolina from +5.5 to +7 and the total from 43.5 to 44.5. **Limitation.** First TD, 2+ TDs, passing TDs and all yardage props are unavailable for this report because their prices are **not observed** in the checked views. Prop movement is **not observed** for every row. [DKN player quotes][props] · [Alternate indexed view][pills]

## 12. Houston Texans at Pittsburgh Steelers

*Kickoff 2026-12-07T01:20Z · ESPN 401873107 · [DraftKings event](https://sportsbook.draftkings.com/event/34118062).*

| Available core market | Outcome and quote | Outcome and quote | Push | DKN movement since Dec 3 18:08 UTC |
|---|---|---|---|---|
| Moneyline | PIT Steelers **+113 / 2.1300 / 46.95%** | HOU Texans **-131 / 1.7634 / 56.71%** | Final tie | ML HOU Texans -219 → -131 |
| Spread | HOU Texans -1.5 **-114 / 1.8772 / 53.27%** | PIT Steelers +1.5 **-105 / 1.9524 / 51.22%** | None at this line | Spread HOU Texans -4.5 → -1.5 |
| Total | Over 36.5 **-112 / 1.8929 / 52.83%** | Under 36.5 **-107 / 1.9346 / 51.69%** | None at this line | Total 41.5 → 36.5 |

Core quotes and movement from [DKN page 5][dk5].

| Player market | Outcome | Quote | Status |
|---|---|---|---|
| Anytime TD Scorer | Nico Collins | +220 / 3.2000 / 31.25% | Available |
| Anytime TD Scorer | Jaylen Warren | +140 / 2.4000 / 41.67% | Available |

**Evidence.** DKN tracked Houston from −4.5 to −1.5 while the total fell five points. **Limitation.** First TD, 2+ TDs, passing TDs and all yardage props are unavailable for this report because their prices are **not observed** in the checked views. Prop movement is **not observed** for every row. [DKN player quotes][props] · [Alternate indexed view][pills]

## Agent

- **Role** Markets specialist, Stage 2 of 3.
- **Model** Codex / GPT-6. One agent performed the source checks, quote extraction, odds conversion and report validation. No additional agents ran.
- **Checkpoints** Matched the 12 games to the league schedule, captured the public core and prop listings, and checked the market rules before calculating implied odds. Preserved the first core snapshot and made one follow-up retrieval per listing; the second core pages carried the same snapshot timestamp. The sportsbook sample and the ESPN verification failure were left as recorded access limits.
- **Unanswered questions** Which quoted selections were open in the reader’s jurisdiction, which additional props were listed outside the public most-bet view, and where the full-board prices actually opened.

[nfl]: https://media.nfl.com/content/dam/communications/football-communications/2026/news/05%2014%2026%20-%202026%20NFL%20Schedule%20-%20By%20Week.pdf#page=13
[dk4]: https://dknetwork.draftkings.com/draftkings-sportsbook-betting-splits/?tb_edate=n30days&tb_eg=209533&tb_page=4
[dk5]: https://dknetwork.draftkings.com/draftkings-sportsbook-betting-splits/?tb_edate=n30days&tb_eg=209533&tb_page=5
[props]: https://dknetwork.draftkings.com/draftkings-sportsbook-player-props/?tb_edate=n30days&tb_eg=88808&tb_view=2
[pills]: https://dknetwork.draftkings.com/draftkings-sportsbook-player-props/?itm_content=pills
[book]: https://sportsbook.draftkings.com/leagues/football/nfl
[bookprops]: https://sportsbook.draftkings.com/page/nfl-player-props
[football]: https://sportsbook.draftkings.com/help/sport-rules/football
[general]: https://sportsbook.draftkings.com/help/general-betting-rules/general-rules?intendedSiteExp=US-SB
[foxwoods]: https://foxwoods.com/sites/default/files/2025-07/%20DK_house_rules.pdf#page=45
