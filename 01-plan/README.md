# Nightfall RPG — Planning Pack

**Studio:** Ember Interactive  
**Slogan:** Adventure never sleeps.  
**Game:** Nightfall RPG  
**Audience:** All ages  
**Platform:** PC (Windows)  
**Visual style:** Pixel art  
**Genre:** Idle RPG

## Studio identity

The Ember logo concept is a simple, glowing orange pixel-art flame on a dark background. It represents creativity, energy, and adventure.

## One-page game idea sheet

### Player activity
Players level up their character, improve stats, collect gold and equipment, gather magical runes, develop a Rune Skill Tree build, and challenge bosses with keyboard quick-time events (QTEs).

### Main goal
Grow stronger through active and idle progression, then defeat increasingly challenging bosses.

### Why it is fun
- Players can make progress during short sessions or while away from the game.
- Gold, equipment, and runes provide different progression goals.
- The day/night system changes the challenge and reward balance.
- Boss QTEs give players an active challenge and a guaranteed special reward.

### Real-world day/night system
Players enter their current local time and where they are in the world to simulate their local day/night cycle. Daytime uses the normal gameplay balance. Nighttime is more difficult and offers greater rewards. The setup and time-zone rules will need clear instructions and testing.

### Offline progress
The game records progress for up to 24 hours after logout. On return, players collect the rewards earned during that offline period. Offline rewards can include random rune drops.

## Signature system: Rune Skill Tree

Runes are collectible items used to unlock and improve nodes in a branching skill tree. The initial branches are:

- **Flame (offense):** Improves attack power and offensive abilities.
- **Guardian (defense):** Improves defensive abilities and survivability.
- **Nature (progression):** Improves idle rewards and resource collection.

### Rune sources and boss rewards
- Active gameplay can award random runes.
- Offline progress can award random runes.
- Every boss victory guarantees that boss's associated rune.
- A boss victory also has a chance to award additional random runes.

### Duplicate runes and upgrades
A duplicate rune is consumed to upgrade the matching rune. Rune levels have no fixed maximum. The number of duplicate copies required increases with each upgrade. Exact costs and the strength of each upgrade are tuning decisions for playtesting. Unlimited levels must not make challenges trivial; effects and progression should be balanced over time.

## Game comparisons

| Game | What the team is learning from it | Nightfall RPG's own direction |
|---|---|---|
| MapleStory | Pixel-art presentation and RPG gameplay | A pixel-art idle RPG with its own real-world day/night and rune progression systems |
| Auto Battles Online | Customization, collectible items, and weapons | Equipment collection combined with a branching Rune Skill Tree |
| Legend of Slime | Gold collection and spending currency on skills and stats | Gold upgrades alongside rune-based ability progression and boss-specific rune rewards |

Nightfall RPG's intended distinguishing feature is the combination of its simulated local day/night cycle, 24-hour offline progress, active boss QTEs, and the Rune Skill Tree with guaranteed boss-specific rune rewards.

## Player profiles

### 1. The Casual Adventurer
- **Playing style:** Short, occasional sessions.
- **Enjoys:** Collecting offline rewards and making gradual progress.
- **Wants:** Easy-to-understand gameplay without needing to play constantly.
- **Appealing features:** Up to 24-hour offline progress and reward collection.

### 2. The Dedicated RPG Player
- **Playing style:** Longer, more frequent sessions.
- **Enjoys:** Character customization, equipment, upgrades, and boss challenges.
- **Wants:** Challenging progression and meaningful rewards.
- **Appealing features:** Nighttime challenges, boss QTEs, equipment, and rune builds.

## Feature priorities

### Five must-have features
1. Character leveling, stat upgrades, and the Rune Skill Tree.
2. Up to 24-hour offline progress and reward collection, including possible random rune drops.
3. Real-world day/night system.
4. Boss fights with keyboard QTEs; each boss guarantees its associated rune, with a chance for additional random runes.
5. Gold currency and equipment collection.

### Three later features
1. More playable character customization.
2. Additional boss types and areas.
3. More equipment, weapons, and collectible items.

### Two cuts
1. Multiplayer and player-versus-player battles.
2. A large open-world exploration system.

## Three-moment storyboard

| Moment | Player action | Player choice | Result |
|---|---|---|---|
| Opening | Opens the game and enters the world | Begin the adventure | Starts character progression and resource collection |
| Normal play | Defeats enemies, earns gold, and collects possible rune drops | Spend gold on stats/equipment or use runes on a skill-tree branch | Character becomes stronger and develops a chosen build |
| Exciting moment | Faces an unlocked boss and completes keyboard QTEs | Attempt the boss challenge | Earns the boss-specific rune guaranteed, with a chance for bonus random runes |

## Eight studio jobs

| Job | Responsibility |
|---|---|
| Producer | Organizes the project, schedule, and release |
| Game Designer | Designs gameplay, progression, balance, and systems |
| Programmer | Builds game systems and integrates features |
| Artist | Creates pixel art, animations, and interface art |
| Sound Designer | Creates music and sound effects |
| QA Tester | Tests the game and reports bugs |
| Marketing | Prepares promotional materials and shares the game |
| Community Manager | Communicates with players and helps with player support |

One person may handle more than one role in a small studio.

## 12-task work board

| Stage | Task | Main job |
|---|---|---|
| **Try it** | 1. Prototype a short boss QTE encounter | Game Designer |
| **Try it** | 2. Test the local day/night setup and time rules | Programmer |
| **Try it** | 3. Prototype rune drops from active and offline rewards | Programmer |
| **Make it** | 4. Build character leveling, stats, and gold upgrades | Programmer |
| **Make it** | 5. Build the Rune Skill Tree, rune inventory, and duplicate upgrades | Programmer |
| **Make it** | 6. Implement boss QTEs and guaranteed boss-specific rune rewards | Programmer |
| **Test it** | 7. Balance day/night difficulty and rewards | Game Designer |
| **Test it** | 8. Test offline progress limits and reward calculations | QA Tester |
| **Test it** | 9. Test rune drop rates, duplicate costs, and skill effects | QA Tester |
| **Release it** | 10. Finalize pixel art, animations, and user interface | Artist |
| **Release it** | 11. Prepare promotional materials | Marketing |
| **Release it** | 12. Coordinate release and prepare player support | Producer |

**Supporting roles:** The Sound Designer supplies audio during making and polish; the Community Manager prepares player-facing information and supports players after release. The Producer coordinates work across all four stages.

## Chosen improvement: Make the game more distinctive

**Weakness identified:** The original plan risked feeling too similar to other idle RPGs because leveling, gold, equipment, and idle rewards are common genre features.

**Improvement chosen:** Add a Rune Skill Tree with three initial branches (Flame, Guardian, Nature), random rune drops from active and offline rewards, guaranteed boss-specific rune rewards, a chance of extra random boss runes, and duplicate runes that upgrade the matching rune with increasingly expensive costs and no fixed maximum level.

**Why this helps:** Runes give players a recognizable long-term progression system and a reason to revisit bosses. The boss-specific guaranteed reward makes each boss meaningful, while random drops add variety. The system also serves both casual players (offline rune chances) and dedicated players (active farming and build development).

**Design risk to test:** Unlimited rune levels and increasing duplicate costs need careful balancing. Playtests should check that progress remains rewarding without making bosses and other challenges trivial.
