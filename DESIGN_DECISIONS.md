## Design Principals
1. Determinism First
	All routing, scoring, persistence, and state transitions must be deterministic and reproducible. The same input and game state must always yield the same output, independent of AI.
2. Strict separation 
	- Deterministic logic handles routing scoring, validation rules, persistence, and state transition
	- AI is limited to only:
		- Word validation feedback
		- Creativity judgement
		- Natural language response generation
3. AI does NOT do the following:
	- Track rounds
	- Manage scores
	- Decide when a game starts or ends
	- Mutate persistent state
	This prevents hallucinations and ensures correct responses
 ---
## Modules
Before conception of any nodes or code within the workflow, I decided to conceptualize some logical modules with individual objectives. As I continued to fine-tune the process, more modules were required to better accommodate certain edge cases and persistence.

### Persistence
![[Pasted image 20260111220956.png]]
#### Objective
Ensures that all relevant data is persisted across user messages so the workflow remains stateless between messages.

#### Responsibilities
- Retrieves ongoing game states in Session
- Then hydrates the current game state with the retrieved game state

### Simple Command Router
![[Pasted image 20260111220624.png]]
#### Objective
Classify user input deterministically before any AI interaction occurs.

#### Responsibilities 
1. Identify valid commands: `play [easy|medium|hard]`, `stats <username>`, `leaderboard`, `quit`. 
2. Every other message is classified as a `message`.
3. Then populate a normalized `route` property with `play`, `stats`, `stats`, `message` or `quit`.
4. Handle edge cases:
	1. inputting similar sounding commands (Aliases e.g. `lb` for leaderboard)
	2. Missing arguments (e.g. `stats` without a username, `start` without a `<difficulty>`)
	3. requesting for `stats` of a user that doesn't exist (e.g. `stats <unknown_user>`)
	4. quitting when a game isn't ongoing 
	5. commands issued when a game is ongoing
5. Prevent illegal state transitions:
	1. Commands are blocked during gameplay
	2. Initiate a game ONLY when a user starts a game AND provides a `<username>` in the follow up message after being prompted

### State Management

![[Pasted image 20260111170304.png]]
#### Objective
Maintain and transition the game state deterministically across turns.

**Core State Fields**
- `game_id`
- `username`
- `round`
- `score`
- `difficulty`
- `ongoing`
- `pending_difficulty`
- `awaiting_username`
- `gameOver`

#### Responsibilities
- Initialise a default game state within the Session
- transition between phases: 
	- CHAT → USERNAME → PLAY

### Game State
![[Pasted image 20260111220719.png]]
#### Objective
Generate engaging, human-like responses constrained by deterministic rules

#### Responsibilities
- Structure the user prompt with a mode: CHAT / USERNAME / PLAY
- AI Agent does the following:
	- Validate whether a word follows game rules
	- Judge creativity
	- Generate friendly natural responses
	- Output JSON response following a strict schema:	
	```
	  json
	  {
		  "isValid": boolean,
		  "isCreative": boolean,
		  "output": string
	  }
	```
- Scoring a word based on AI output and deterministic rules.

### Save Game

![[Pasted image 20260111220827.png]]
#### Objective
After every word the game state and session is saved for persistent retrieval between messages.

### Complete Game
![[Pasted image 20260111220758.png]]
#### Objective
The final game state, player stats and leaderboard is updated.
#### Responsibilities
##### Final Game State
+ Is triggered when `round` reaches 10
+ The final game data is saved:
	+ `game_id`
	+ `username`
	+ `difficulty`
	+ `score`
	+ `outcome`
	+ `timestamp`
##### Leaderboard
+ The leaderboard is conditionally saved.
+ only if the final score is more than any of the entries.
+ A leaderboard data table is queried rather than querying the entire games table for top 5 performing games.
##### Player Stats
+ The players stats is conditionally updated
+ `total_games` always increments by 1
+ `best_score` is updated if  `score > best_score`
+ `total_wins` is dependent on `outcome` of the game
+ `avg` is always recalculated in-line with the number of games and score
+ `streak` increments by 1 if the game outcome is completed and resets to 0 if incomplete.

---

## Summary
The architectural design of the workflow places emphasis on:
+ Determinism over improvisation
+ Explicit state transitions
+ Minimal AI Authority
+ Robust handling of edge cases

By separating deterministic logic from AI reasoning, the system can achieve both correctness and engaging gameplay, while remaining resilient to malformed inputs and AI inconsistencies.