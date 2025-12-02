= befunge-snake  
*a minimal Snake-like game in Befunge-93*

== Overview
`snake.b93` is a **turn-based** approximation of the classic Snake game, implemented within the severe constraints of **Befunge-93**—an esoteric, stack-based, two-dimensional programming language.

Due to Befunge-93’s limitations (no dynamic memory, no true randomness, no real-time I/O), this is **not a full Snake implementation**. Instead, it simulates core mechanics using the playfield as a 10×10 grid.

== Features
- 10×10 ASCII board with wall boundaries (`X`)
- Player-controlled head (`@`) moved with **W/A/S/D**
- Food item (`*`) spawns in a deterministic pattern
- **Wall collision detection** → "GAME OVER"
- Turn-based: one move per keypress

== Limitations
- ❌ No growing snake (only head is tracked)
- ❌ No self-collision (no body stored)
- ❌ No real-time movement or auto-tick
- ❌ Food placement is pseudo-random (cycle-based)

> **Why?** Befunge-93 has no arrays, no heap, and only a single stack—making variable-length snake storage impossible.

== Controls
- `W` — move up  
- `A` — move left  
- `S` — move down  
- `D` — move right  
- Any other key — exit

== How to Run
Use a Befunge-93 interpreter that supports immediate (unbuffered) input:

[source,bash]
----
# With PyFunge (recommended)
pip install pyfunge
pyfunge snake.b93

# Online
# Paste into https://4matsar.com/befunge/ or https://befunge-93.herokuapp.com/
----

> 💡 Press a movement key to advance one step. The game checks for wall collisions after each move.

== License
Public domain. Use, modify, and share freely.
