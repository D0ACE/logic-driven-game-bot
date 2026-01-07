# Rock-Paper-Scissors-Plus Game Referee

A minimal Python chatbot that referees a 3-round Rock-Paper-Scissors-Plus game using Google ADK primitives for agents, tools, and structured outputs.

## Overview

This implementation demonstrates a clean separation of concerns:
- **Intent Understanding**: Input validation and normalization
- **Game Logic**: Rule enforcement and winner determination
- **Response Generation**: Structured outputs with human-readable summaries
- **State Management**: Persistent game state across turns

## State Model

The game state is represented as a JSON dictionary with the following fields:

```python
{
  "round": 0,                    # Current round number (0-3)
  "max_rounds": 3,               # Total rounds in game
  "user_score": 0,               # User's cumulative score
  "bot_score": 0,                # Bot's cumulative score
  "user_bomb_used": False,       # Whether user has used bomb
  "bot_bomb_used": False,        # Whether bot has used bomb
  "rounds": [                    # History of all rounds
    {
      "round": 1,
      "user_move": "rock",
      "bot_move": "scissors",
      "winner": "user",
      "explanation": "Rock crushes scissors!"
    }
  ]
}
```

### Field Meanings

- **round**: Tracks current round (increments after each turn)
- **max_rounds**: Enforces 3-round limit
- **user_score / bot_score**: Win counters for final result
- **user_bomb_used / bot_bomb_used**: Enforces one-bomb-per-player constraint
- **rounds**: Complete game history for transparency and debugging

## Agent and Tool Design

### Architecture

The implementation follows a **tool-based architecture** where all state mutations and validations happen through explicit tool functions:

```
User Input → validate_move (Intent) → resolve_round (Logic) → update_game_state (State) → Response
```

### Tools

#### 1. `validate_move(user_input: str, state: dict) → dict`
**Responsibility**: Intent Understanding
- Normalizes input (case-insensitive, handles synonyms like "r" → "rock")
- Validates move legality (checks bomb availability)
- Returns: `{"move": "rock"|"paper"|"scissors"|"bomb"|"invalid", "reason": str}`

#### 2. `resolve_round(user_move: str, bot_move: str, state: dict) → dict`
**Responsibility**: Game Logic
- Implements game rules:
  - Bomb beats all other moves
  - Bomb vs bomb → draw
  - Standard RPS: rock > scissors > paper > rock
  - Invalid move → bot wins (forfeit)
- Returns: `{"winner": "user"|"bot"|"draw", "explanation": str}`

#### 3. `update_game_state(round_result: dict, state: dict) → dict`
**Responsibility**: State Management
- Increments round counter
- Updates scores based on winner
- Marks bomb usage flags
- Appends round to history
- Returns: Updated state dictionary

### State Persistence

**Current Implementation**: State is maintained as a Python dictionary passed through the game loop. Each tool receives and returns state explicitly.

**ADK Integration Note**: In a full ADK agent deployment, state would persist via:
- Agent conversation context/memory
- Tool-managed state storage
- Session-based state retention across API calls

This implementation uses explicit state passing to demonstrate the state model clearly while remaining compatible with ADK agent wrappers.

## Invalid Input Handling

**Design Decision**: Invalid inputs are treated as **forfeited rounds**.

- The round counter increments (wastes the round)
- Bot wins that round by default
- User is shown a clear error message explaining why
- Game continues to next round

This ensures:
- No crashes or dead ends
- Clear feedback to user
- Strict 3-round enforcement


## Installation and Usage

### Prerequisites

- Python 3.8 or higher
- Google ADK (google-genai package)

### Installation

```bash
# Install dependencies
pip install google-genai

# Or if using requirements.txt
pip install -r requirements.txt
```

### Running the Game

```bash
# Navigate to project directory
cd a:\rock-paper

# Run the game
python game_referee.py
```

### Gameplay

1. Read the rules displayed at start (≤5 lines)
2. Enter your move when prompted: `rock`, `paper`, `scissors`, or `bomb`
3. View round results with structured JSON output
4. Play all 3 rounds
5. See final winner announcement

### Valid Inputs

- **Full names**: `rock`, `paper`, `scissors`, `bomb`
- **Shortcuts**: `r`, `p`, `s`, `b`
- **Case-insensitive**: `ROCK`, `Rock`, `rock` all work

## Project Structure

```
a:\rock-paper\
├── game_referee.py      # Main game implementation
├── README.md            # This file
└── sample_run.txt       # Example interaction transcript
```

## Technical Details

### Dependencies

- `google-genai`: Google ADK for agents and tools
- `random`: Bot move selection
- `json`: Structured output formatting
- `typing`: Type hints for clarity


### Testing

Manual testing covers:
- ✅ Normal RPS moves
- ✅ Bomb usage (user and bot)
- ✅ Bomb usage constraints (one per player)
- ✅ Invalid input handling
- ✅ 3-round limit enforcement
- ✅ Correct scoring and winner determination
- ✅ Structured output generation

## Author
Abhishek Ramamurthy Rattihalli