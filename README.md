# Chess Engine

A chess engine written in C++ that runs in the terminal. Built on top of bitboard architecture with magic number move generation and a minimax AI with alpha-beta pruning.

## What I Learned

- **Bitboards** — representing the entire board state using twelve 64-bit integers (`uint64_t`), one per piece type. Each bit maps to a square on the 8×8 board, making board operations extremely fast using bitwise operators.
- **Magic Number Hashing** — a perfect hashing technique for slider pieces (bishops, rooks, queens) that maps board occupancy to a pre-generated move lookup table in O(1) time.
- **Pre-generated Move Tables** — all possible moves are calculated once at startup and stored in memory, avoiding redundant computation during gameplay.
- **Minimax with Alpha-Beta Pruning** — the AI searches ahead up to 8 moves, evaluating positions based on material value and piece mobility. Alpha-beta pruning cuts branches that cannot affect the final decision, dramatically reducing computation.

## How to Build and Run

**Requirements:** g++ with C++17 support

```bash
cd ChessConsole
g++ -O2 -std=c++17 *.cpp -o chess
./chess
```

## How to Play

Enter moves as start square + end square in lowercase, no spaces: