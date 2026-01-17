# ⛓️ Word Chain 
Word chain is an interactive, turn-based game built using **n8n**, a Gemini 3-Flash based **AI Agent**, and deterministic game logic. Players must submit words that begin with the last letter of the previous word for 10 rounds.

## How the Game Works
### Game Flow
1. The user starts a game using a command:
```
start easy
start medium
start hard
```
2. The system prompts the user for a `<username>` for the leaderboard.
3. The AI then generates the first word.
4. The player and AI alternate turns for **10 rounds**.
5. Each round:
	- the User submits a word.
	- the AI validates the word and responds with feedback.
	- points are awarded based on deterministic rules, not by the AI.
6. After round 10, the game ends and results are saved.
### Game Rules
- Words cannot be repeated
- Each word must begin with the last letter of the previous word
- The AI never cheats or reuses words.
- Invalid words still advance the round.
- Scoring is handled deterministically, not by the AI.
### Difficulty Modes
| Mode   | Rules                                               |
| ------ | --------------------------------------------------- |
| Easy   | 4 - 6 letter words                                  |
| Medium | 6 - 8 letter words                                  |
| Hard   | 8 - 12 letter words AND must end with Q, X, Z, or J |
### Points Scoring
Points are calculated deterministically after each round:
- Valid word: +10 points
- Creative word: +5 points
- Length bonus: +1 point per letter beyond 5
- Invalid word: +0 points

The round counter always increases, regardless of validity.
### Game Completion
A game is considered `completed` when:
- `round = 10`
- `ongoing = false`

At completion:
- Final game data is saved
- Player statistics is updated
- Leaderboard may be updated if the score qualifies
- The game state is wiped

---
## Leaderboard
- Stores the **top 5 highest scores**
- Updated ONLY if a completed game's score exceeds existing entries.
- Each entry contains:
```
game_id
username
score	
```

---
## Player Statistics
Each player has persistent stats:
- Total games played
- Best score
- Average score
- Total wins
- Current win streak

Statistics are only updated when a game *completes*.

---
## AI Agent Responsibilities
The AI agent is strictly responsible for:
- Validating words
- Judging creativity
- Generating natural, fun responses

The AI does not:
- Track scores
- Control game state
- Decide round progression

All game logic is handled deterministically via code.

---
## Architecture Overview
### Key Concepts
- Deterministic command routing (`start`, `leaderboard`, `stats`, `help`, `quit`)
- Persistent game state stored in Data Tables
- AI output parsed and validated before use
- Clear separation between:
	- Game Logic
	- AI reasoning
	- Persistence
### Key Data Tables
**Games**
Stores completed Game results

**Sessions**
Tracks in-progress game state

**Player Stats**
Stores Aggregated player statistics

**Leaderboard**
Stores top 5 game scores

---
## Commands
| Command            | Description                    |
| ------------------ | ------------------------------ |
| `start easy`       | Start a new game (easy mode)   |
| `start medium`     | Start a new game (medium mode) |
| `start hard`       | Start a new game (hard mode)   |
| `stats <username>` | View another player's stats    |
| `leaderboard`      | View top scores                |
| `help`             | Show available commands        |
| `quit`             | Exit the game                  |

---
## Tech Stack
- **n8n**  - Workflow orchestration
- **JavaScript (code nodes)** - Game logic and parsing
- **AI Agent (Gemini 3-Flash)** - Word Validation and responses
- **Data Tables** - Persistence