---
already_read: false
date: '2024-07-10'
link: https://marc.ai/probabilistic-chess.html
read_priority: 1
relevance: 0
source: null
tags:
- Development_tool
type: Content
upload_date: '2024-07-10'
---

https://marc.ai/probabilistic-chess.html

## Summary

Probabilistic Chess is a new variant of chess that introduces success probabilities to each move, blending strategy and unpredictability. Key rules include:

- **Movement Probability**: Each square has a success probability, determined by a dice roll.
- **Winning Condition**: Capturing the opponent's king wins the game, but checkmate doesn't guarantee a win.
- **All Games End in a Win**: Stalemates are impossible due to the probabilistic nature of the board.

Variants of the game include different rules for king moves to balance gameplay. The game is implemented using HTML, CSS, and JavaScript, with a chess AI that combines chess.js and stockfish.js. The AI uses an alpha-beta search algorithm with expectation-maximization to consider board probabilities. The game is in an experimental 'alpha' version, with ongoing development and feedback welcome. The project was created by Marc Stogaitis and Guy Stogaitis, inspired by Cameron Sun’s probabilistic tic-tac-toe.

## Links

- [Marc Stogaitis's Personal Website](https://marc.ai/) : Marc Stogaitis's personal website, showcasing various projects and research.
- [Probabilistic Chess Game](https://marc.ai/probchess) : The main page for the Probabilistic Chess game, where you can play and learn more about the rules and variants.


## Topics

![[topics/Library/stockfish js]]

![[topics/Library/chess js]]

![[topics/Concept/Probabilistic Chess]]

![[topics/Concept/Expectation Maximization EM Algorithm]]

![[topics/Concept/Alpha Beta Search Algorithm]]