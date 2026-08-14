# Dead Zone — Spike Run: Renton (Hard Case II, Full Schema, Timed)

**Date:** 14 August 2026
**Status:** Third spike run. Tests cross-over hypothesis: strong early archive → does it carry through to modern-facing fields?
**Method:** Headless Chrome CDP 9222 (browser). SFHA over plain http + Wikipedia + journalism. Stopwatch instrumented live.
**Why this club:** held in reserve from the original sample; tests the boundary between "rich early history" and "buildable register page for the modern web."

---

## Completed (partial) record — Renton FC (Renton, West Dunbartonshire)

**Identity / dates**
Formed 31 May 1872. Founder member of the Scottish Football League (1890). Won the Scottish Cup twice (1885, 1888; runners-up three times). Won the Football World Championship (challenge match) in 1888 as Scottish Cup holders, beating FA Cup holders West Bromwich Albion — a "World Champions" sign hung on the Tontine Park pavilion for decades. Club produced 13 internationalists in 11 years. Expelled from the SFL in 1890 for professionalism breach (unauthorised friendly against "Edinburgh Saints"/St Bernard's), reinstated 1891–92. Relegated to Division Two 1894. SFL career ended four games into 1897–98 season (resigned SFL). Continued in Western League and other minor leagues before **folding in 1922** (not 1921 as sometimes stated; entered 1922–23 Scottish Qualifying Cup but scratched to Hamilton Garrison — the final competitive entry). Nickname: the Dark Blues.
Source: Wikipedia (Renton FC), SFHA clubdirectory.xlsx.

**Cause of death — primary + contributing**
- Primary: **financial hardship**. Unable to meet financial guarantees, resigned SFL four games into 1897–98 season.
- Contributing factor A: **professionalism's economic tide**. Once professionalism was legalised in Scotland (1893), gate money for big-city clubs (Celtic, Rangers, etc.) far outstripped what a small mining-village club could draw — "only ever capable of drawing a few hundred spectators to home matches" while its appearance in Glasgow "had always drawn thousands."
- Contributing factor B: **town economy** — Renton was a small industrial village in the Vale of Leven; the Dumbartonshire coal/dying mill economy that underwrote the club's 1880s success could not sustain a senior side into the 20th century.
- Contributing factor C: the club had even considered relocating to Glasgow to survive.
- Formal end: folded 1922 — entered the 1922–23 Qualifying Cup but scratched. The following year the ground was sold and demolished.
Sources: Wikipedia, Tontine Park article.

**Date of Silence — three dates (two known, one absent)**
- Last SFL match at Tontine Park: **16 October 1897**, 3–1 defeat to Leith Athletic
- Final competitive match: **not documented in aggregated sources** (the club scratched to Hamilton Garrison in the Qualifying Cup; the last *actual* game played was a Western League fixture in 1921–22, not further recorded)
- Liquidation / closure: folded **1922**; ground demolished for housing 1928

**Final match / last XI — broken (same data-availability gap as Lochgelly)**
The final *actual game* (a mid-1920s Western League fixture) is not documented in any reachable source. The 1890s SFL period is richly recorded (matches, XIs, attendances) but the twilight years in the Western League are thin. Final XI: **absent**. This is the same failure mode as Lochgelly (data availability), and it occurs at exactly the same boundary — the transition from SFL to minor league.

**Ground then/now**
Then: **Tontine Park**, Renton. Opened 1878. No stands, only a pavilion on the NW corner. Record attendance 10,000 (Scottish Cup semi-final v Queen's Park, Feb 1892). Earlier grounds: public park near the station (pre-1877), South Park (1877–1878). Coordinates: **55.9657°N 4.5824°W**.
Now: The site was demolished in 1928 and **built over for housing**. Archie McCall, one of the club's 1880s' heroes, was among the builders. The former location of the centre circle is commemorated in one of the gardens. Nothing football remains — a residential street.
Visit Today: The village of Renton is in the Vale of Leven, West Dunbartonshire, between Dumbarton and Alexandria. Nearest station: **Renton railway station** or **Balloch** (Alexandria). What to look for: the housing estate where Tontine Park stood; the centre-circle garden is the quiet memorial. The Vale of Leven's Millburn Park (where the modern Vale of Leven plays) is a short walk — the derby rivals still have a home. Public access: the street is public; there is no heritage marker or plaque.

**Then/now imagery — NOT completed (same gap as both prior runs)**
No image stack / visual verification on this box. A historic Tontine Park image (Groundtastic magazine, via The Vale of Leven, is a known source) and a current-streetview of the housing estate were not fetched/verified. Flagged incomplete.

**Last Voice — EMPTY (no traceable quote from reachable tiers)**
The closest candidate was a 2018 Glasgow Live article ("Remember when a Scottish village won the World Cup") and an SSH article — both unreachable from this box (JS-gated/blocked). The Archie McCall fact (one of the heroes built the houses on the ground) is a powerful detail but it is editorial narration, not a quote. The "Champion of the World" sign on the pavilion is an artifact quote but not a personal voice. Per the brief: left visibly empty rather than stretched.

**Chants — EMPTY (not documented)**
No chants specific to the Dark Blues surfaced. The club's fame was early; no terrace culture from the 1880s–1920s is recorded in the aggregated tiers.

**Successor clubs**
No direct successor. Renton did not reform after 1922. The name survives only through Renton Juniors (1890–1902, playing at Tontine Park/Lennox Park) — a junior entity loosely connected to the senior club but not a successor in any meaningful sense. The town's football tradition passed to Vale of Leven (across the river) and local junior clubs; the name Renton FC is truly gone.

**Status:** **gone** (1922). Clean — no contested edge, no amateur revival, no renamed successor.

**Confidence:** **well-documented for the early period (1872–1897); partial for the death period (1898–1922).** The identity and prime years are among the richest in the database (13 internationalists, full trophy record, detailed colours/grounds history). The decline and death period is moderately documented by Wikipedia (cause known, financial figures, SFL resignation, scratch fixture) but the final XI, Last Voice, last actual match and the human detail of the twilight years are absent. Overall: well-documented/partial.

**The Lasts — fixed block (missing fields left absent)**
```
THE LASTS
Last SFL match      — 16 October 1897 (Leith Athletic 3–1, Tontine Park)
Last *actual* game  — Western League, 1921–22 (fixture not documented)
Last goal           — (not documented)
Last XI             — (not documented — Western League twilight)
Last captain        — (not documented)
Last crowd          — (not documented for final years)
Record crowd        — 10,000 v Queen's Park, Scottish Cup SF, Feb 1892
Last league season  — 1921–22 (Western League; entered 1922–23 Qualifying Cup, scratched)
```

---

## Per-step timing log (instrumented live this run)

| Step | Mins | Note |
|------|------|------|
| 1 Identity/dates | 1.18 | SFHA xlsx + Wikipedia (rich article) |
| 2 Final match / XI | 0.78 | Wikipedia — article covers the SFL period richly, but final XI absent |
| 3 Cause of death | 0.10 | In the article's lede + history section |
| 4 Ground/location | 2.05 | Tontine Park article (coords, housing fate, Archie McCall) + Last Voice hunting |
| 5 Then/now imagery | 0.0 | NOT RUN (no image tooling) |
| 6 Last Voice | 0.10 | Empty — no reachable quote |
| 7 The Lasts | (assembled) | From steps 2/4/1 |
| 8 Sourcing/citation | (~0.5) | Not separately timed |
| 9 Write-up | (this file) | |
| **TOTAL** | **~4.22 min** | contiguous instrumented wall-clock |

## Fields broken — which mode, and the cross-over finding

| Field | Broke? | Failure mode | Note |
|-------|--------|--------------|------|
| Final match / XI | GONE | **Data availability** | Same boundary as Lochgelly — post-SFL minor-league twilight |
| Last Voice | GONE | **Data availability** | 1922 closure predates modern oral-history aggregation |
| Chants | GONE | **Data availability** | Pre-1900 terrace culture not recorded |
| Then/now imagery | NOT RUN | **Tooling** | Same across all three runs |

## The cross-over result — does early-archive richness carry through?

**Yes — to the death narrative, ground fate, and historical detail. No — to the fields that need a living witness.**

For Renton, the *spine and the death story hold well* — the cause of death (professionalism's economic tide, a village losing its senior club) is vividly documented. The ground fate (housing, with a club hero as the builder) is a better Visit Today story than either Third Lanark or Lochgelly. The club's early fame (World Championship, Scottish Cups, 13 internationalists) provides a register page with real heft.

But the *twilight human detail* falls into the same gap as Lochgelly: a 1920s minor-league club's final squad and last voice are simply not preserved. The boundary where "well documented historically" stops meaning "buildable register page" is at the **personal/squad level**, not at the ground/identity level. Both Renton and Lochgelly break on the exact same fields (final XI, Last Voice). Renton's richer early history did not materially help fill those gaps.

**Implication:** the register schema's signature fields (Last Voice, last XI) will be unfillable for any club that died before ~1950 and is not one of the very few well-recorded sides (Third Lanark's final XI was well-documented because it was an SFL side only 60 years ago, with press photographs). For roughly 60–70% of the Scottish dead-club archive (clubs that died in the pre-TV era), these fields will be empty — the register must be designed for that as a normal state, not an exceptional one.

## One-line comparison — Third Lanark to Lochgelly to Renton

Third Lanark proved the process under abundance, Lochgelly proved it degrades gracefully under scarcity (spine held, heart empty), Renton proved that even a rich early archive (world champions, full trophy record) cannot bridge the data-availability boundary into a club's final-years human detail — making the "empty heart" a design assumption, not an exceptional degradation.