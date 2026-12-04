# Gilgalad – Requirements (DRAFT, in interview)

Maintainers: Raz, Doron, Yossi. Source: `docs/research/2026-12-04-directorial-meeting.md`.

## 1. Vision
Create, plan, run, monitor and share treasure-hunt games ("Gilgalad") for groups: veterans, young adults (17–35), families (35–50), companies, commemoration events, hiker communities.

## 2. Decisions so far
| # | Decision | Date |
|---|----------|------|
| D1 | UI and user/organizer docs are Hebrew-first, RTL. English for developer docs only. | 2026-12-04 |
| D2 | Players use a mobile web app / PWA (no app-store install). | 2026-12-04 |
| D3 | MVP focus: game-day operations (registration, tracking, team movement, point checklists). | 2026-12-04 |
| D4 | Place sources: OSM/Wikidata, Google Places, Israeli heritage/nature sources, plus custom places entered at onboarding. | 2026-12-04 |
| D5 | The ~40 past games (12–14 places each, on paper pages) are the primary, highest-quality source. They will be scanned and ingested as a structured archive. | 2026-12-04 |
| D6 | The archive also feeds a "game-crafting" knowledge file/skill: patterns of good games (flow, driving distances, pacing) that guide creation of new games. | 2026-12-04 |
| D7 | Round 2: MVP game-day set = registration+payment, live progress tracking, riddle submission+hints, point-staff checklist, and team<->organizer communication/troubleshooting. | 2026-12-04 |
| D8 | Max drive between consecutive places depends on game type (configurable, default derived from archive). | 2026-12-04 |
| D9 | Online-only is acceptable (rare dead zones); helpdesk is the fallback. Offline mode is not an MVP requirement. | 2026-12-04 |
| D10 | Archive ingestion is deferred: the 40 games are still physical pages. Someone will scan them later; Claude will then extract structured place records. Until then, the 2023 Drive sheet is the only digital sample. | 2026-12-04 |
| D11 | Scoring is auto-scored with answer keys and bonus questions (as in the 2023 Forms). | 2026-12-04 |
| D12 | Accounts/roles: organizer/manager, point staff, helpdesk, and players (players join via team link/code, details TBD). | 2026-12-04 |
| D13 | Game-crafting skill suggests a route from criteria (area, audience, duration, theme), ordered by driving distance, with draft riddles. Humans review. | 2026-12-04 |
| D14 | An archive prototype already exists (artifact "ארכיון גילגלד", games 28 and 42 ingested). Its game/riddle/place model and provenance-tracking are the seed for the archive schema. | 2026-12-04 |
| D15 | The game is annual, Fri+Sat before Rosh Hashana, and commemorates Gili Feldman; a Friday-night overnight point is part of the format. | 2026-12-04 |

## 2a. Findings from the 2023 example game (Drive: "Classified - גילגלד 2023 - רשימת הנקודות")
- A game = ~12-15 points, mostly Jerusalem museums/sites (e.g. Hasmonean heritage museum, trucks & transport museum, Davidka, Islamic art museum, Hansen House, Rehavia walk, food-rescue house, an observatory).
- Today each point is a Google Form; responses land in one sheet tab per point: Timestamp, Email, **Score** (auto-scored quiz), question answers, and **bonus** questions.
- Question styles seen: open fact questions ("how many..", "what year.."), "look at the sign" observation tasks, fill-the-missing-letters, and numbered multi-step trails (Rehavia).
- A "game management" sheet grids points 5-20 as the organizers' control view; a "point planning" tab exists but is empty.
- Takeaway: the product replaces Forms+Sheets; scoring, bonus and per-point answer keys are first-class concepts.
- Caveat: responses contain participant emails (PII); archive ingestion must strip/anonymise them.

## 2b. Findings from Drive + archive prototype
See `docs/research/2026-12-04-drive-and-archive-findings.md`. Highlights: the 2023 game was run on WhatsApp + Google Forms per point; riddles use verse-ciphers, wordplay and encoded coordinates; the second Drive folder is not yet shared with the connected account.

## 3. Places engine (core)
- Inputs: archive of past games, external sources (D4), custom places.
- Observed organizer practice to encode: teams compute driving distance between consecutive places and build a sensible flow (no 100–200 km jumps).
- Open: place record schema, route-quality rules, dedupe, licensing of external sources.

## 4. Game-day operations (MVP, from page 4)
Registration and payment, briefing, vehicle marking, progress tracking, riddle help/submission, team movement between points, per-point schedule/tasks (setup/teardown), photos; pre-game reminders and signage.

## 5. Pain points to design against (page 3)
Too many points, too hard, too little time per point, missing explanations, food, exhaustion, late arrival.

## 6. Open questions (next rounds)
1. Player identity: team code vs. email? Team size limits? Vehicle marking: what data?
2. Payment: provider, price model (per team / per person), refunds.
3. Live tracking: self check-in at points (QR/code), GPS, or staff confirmation?
4. Helpdesk comms: in-app chat, WhatsApp, phone? Escalation rules.
5. Riddle formats to support (open text, numeric, photo, fill-the-letters, multi-step trail) and hint penalties.
6. Ranking rules: score, time, bonus weighting, ties.
7. Segment tuning (families vs. young vs. veterans): difficulty, point count, food stops (page 3 pain points).
8. Scanning plan: who, resolution, naming convention, where stored (data/archive/ + Drive).
9. Riddle mechanisms as first-class types (verse cipher, wordplay, coordinates, photo check-in)? Overnight/night point and two-day structure in the model?
9b. Place record schema and external-source licensing (Google Places terms vs. OSM/Wikidata).
10. Hosting, budget, and maintainers' ownership split (Raz / Doron / Yossi).
11. Post-game: photos, online continuation, annual event rhythm (page 1).
12. Data protection for participant PII.

## 7. Interview log
- Round 1: language, sources, MVP, platform (D1-D6).
- Round 2: archive page contents (deferred to Drive sample), game-day MVP, max drive, offline (D7-D9).
- Round 3: ingestion, scoring, accounts, crafting skill (D10-D13).
