# Maze Runner v2

A randomly generated maze-navigation game with difficulty levels, minimap, and solution hints.

## Features
- Recursive backtracking maze generation (guaranteed solvable)
- 3 difficulty levels: Easy (15x15), Medium (21x21), Hard (31x31)
- Real-time minimap showing player position and visited paths
- Move counter and rising difficulty per level
- Solution toggle overlay
- Smooth player animation
- Win celebration with particles
- MM:SS timer per game
- Difficulty selector dropdown

## How to Play
- Use **arrow keys** or **WASD** to move the red player
- Reach the **yellow endpoint**
- Toggle **?** button to see/hide solution path
- Click **Next Level** for a larger maze

## Tech
- HTML5 Canvas (dual canvas: maze + minimap)
- Recursive backtracking algorithm
- Vanilla JavaScript
- No dependencies

## Local
```
http://localhost/maze-runner
```

## License
MIT