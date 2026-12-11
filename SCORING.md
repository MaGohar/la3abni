# La3abni — fairness & scoring log

## House rules for changes
- **Backup before every big update.** The previous live version is saved as a GitHub branch (`backup-vX.Y`) before publishing.
- **Points are never stored.** The app keeps only scores, players and clubs, and works points out each time. Switching the scoring system recalculates **every match**, including ones played after the change. Nothing needs re-entering.
- **Admins can adjust every factor** in Settings → Rules & scoring → 🎯 Scoring settings: team bonus, rating gap, solo/pair, speed, night winner and the All-games table. Or they can pick a preset (Classic / Softer / Fair).
- **Version numbers:** bigger updates go 2.6 → 2.7 and show the “What’s new” sheet (only what changed since you last looked); small fixes go 2.6 → 2.6.1 and update quietly. The current version is shown at the bottom of Home and Settings.
- **Renumbered on 11 Dec 2026** so fixes count as small versions: old 2.5 (Win%) = **2.4.1**, old 2.6 (clean-up) = **2.4.2**, old 2.7 (simpler screens) = **2.5**. The next release is **2.6** (visitors + live-match fixes).
- **Every change is logged in the app** (Settings → 📜 Versions & changes): who, when, what changed (old → new) and why. That page also lists every app version and what's pending.

## Scoring systems

| | Classic (till 8 Dec 2026) | Softer (2.1) | Fair (2.2, default) |
|---|---|---|---|
| Team bonus 5★ / 4★ / 3★ / 2★ / ½★ | ×1 / 2 / 3 / 4 / 5.5 | ×1 / 1.2 / 1.4 / 1.6 / 1.9 | same as Softer |
| Rating gap (per ★, min–max) | 0.25, ×0.25–×2 | 0.1, ×0.6–×1.5 | same as Softer |
| Solo / pair in 2 vs 1 | ×1.5 / ×0.75 | ×1.2 / ×0.9 | same as Softer |
| Early 4-goal finish (max) | ×2 | ×2 | ×1.5 |
| Night winner & medal | most total points | most total points | best points per match (min. half the busiest player's games) |
| All-games table | raw points added up | raw points added up | each game on the same scale (1 = an average match) |

## Season 1 (to 6 Dec, 46 matches), points per match

| | Classic | Softer | Fair |
|---|---|---|---|
| Joe | 10.98 | 5.16 | 4.49 |
| Marwan | 7.25 | 4.25 | 3.59 |
| Tayeb | 5.42 | 3.16 | 2.84 |
| Nakeeb | 4.13 | 2.43 | 2.20 |
| Sya7 | 2.32 | 1.51 | 1.34 |
| Zbaota | 2.29 | 1.37 | 1.16 |
| Kimz | 0.53 | 0.34 | 0.34 |
| Nasser (4 games) | 2.88 | 3.04 | 2.44 |

The order is the same in all three. Joe ÷ Sya7 goes from 4.7× to 3.4× to 3.35×.

Night winners:

| | Classic | Softer | Fair |
|---|---|---|---|
| Night 1 | Sya7 | Nakeeb | Joe |
| Night 2 | Marwan | Marwan | Marwan |
| Night 3 | Tayeb | Tayeb | Tayeb |
| Night 4 | Joe | Marwan | Joe |

## Estimation scoring (checked 11 Dec 2026)
Checked round by round against a full 18-round online game (14 played rounds and 5 cancelled; every running total matched, final 157 / 139 / −44 / 65).
- Made call: call + 10. Made 0 call: +10. Missed call: minus how far off. **Missed 0 call: minus the tricks taken** (was −10 − tricks).
- **Dash: +33 / −33 in an under round** (was ±30), +25 / −25 in an over round.
- Big calls (8+): make it → call²; **miss it → −(call² ÷ 2, rounded down)** (9 → −40, was −41). No caller bonus.
- Caller, With and Risk: ±10 each (Risk = 10 for every 2 the calls are off 13). Only winner +10, only loser −10.
- Two players call With → the round counts double.
- **Cancelled round (redeal): the next round counts ×2 for every cancelled round in a row** (1 → ×2, 3 → ×6). New “Round cancelled — redeal” button.

## Loopholes found and how they were fixed

| # | Loophole | Fix | Version |
|---|---|---|---|
| 1 | Joe kept going solo in 2 vs 1 | Solo rotates: fewest solos tonight, never twice in a row | 1.x |
| 2 | Same partners again and again | Partners rotate (tonight first), last match's pairs avoided | 1.x |
| 3 | Some players always got weak or strong clubs | Draw gives the stronger club to whoever had weaker clubs (per season since 2.1) | 1.x / 2.1 |
| 4 | Redraw or cancel gave nearly the same match | Rejected pairs, solo and clubs are avoided; new clubs at least 1.5★ different | 1.x |
| 5 | Estimation partners stuck together | Estimation partners rotate | 1.x |
| 6 | Missing nights sank you in total points | Season table ranks by points per match | 2.0 |
| 7 | One lucky game could top points per match | Minimum games to qualify (a third of the busiest player's) | 2.0 |
| 8 | Not everyone met everyone | Fair round countdown; skipping re-plans and tells you | 2.0 |
| 9 | Part-timers couldn't catch up | Season-wide catch-up; part-timers play more when they come, against people they met least | 2.1 |
| 10 | "Who did they play" looked only at opponents (misleading: the best player can never face himself) | Stats shows overall difficulty: opponents minus partner | 2.1 |
| 11 | Some seasons were harder than others | Level ground meter; suggestions pay back whoever had it easier or harder; season can't close until level (admin override) | 2.1 |
| 12 | Club bonus (up to ×5.5) multiplied skill: 59% of Joe's points came from weaker-club games | Softer team bonus and rating gap | 2.1 |
| 13 | Solo bonus too generous (pair won 9, solo won 10) | Solo ×1.2, pair ×0.9 | 2.1 |
| 14 | A weaker club earns MORE points per match (5.0 vs 3.1), so giving the "easy season" player weak clubs would reward him | Clubs left out of difficulty; draw evens everyone's clubs instead | 2.1 |
| 15 | Blowouts paid twice (margin ×4 and speed up to ×2; 36 of 46 matches were 4-goal knockouts) | Speed boost max ×1.5 | 2.2 |
| 16 | Night winner and medal went to whoever played most | Best points per match, min. half the busiest player's games | 2.2 |
| 17 | All-games table mixed different games' point scales | Each game on the same scale | 2.2 |
| 18 | Night medal difficulty used all-time skill | Uses that season's skill | 2.2 |
| 19 | Scoring changes weren't tracked, and switching back was only possible in code | Every factor is an admin setting with presets, plus an in-app log of who, when, what and why | 2.2 |
| — | Optional Fair rating (Elo) view disagreed with points about clubs and confused the table | Removed: with level ground, points per match is the fair measure | 2.2 |

## Decided to keep as is
- The qualifying minimum (a third of the busiest player's games) stays. Seasons only close once the ground is level, so part-timers get their matches first.
- "First to X points" target mode stays total-based: a short-term race mode for when La3abni goes public. Our group uses points.

## 2.9 (11 Dec 2026): fair all-time tables and a small club edge
- **All-time tables, every game.** Ranked by fair points per match = (points + 5 × league average) ÷ (matches + 5). Everyone starts with 5 average games, so a few lucky games can't top the table and players with fewer games still rank. The real figure shows when you tap the cell. The season view keeps its "games to qualify" rule.
- The shared all-time picture and the WhatsApp text use the same fair figure. The picture works for the current game, not only Matsh and Padel.
- **Home All-games table.** Score per match: each game is put on the same scale (an average match = 1.00), then the same 5-match start is added.
- **Club draw default (⚖️ Fair edge).** Clubs follow the players' club history this season (owedStars = league average club stars minus each side's average club stars). If the sides differ by under ¼★, the clubs are plain random. Otherwise the side owed stars gets the stronger club, with a gap of ½★ (owed ¼–¾), 1★ (¾–1¼) or 1½★ (more), from different leagues when possible. The weaker side still earns more per win through the rating-gap factor.
- Reason: before this, random picks were within ½★ about half the time, because most clubs in the pool are 4★.
- Undo: set FAIRK to 0 for raw per match, and remove the cdf==='any' block in pickClubs.

## Backups
- `backup-v2.0`: before seasons fairness work and softer points
- `backup-v2.1`: before 2.2 (Fair scoring, night winner, All-games scale)
- `backup-v2.2`, `backup-v2.3`, `backup-v2.4`: the versions with those numbers
- `backup-v2.5` = what is now called 2.4.1 · `backup-v2.6` = 2.4.2 · `backup-v2.7` = 2.5 (branch names kept from before the renumbering)
- `backup-v2.6-new` = the new 2.6 (visitors + live-match fixes), saved before 2.7
- `backup-v2.7-new` = 2.7 (personal card, poll, badges…), saved before 2.7.1

## Pending (also shown in the app)
- 🇪🇬 Egyptian games for going public: Tawla, Domino, Konkan, Basra, Trix, billiards, ping-pong, Ludo
- 🏁 First-to-X race mode as a short-term mode for public leagues
- 🎖️ Badges
- 🏗️ Matches as separate records before going public
- 🔔 Phone alerts when the app is closed (paid plan)
