# SmartChess: The Chess AI That Learns From Every Player

## Project Structure

- `frontend/` - Next.js/React web app
- `backend/` - FastAPI backend (API + game logic)
- `engine/` - Chess AI inference server
- `training/` - Model training pipeline
- `data/` - Datasets and processed data
- `models/` - Saved model weights
- `scripts/` - Utility scripts
- `infra/` - Deployment & cloud configs
- `docs/` - Documentation
- `tests/` - Unit & integration tests

## Quick Start

1. Clone repo
2. Set up `.env`
3. Run `docker-compose up`

## Features

- Web chess game
- AI that learns from users
- Scalable for cloud and local GPU
- Continuous training pipeline

## Development Order

1. Backend + Frontend basic game
2. Engine integration
3. Database storage
4. Training pipeline
5. Deployment

---

## ✨ What Makes SmartChess Unique?

Unlike traditional chess sites where the bot always plays the same way, SmartChess is built to **constantly improve**:

- Learns from real human decisions across thousands of games
- Uses Stockfish to evaluate every move and understand accuracy
- Adapts its style and difficulty based on the opponent
- Continuously updates its “global brain” for all players

Every player contributes to the intelligence of the system — whether they win or lose.

---

## 🎮 How It Works (Simple for Players)

1. Open the website
2. Start playing — no login required
3. The AI adapts to your strength during the match
4. Your moves help train the engine behind the scenes

You play chess.  
The AI plays you — and learns from you.

---

## 🧠 How It Works (Technical Overview)

SmartChess combines three data sources to teach its AI:

| Data Source | Purpose |
|------------|----------|
| Human games | Strategy, psychology, real-world gameplay |
| Stockfish evaluations | Tactical correctness and precision |
| Model self-play (future) | Creativity and long-term strength |

Each move played on the website is:

1. Logged anonymously
2. Evaluated by Stockfish in the background
3. Added to a growing training dataset
4. Used to update the machine learning model

As more people play, the AI becomes stronger — **automatically.**

---

## 🚀 Current Features

- Play vs AI instantly — no signup
- Responsive chessboard with drag-and-drop moves
- Stockfish-powered decision making
- Anonymous player identification via localStorage
- Adaptive difficulty based on performance
- Automatic game and move logging
- Real-time database for scalable data storage

---

## 🔮 Upcoming Features

- First neural-network inference engine (replacing Stockfish)
- Real-time model updates as new training completes
- Public leaderboard of “feature unlocks” achieved by the community
- Personalized coaching from the AI based on your weaknesses
- Distributed volunteer self-play training (like Leela Zero)

---

## 🔐 Privacy

SmartChess protects user anonymity:

- No login
- No personal information stored
- Only an anonymous, locally-generated UUID is used to identify playing patterns
- All data is used strictly to improve the chess engine

---

## 🏗 Tech Stack

| Layer | Technology |
|-------|------------|
| Client | JavaScript, chess.js, chessboard.js, Stockfish WASM |
| Server | Node.js + Express |
| Database | PostgreSQL / Supabase |
| Worker | Stockfish batch evaluator |
| AI (future) | PyTorch + FastAPI inference server |

---

## 🧩 Want to Contribute?

SmartChess welcomes:

- Frontend/UI improvements
- Engine and AI research
- Training optimizations
- Bug fixes / issue reports
- Deployment support

PRs and discussions are encouraged.

---

## ⭐ Acknowledgements

This project stands on the shoulders of giants:

- Stockfish
- chess.js
- chessboard.js
- PostgreSQL / Supabase
- PyTorch
- FastAPI

And of course — the players who teach the AI.

---

## 🥇 Goal of the Project

To become:
> **the strongest anti-human chess AI ever built — trained by humans, not against them.**

Every game matters.  
Every player matters.  
Welcome to the future of chess.
