# Drive + "ארכיון גילגלד" artifact findings (4 Dec 2026)

## Sources reviewed
- Artifact "ארכיון גילגלד" (claude.ai artifact 9qcG4BM4gU4MkXKHxnyNKC, Hebrew RTL, mobile-friendly). Built from scans of **game 28 (Sep 2008)** and **game 42 (Sep 2023)**; games 1-27, 29-41 are empty rows.
- Drive folder "הגילגלד ה 42" (owner: Doron). Visible via the connector: subfolders `נקודות`, `Archived`, `הזמנה למשחק`, `Graphics`; files: memorial presentation (pptx), the Classified 2023 points sheet (xlsx + Google Sheet shortcut), a feedback Form "גילגלד 2023 | משוב".
- Second folder (1bddigjY...): **not accessible** to the connected account yet -> needs sharing.
- Only one file inside `נקודות` is readable so far (point 6 task doc). Most folder content is not visible to the connector.
- Participant phone numbers appear in that doc; do not copy them into the repo.

## What the artifact tells us about the domain
- Context: annual game, Friday + Saturday before Rosh Hashana, held in memory of Gili Feldman (commemoration audience on meeting page 2).
- Game 28 (2008): printed riddle pages, team number on a car sign, Friday riddles missing, overnight point unknown.
- Game 42 (2023): digital; riddles sent by WhatsApp, a Google Form activity at each point, overnight at Kibbutz Tzova, Saturday has a "night" point with no riddle; treasure at Ein Hanya.
- Each game has: organizers, meeting place/time, winner, overnight point, a "what is missing" list, extra scans (invitation, intro, car sign), and region maps.
- Each riddle has: day, number, encrypted?, scanned pages, decoded text, solution place, confidence, map point (lat/lon, exact vs approximate, coordinate source).
- Riddle mechanisms seen: puns/wordplay, historical clues, Bible-verse ciphers (numbers -> letters via a verse grid; key verse given at the previous point), coordinates encoded via verse references, WhatsApp photo check-in at the point to unlock the activity link.
- The archive tracks uncertainty explicitly (confidence, missing items, who edited and when).
- Drive-time/flow is not yet in the artifact; the sketch only joins points with a dashed line.

## Implications for the data model (draft)
Game {number, dates, organizers, meet, overnight, winner, maps, extras, missing}
-> Riddle/Point {order, day, mechanism, clue text, key reference, solution place, activity, answer key, bonus}
-> Place {name, lat, lon, exactness, coord source, sources, tags, opening hours, drive-time edges}
Provenance (source, confidence, editor, timestamp) on every field.
