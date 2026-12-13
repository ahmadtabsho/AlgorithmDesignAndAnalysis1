# Treasure Island: Pathfinding in C++

A treasure hunt simulation on a 25×25 grid, written in C++ with hand-built data structures (no STL containers). Four hunters each find a path to the treasure, collect their own type of reward on the way, and are ranked by score.

Coursework for **Algorithm Design and Analysis** (Quiz 1), Computer Engineering, Harran University, Fall 2022–2023.

## How it works

1. The map is read from `Ada.txt`. `0` is a wall, `1` is a path, `P1`–`P4` are the hunters and `E` is the treasure.
2. Walkable cells become nodes in an adjacency-list graph.
3. Each hunter's path to the treasure is found with **depth-first search**.
4. Each hunter earns points only for their own reward type. The hunter with the fewest steps gets 15 bonus points.
5. Hunters are sorted by steps and by score, and the winner is written to `sonuc.txt`.

| Hunter | Reward letter |
|--------|---------------|
| P1 | `Y` |
| P2 | `Z` |
| P3 | `S` |
| P4 | `P` |

## Files

| File | Purpose |
|------|---------|
| `main.cpp` | Reads the map, builds the graph, runs the hunters, writes the results |
| `Graph.h/.cpp` | Adjacency-list graph and DFS path search |
| `Prate.h/.cpp` | A hunter: path, steps and score |
| `List.h/.cpp`, `Node.h`, `Stack.h/.cpp` | Templated linked list and stack |
| `Ada.txt` | Input map |
| `Algoritma Tasarımı ve Analizi Ödev1_2022.pdf` | Assignment brief (Turkish) |

## Build

```bash
g++ main.cpp -o treasure
./treasure
```

Compile only `main.cpp`; it includes the other source files. Run the program from the folder that contains `Ada.txt`.

## Known issue

`List::operator=` in `List.cpp` has no `return` statement. Recent GCC versions turn this into a crash at run time. Changing its body to `return assign(rhs);` fixes that function.
