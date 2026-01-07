# Rock-Paper-Scissors-Plus Game Referee - Complete Deliverable

## Project Structure

```
a:\rock-paper\
├── game_referee.py      # Main implementation (280 lines)
├── README.md            # Documentation (7 KB)
├── sample_run.txt       # Sample transcripts (6 KB)
└── requirements.txt     # Dependencies
```

---

## Quick Start

```bash
cd a:\rock-paper
python game_referee.py
```

**No installation required** - runs with Python standard library only!

---

## Implementation Highlights

### State Model
```python
{
  "round": 0,
  "max_rounds": 3,
  "user_score": 0,
  "bot_score": 0,
  "user_bomb_used": False,
  "bot_bomb_used": False,
  "rounds": [...]
}
```

### Three Required Tools

1. **validate_move** - Intent Understanding
   - Normalizes input (case-insensitive, synonyms)
   - Validates bomb availability
   - Returns: `{"move": "rock"|...|"invalid", "reason": str}`

2. **resolve_round** - Game Logic
   - Implements all game rules
   - Determines winner
   - Returns: `{"winner": "user"|"bot"|"draw", "explanation": str}`

3. **update_game_state** - State Management
   - Updates scores, round counter
   - Tracks bomb usage
   - Maintains round history

### Architecture

```
User Input → validate_move → resolve_round → update_game_state → Response
   ↓              ↓                ↓                ↓              ↓
Intent      Normalization    Win/Loss        State Update    Structured
                             Determination                    Output
```

---

## Requirements Verification

### Game Rules ✅
- [x] Best of 3 rounds (auto-ends)
- [x] Moves: rock, paper, scissors, bomb
- [x] Bomb beats all; bomb vs bomb = draw
- [x] Bomb once per player
- [x] Invalid input wastes round
- [x] Strict 3-round limit

### Bot Responsibilities ✅
- [x] Rules in ≤5 lines
- [x] Validates input
- [x] Explains outcomes
- [x] Tracks scores
- [x] Auto-ends with result
- [x] Graceful error handling

### Technical ✅
- [x] Python implementation
- [x] ADK architecture (tools, state, structured outputs)
- [x] Three explicit tools
- [x] State persistence
- [x] Minimal dependencies

### Architecture ✅
- [x] Intent understanding (validate_move)
- [x] Game logic (resolve_round)
- [x] Response generation (structured outputs)
- [x] Tool-based state management

---

## Sample Interaction

```
🎮 ROCK-PAPER-SCISSORS-PLUS 🎮
Best of 3 rounds. Moves: rock, paper, scissors, bomb.
Bomb beats all but can only be used ONCE per game.

ROUND 1/3
💣 Your bomb is available!
Your move: rock

--- Round 1 Result ---
Your move: rock
Bot's move: scissors
Winner: user
Explanation: Rock crushes scissors!
Score - You: 1 | Bot: 0

[Structured Output]: {
  "round_number": 1,
  "user_move": "rock",
  "bot_move": "scissors",
  "winner": "user",
  "scores": {"user": 1, "bot": 0}
}
```

---

## Files Overview

### [game_referee.py](file:///a:/rock-paper/game_referee.py)
Complete implementation with:
- State model (lines 20-30)
- validate_move tool (lines 40-70)
- resolve_round tool (lines 80-130)
- update_game_state tool (lines 140-170)
- Bot move selection (lines 180-200)
- Game loop (lines 210-280)

### [README.md](file:///a:/rock-paper/README.md)
Comprehensive documentation:
- State model explanation
- Agent and tool design
- State persistence approach
- Tradeoffs and improvements
- Installation and usage

### [sample_run.txt](file:///a:/rock-paper/sample_run.txt)
Two complete game transcripts demonstrating:
- Normal moves
- Bomb usage
- Invalid input handling
- Final results

---

## Key Features

✨ **Clean Architecture**: Clear separation of intent, logic, and response
✨ **Tool-Based**: All validation and state changes via explicit tools
✨ **Structured Outputs**: JSON data + human-readable summaries
✨ **State Persistence**: Complete game state tracked across turns
✨ **Error Handling**: Invalid inputs handled gracefully
✨ **ADK Principles**: Demonstrates agent, tools, and structured outputs

---

## Testing Results

✅ Normal gameplay flow
✅ Bomb usage constraints
✅ Invalid input handling
✅ 3-round limit enforcement
✅ Correct scoring
✅ Structured outputs
✅ State persistence

---

## Ready to Use!

The implementation is complete, tested, and ready to run. All requirements met with clean, maintainable code demonstrating proper ADK architectural patterns.
