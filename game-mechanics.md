# Party Game Mechanics Reference

> Research index for designing social-deduction and hidden-role party games, with emphasis on mechanics similar to **Two Rooms and a Boom** (2RaaB). Compiled for the 2Rooms project (Secret Service vs. Rebellion variant).

---

## Table of Contents

1. [Design North Star: 2RaaB Core Loop](#design-north-star-2raab-core-loop)
2. [Mechanics Taxonomy](#mechanics-taxonomy)
3. [Games by Similarity Tier](#games-by-similarity-tier)
4. [Game Catalog (Detailed)](#game-catalog-detailed)
5. [Mechanic Combination Matrix](#mechanic-combination-matrix)
6. [Design Lessons for 2Rooms](#design-lessons-for-2rooms)
7. [Sources](#sources)

---

## Design North Star: 2RaaB Core Loop

The inspiration game establishes a template worth preserving or remixing:

| Element | 2RaaB Implementation |
|---------|---------------------|
| **Teams** | Blue Team (protect President) vs. Red Team (get Bomber near President) |
| **Spatial split** | Players divided into 2 physically separate rooms; no cross-room communication |
| **Hidden roles** | Each player holds a secret character card (team + optional powers) |
| **Rounds** | 3 timed rounds (3 min → 2 min → 1 min); advanced mode adds 5 min + 4 min rounds |
| **Leadership** | Each room elects a Leader who selects hostages to trade |
| **Player exchange** | Equal number of hostages swap rooms each round; leaders cannot be hostages |
| **Win condition** | End-state location check: Bomber + President in same room = Red wins |
| **Information sharing** | Card share, color share, private reveal, public reveal (advanced) |
| **Neutrals** | Grey characters (Gambler, Sniper, etc.) with personal win objectives |

**Hostage exchange scale (basic rules):**

| Players | Round 1 (3 min) | Round 2 (2 min) | Round 3 (1 min) |
|---------|-----------------|-----------------|-----------------|
| 6–10 | 1 | 1 | 1 |
| 11–21 | 2 | 1 | 1 |
| 22+ | 3 | 2 | 1 |

**Key design insight:** Each room develops its own micro-game — different theories, alliances, and information asymmetry — until hostages return as intelligence carriers.

---

## Mechanics Taxonomy

Reusable patterns extracted from the research. Use these as a palette when designing new roles, rounds, or variants.

### A. Team & Role Structures

| Mechanic | Description | Example Games |
|----------|-------------|---------------|
| **Binary hidden teams** | Two factions; majority uninformed | Resistance, TimeBomb, Crossfire |
| **Informed minority** | Evil/spy team knows each other; good team does not | Mafia, Avalon, Secret Hitler |
| **Partially informed leader** | One role knows enemies but enemies don't know them | Merlin (Avalon), Hitler (Secret Hitler) |
| **Three+ factions** | Asymmetric win conditions per faction | Feed the Kraken, BANG!, Shadow Hunters |
| **Neutral / grey roles** | Personal win condition independent of teams | Gambler (2RaaB), Renegade (BANG!) |
| **Traitor in co-op** | One hidden saboteur within cooperative framework | Hail Hydra, Battlestar Galactica, Shadows over Camelot |
| **Public role + hidden loyalty** | Visible identity, secret team | Coup (claimed influence), Inkognito |
| **Role abilities** | Powers that modify information, votes, or win rules | Blood on the Clocktower, 2RaaB advanced characters |

### B. Spatial & Movement Mechanics

| Mechanic | Description | Example Games |
|----------|-------------|---------------|
| **Physical room separation** | Groups cannot communicate across spaces | 2RaaB (only direct match) |
| **Timed hostage/player exchange** | Leaders trade players between zones each round | 2RaaB |
| **Hidden movement on map** | One player moves secretly; others deduce position | Specter Ops, MIND MGMT, Whitehall Mystery |
| **Location as hidden info** | One player lacks the shared location | Spyfall |
| **Zone-based win check** | Victory determined by who is in which zone at end | 2RaaB (President/Bomber co-location) |
| **No player elimination** | Dead players stay engaged | Blood on the Clocktower (ghost votes), One Night Werewolf |

### C. Information & Revelation

| Mechanic | Description | Example Games |
|----------|-------------|---------------|
| **Consensual card share** | Two players exchange full role info by agreement | 2RaaB |
| **Partial reveal (color only)** | Share team color without full role | 2RaaB |
| **Forced reveal** | Power compels another player to share | Agent (2RaaB), Seer (Werewolf) |
| **Private investigation** | One player learns another's team secretly | Secret Hitler, President's investigation power |
| **Public accusation / vote** | Group votes to eliminate or expose | Mafia, Salem 1692, Clocktower executions |
| **Clue-giving without speech** | GM communicates through constrained channel | Deception (Forensic Scientist tiles), Mysterium |
| **Word / topic clues** | One-word hints reveal (or hide) shared knowledge | Chameleon, Codenames, Spyfall Q&A |
| **Progressive card reveal** | Cards flipped one at a time toward win/loss | TimeBomb, Don't Mess with Cthulhu |
| **Card dealing / hand management** | Hidden cards in hand drive accusations | Salem 1692, Coup |

### D. Time & Phase Structures

| Mechanic | Description | Example Games |
|----------|-------------|---------------|
| **Shrinking timed rounds** | Each round shorter than the last | 2RaaB |
| **Day / night phases** | Alternating discussion and secret action | Mafia, Blood on the Clocktower |
| **Mission rounds** | Repeat propose → vote → resolve cycle | Resistance / Avalon |
| **Single simultaneous action** | All players act at once after countdown | Crossfire (3-2-1 shoot) |
| **Real-time task + vote** | Action phase then accusation phase | Exposed! |
| **Clock pressure / run out the timer** | One team wins if time expires | TimeBomb (Moriarty), Don't Mess with Cthulhu |
| **No time limit rounds** | Round ends when leaders finish hostage selection | 2RaaB variant |

### E. Leadership & Delegation

| Mechanic | Description | Example Games |
|----------|-------------|---------------|
| **Elected room leader** | Group picks who controls exchanges | 2RaaB |
| **Leader parley** | Leaders meet privately between zones before exchange | 2RaaB |
| **Rotating first player** | Presidency / captain passes each round | Secret Hitler, Feed the Kraken |
| **Leader proposes team** | Nominates subset for mission | Resistance / Avalon |
| **Leader special powers** | Elected color leaders get unique abilities | Ravnica Inquisition |
| **Usurpation vote** | Majority can replace leader mid-round | 2RaaB |

### F. Voting & Elimination

| Mechanic | Description | Example Games |
|----------|-------------|---------------|
| **Majority vote to eliminate** | Group removes suspected player | Mafia, Ultimate Werewolf |
| **Mission approval vote** | Accept/reject proposed team | Resistance |
| **Government election** | Vote on President + Chancellor pair | Secret Hitler |
| **Simultaneous pointing/shooting** | All aim at one target at once | Crossfire |
| **Execution with permanent removal** | Player leaves game | Blood on the Clocktower |
| **Knock-out between missions** | Vote to sideline suspected traitor | Hail Hydra |
| **Accusation threshold** | Collect N accusation tokens to trigger trial | Salem 1692 (7 X's) |

### G. Win Condition Patterns

| Pattern | Description | Example Games |
|---------|-------------|---------------|
| **Co-location check** | Two key roles must (or must not) share a space | 2RaaB |
| **N successes / N failures** | First team to N mission wins/fails | Resistance (3 of 5) |
| **Policy track** | Enact N liberal or fascist policies | Secret Hitler |
| **Find all hidden enemies** | Reveal all traitor cards/roles | Salem 1692, Ravnica Inquisition |
| **Eliminate key target** | Kill Merlin, President, VIP, etc. | Avalon (Assassin), Crossfire |
| **Instant lose card** | Revealing one card ends game immediately | Cthulhu (Don't Mess with Cthulhu), Bomb (TimeBomb) |
| **Survival to end** | Traitors win if they survive all rounds | Ravnica Inquisition, TimeBomb (Moriarty on timer) |
| **Personal objective** | Individual win regardless of team | BANG! Renegade, grey 2RaaB roles |
| **End-game guess** | Hidden role must identify secret | Spyfall (spy guesses location), Chameleon |

### H. Deception & Bluffing Tools

| Mechanic | Description | Example Games |
|----------|-------------|---------------|
| **Lying permitted / encouraged** | Rules explicitly allow false claims | 2RaaB, Secret Hitler, Avalon |
| **Bluff claimed abilities** | Act as any role; challenged = reveal or lose | Coup, Hoax |
| **Misdirection through discussion** | Talk without mechanical enforcement | Most social deduction games |
| **False investigation results** | President may lie about loyalty checks | Secret Hitler |
| **Sabotaged contributions** | Hidden negative values in pooled actions | Hail Hydra (negative attack cards) |
| **Dual identity cards** | Party membership ≠ secret role | Secret Hitler |

---

## Games by Similarity Tier

### Tier 1 — Closest to 2RaaB (spatial + team + exchange/end-state)

| Game | Why it matters |
|------|----------------|
| **Two Rooms and a Boom** | Direct template: 2 rooms, hostage trades, President/Bomber win check |
| **Crossfire** | Red/Blue teams, VIP protection vs. assassination, 3-minute simultaneous resolution (same designer lineage as Specter Ops) |

### Tier 2 — Same genre, different spatial model (hidden teams + deduction)

| Game | Why it matters |
|------|----------------|
| **The Resistance / Avalon** | Gold-standard mission voting; role powers (Merlin/Assassin mirror President/Bomber tension) |
| **TimeBomb / Don't Mess with Cthulhu** | Same bomb/defuse team tension; progressive card reveal instead of room swap |
| **Secret Hitler** | Policy + investigation loop; excellent election/voting mechanics |
| **Crossfire / Good Cop Bad Cop** | Fast hidden-role elimination with team objectives |
| **Feed the Kraken** | Navigation team selection + mutiny = leadership/trust without room split |

### Tier 3 — Classic hidden-role foundations

| Game | Why it matters |
|------|----------------|
| **Mafia / Werewolf / Ultimate Werewolf** | Day/night, elimination, informed werewolves — genre origin |
| **One Night Ultimate Werewolf** | No elimination, no moderator, 5-minute rounds |
| **Blood on the Clocktower** | Storyteller, no elimination, rich role interactions at scale (5–20+) |
| **Hail Hydra** | Co-op + traitor + vote-to-knock-out |
| **Salem 1692** | Card-driven accusations, shifting hidden witch identity |

### Tier 4 — Adjacent mechanics worth stealing

| Game | Why it matters |
|------|----------------|
| **Spyfall / The Chameleon / Undercover** | Word/clue deception without teams |
| **Deception: Murder in Hong Kong** | Constrained communication (Forensic Scientist) |
| **Coup / Love Letter** | Lightweight bluff and deduction |
| **BANG! / Shadow Hunters / Saboteur** | Multi-faction hidden roles |
| **Ravnica Inquisition** | Elected leaders with color powers + final elimination vote |
| **Exposed!** | Real-time tasks + sabotage + vote |
| **Battlestar Galactica / Shadows over Camelot** | Traitor in long-form cooperative games |

---

## Game Catalog (Detailed)

### Two Rooms and a Boom (2013) — Alan Gerding & Sean McCoy

- **Players:** 6–30 | **Time:** 7–20 min | **Age:** 8+
- **Publisher:** Tuesday Knight Games

**Core loop:** Split → deal roles → timed rounds → leader selects hostages → parley → exchange → repeat → reveal → co-location win check.

**Teams:** Blue (President + team) vs. Red (Bomber + team). Grey (Gambler) with prediction win.

**Notable mechanics:**
- Leaders cannot be hostages
- Hostage count scales with player count and round
- Card share / color share / reveal hierarchy (advanced)
- 110+ unique character cards with powers, conditions, linked roles
- Advanced: Doctor/Engineer add secondary win conditions via card share
- Variants: bury a card, privacy promise, no round timer, 5-round mode

**Advanced role examples:**

| Role | Mechanic to steal |
|------|-------------------|
| Doctor / Engineer | Secondary objective requiring meetup before end |
| Negotiator | Starts with "savvy" — cannot refuse share requests |
| Security | "Tackled" condition blocks hostage selection for a round |
| Sniper / Target / Decoy | Grey linked roles with assassination subplot |
| Spy | Learns something about other room |
| Hot Potato / Identity Thief | Forced role transfer mid-game |
| Usurper | Room leadership manipulation |

---

### The Resistance (2009) / The Resistance: Avalon (2012) — Indie Boards & Cards

- **Players:** 5–10 | **Time:** ~30 min

**Core loop:** Leader proposes mission team → all vote approve/reject → approved team secretly plays Success/Fail → repeat until 3 successes or 3 failures.

**Avalon additions:** Merlin (knows spies), Assassin ( guesses Merlin at end), Percival, Mordred, Oberon, etc.

**Mechanics to steal:**
- Voting patterns as public information
- Fail card count reveals spy count on mission
- End-game twist (Assassin shot) even after good team wins missions
- No elimination — everyone plays every round

---

### TimeBomb / TimeBomb Evolution (2014) — Antoine Tardivet

- **Players:** 4–5 (base) | **Time:** ~15 min
- **Also published as:** Don't Mess with Cthulhu (horror reskin)

**Core loop:** Each player holds face-down wire/rock cards → active player cuts another player's card → reveal → repeat until defuse complete, bomb found, or round limit.

**Teams:** Sherlock/Investigators vs. Moriarty/Cultists.

**Mechanics to steal:**
- Instant-loss on single card reveal (Bomb/Cthulhu)
- Cultists win on timer if investigators don't finish
- Progressive tension — safe until the last card
- Evolution adds colored bombs with special effects

---

### Secret Hitler (2016) — Max Temkin, Mike Boxleiter, Tommy Maranges

- **Players:** 5–10 | **Time:** 45 min

**Core loop:** Nominate President + Chancellor → vote → enact policy (president discards 1 of 3, chancellor 1 of 2) → fascist policies unlock executive powers → repeat.

**Mechanics to steal:**
- Dual card identity (party membership vs. secret role)
- Investigation power with allowed lying
- Escalating powers on track (investigate → execute → veto)
- Hitler must stay hidden until late game
- Failed election tracker (chaos after N rejections)

---

### Mafia / Werewolf (1986+) / One Night Ultimate Werewolf (2014)

**Classic Werewolf:**
- Night: werewolves kill, special roles act
- Day: debate and vote to lynch
- Win: eliminate other team or achieve majority

**One Night Ultimate Werewolf:**
- Single night phase with app/scripted audio
- Role swaps and peeks create chaos
- One 3-minute day → simultaneous vote
- No elimination, no moderator

**Mechanics to steal:** Night action sequencing, role swap uncertainty, fast reset for multiple plays.

---

### Blood on the Clocktower (2022) — Steven Medd, Toby Marlow

- **Players:** 5–20+ | **Time:** 30–120 min

**Core loop:** Storyteller runs night (secret abilities) → day (free discussion) → nomination → execution vote → repeat.

**Mechanics to steal:**
- Dead players stay in game with one ghost vote
- Drunk/Poisoned = false information from Storyteller
- Outsiders (good roles that hurt good team)
- Travellers (known roles, hidden alignment)
- Teensyville mode for 5–6 players

---

### Crossfire (2016) — Emerson Matsuuchi

- **Players:** 5–10 | **Time:** 3 min

**Core loop:** 3-minute free discussion → countdown → everyone simultaneously points "gun" → reveal roles → VIP shot or not.

**Teams:** Blue (Agents protect VIP) vs. Red (Assassins).

**Mechanics to steal:** Hard timer, simultaneous resolution, role claim via card orientation during play, VIP hidden among bystanders.

---

### Feed the Kraken (2021) — Thomas Vigmostad, Pål Øien

- **Players:** 5–11 | **Time:** 45–75 min

**Core loop:** Captain picks Lieutenant + Navigator → optional mutiny (secret gun reveal) → navigation cards determine ship direction → map actions → repeat until destination reached.

**Factions:** Sailors, Pirates, Cult Leader (3-way).

**Mechanics to steal:**
- Mutiny threshold based on player count
- Navigation team trust without physical separation
- Captain powers (silence, search, sacrifice)
- Public "flogging" proves faction exclusion

---

### Hail Hydra (2019) — Jay Cormier, Sen-Foong Lim

- **Players:** 5–8 | **Time:** 45–60 min

**Core loop:** Fight villain → all contribute face-down attack cards → shuffle and sum → villain counterattacks → knock-out vote → next villain.

**Mechanics to steal:**
- Hidden negative cards in cooperative pool
- HYDRA agents know each other; SHIELD does not
- "HAIL HYDRA!" self-reveal option
- Knock-out vote between missions

---

### Spyfall (2014) / The Chameleon (2017)

**Spyfall:**
- All but one player share a location; spy must deduce location or survive vote
- Q&A format — ask anyone a question
- Spy can stop clock and guess location

**The Chameleon:**
- Grid + dice determine secret word; chameleon doesn't know
- Each player gives one related word → vote → chameleon guesses word if caught

**Mechanics to steal:** Single outsider blending in; constrained clue-giving; vote-to-expose.

---

### Deception: Murder in Hong Kong (2014) — Tobey Ho

- **Players:** 4–12 | **Time:** 20 min

**Core loop:** Murderer picks evidence + means → Forensic Scientist marks scene tiles → 3 discussion rounds → players attempt solve.

**Mechanics to steal:** Silent GM communication, one-shot solve attempts, badge-on-the-line accusation.

---

### Salem 1692 (2015) — Facade Games

- **Players:** 4–12 | **Time:** 25–35 min

**Core loop:** Draw/play accusation cards → 7 accusations triggers trial → deck cycles → Conspiracy shifts hidden witch cards → Night kill.

**Mechanics to steal:** Tryal cards that can change hands mid-game, Constable protection, historical character matching.

---

### Coup (2012) — Rikki Tahta

- **Players:** 2–6 | **Time:** 15 min

**Core loop:** Claim any character action → others challenge or block → lose influence on failed challenge.

**Mechanics to steal:** Bluff any power, call bluffs, fast player elimination, minimal components.

---

### Secret Hitler-adjacent & political

| Game | Key mechanic |
|------|--------------|
| **Ravnica Inquisition** | 5 elected color leaders with powers → discussion timer → leader vote to kill |
| **Good Cop Bad Cop** | 3 integrity cards define hidden team; grab gun, shoot opposing leader |
| **Insider** | One player knows the secret word; others ask questions in time limit |

---

### Cooperative + Traitor (long-form)

| Game | Key mechanic |
|------|--------------|
| **Battlestar Galactica** | Traitor Cylons; crisis cards; personal agendas |
| **Shadows over Camelot** | One traitor among Arthur's knights; quest completion |
| **Dead of Winter** | Crossroads + hidden objective + possible traitor |
| **Saboteur** | Hidden saboteurs in tile-laying gold rush |

---

### Digital / app-assisted party games

| Game | Key mechanic |
|------|--------------|
| **Among Us** | Tasks + kill cooldown + emergency meetings (video game) |
| **Exposed!** | Real-time tasks, sabotage infection, clue leaks, vote |
| **Double Agent** | Word clue + mole + solo double agent |

---

## Mechanic Combination Matrix

Use when evaluating a new design idea — mark which cells your game uses:

```
                    │ 2RaaB │ Resistance │ TimeBomb │ Secret H. │ Werewolf │ Spyfall
────────────────────┼───────┼────────────┼──────────┼───────────┼──────────┼────────
Hidden teams        │   ✓   │     ✓      │    ✓     │     ✓     │    ✓     │   ○
Physical zones      │   ✓   │            │          │           │          │
Player exchange     │   ✓   │     ○      │          │           │          │
Timed shrinking rds │   ✓   │            │    ○     │           │          │
End-state location  │   ✓   │            │          │           │          │
Mission voting      │       │     ✓      │          │     ○     │          │
Progressive reveal  │       │            │    ✓     │           │          │
Policy / track win  │       │            │          │     ✓     │          │
Night/day phases    │       │            │          │           │    ✓     │
Elimination         │   ○   │            │          │     ✓     │    ✓     │
Word/clue based     │       │            │          │           │          │   ✓
Role powers         │   ✓   │     ✓      │          │     ✓     │    ✓     │
Grey/neutral roles  │   ✓   │     ○      │          │           │          │
No elimination      │   ✓   │     ✓      │    ✓     │           │          │   ✓

✓ = core mechanic   ○ = partial / variant
```

---

## Design Lessons for 2Rooms

Mapping research to your stated concept (Secret Service / Rebellion, President / Bomb, 2 rooms, 3 rounds, hostage trades):

### Keep (proven fun)

1. **Physical separation** — Creates two parallel social ecosystems; returning hostages are the only cross-room intel channel.
2. **Shrinking timer** — Forces escalating commitment each round.
3. **Leader-controlled exchange** — Gives agency and negotiable power structure in each room.
4. **Simple end-state win check** — Easy to explain, dramatic reveal.
5. **Lying encouraged** — Low rules overhead, high social depth.

### Consider for your two versions

| Version axis | Option A (closer to 2RaaB) | Option B ( remix ) |
|--------------|---------------------------|---------------------|
| **Roles** | Minimal — President, Bomb, team cards | Add 2–4 powered roles per team (Doctor-style secondary objectives) |
| **Rounds** | 3 rounds, fixed hostage table | 4–5 rounds OR variable hostage counts based on intel |
| **Information** | Card/color share only | + limited cross-room messages (1 per round?) |
| **Neutrals** | None (even teams) | Gambler-style predictor or journalist who wins on correct call |
| **Win condition** | Co-location only | + assassination attempt round OR policy track in each room |

### Pitfalls from research

- **Small groups (≤10):** Color-only reveals break deduction — require full card share or hide colors entirely.
- **Odd player counts:** Use neutral Gambler or bury a card with backup roles (President's Daughter / Martyr pattern).
- **Leader stagnation:** Allow usurpation votes so rooms can adapt.
- **Final round guessing:** Security/tackle-style powers prevent pure hostage-count meta.
- **Runaway room meta:** If one room solves identity early, returning hostages must carry enough uncertainty.

### Role design prompts (from 2RaaB advanced + other games)

| Role concept | Source inspiration | Possible behavior |
|--------------|-------------------|-------------------|
| **Handler** | Merlin / Spy | Knows one enemy identity but must stay hidden |
| **Bodyguard** | Crossfire Bodyguard | Can "block" one hostage selection per game |
| **Double agent** | Mordred / Secret Hitler Hitler | Appears as opposite team on share |
| **Courier** | Hostage intel | May reveal one fact from other room after exchange |
| **Demolitionist** | Bomber backup (Martyr) | Wins if in room when bomb detonates regardless of President |
| **Protector** | Doctor | Must meet President before final round |
| **Saboteur** | Hail Hydra | Can swap one hostage nomination secretly |
| **Whistleblower** | Salem Constable | One-time protection from forced exchange |

---

## Sources

- [Two Rooms and a Boom — Tuesday Knight Games](https://www.tuesdayknightgames.com/products/two-rooms-and-a-boom)
- [Two Rooms and a Boom Rulebook v3 (PDF)](https://www.playkaboom.com/TwoRooms_Rulebook_v3.pdf)
- [UltraBoardGames — Two Rooms and a Boom](https://ultraboardgames.com/two-rooms-and-a-boom/game-rules.php)
- [BoardGameGeek — Two Rooms and a Boom](https://boardgamegeek.com/boardgame/134352/two-rooms-and-a-boom)
- [BoardGameGeek — Social Deduction Games GeekList](https://boardgamegeek.com/geeklist/181549/social-deduction-games)
- [UltraBoardGames — TimeBomb](https://www.ultraboardgames.com/timebomb/game-rules.php)
- [Secret Hitler Rules (PDF)](https://www.secrethitler.com/assets/Secret_Hitler_Rules.pdf)
- [Blood on the Clocktower Wiki](https://wiki.bloodontheclocktower.com/)
- [Wikipedia — Blood on the Clocktower](https://en.wikipedia.org/wiki/Blood_on_the_Clocktower)
- [Plaid Hat Games — Crossfire](https://www.plaidhatgames.com/board-games/crossfire/)
- [Wikipedia — Feed the Kraken](https://en.wikipedia.org/wiki/Feed_the_Kraken)
- [UltraBoardGames — Hail Hydra](https://www.ultraboardgames.com/hail-hydra/game-rules.php)
- [UltraBoardGames — Spyfall](https://www.ultraboardgames.com/spyfall/game-rules.php)
- [Wikipedia — The Chameleon](https://en.wikipedia.org/wiki/The_Chameleon_(party_game))
- [Grey Fox Games — Deception: Murder in Hong Kong](https://greyfoxgames.com/products/deception-murder-in-hong-kong)
- [Facade Games — Salem 1692](https://facadegames.com/products/salem-1692)
- [Magic Wiki — Ravnica Inquisition](https://mtg.wiki/page/Ravnica_Inquisition)
- [Zatu — Two Rooms and a Boom Review](https://zatu.com/en-us/blogs/reviews/two-rooms-and-a-boom-review-party-game-tension-at-its-finest)

---

*Last updated: August 2026 — for 2Rooms project design reference.*
