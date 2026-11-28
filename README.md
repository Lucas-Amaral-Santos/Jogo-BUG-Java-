# BUG — an arcade game in Java

A small arcade game written in **Java** with the **JPlay** 2D game library, built as an
object-oriented programming (OOP) project during my Computer Science degree at Universidade Federal Fluminense (UFF).

You are the **system administrator** at the top of the screen. Bugs crawl up from the bottom
toward your server, and you drop apples on them to squash them. Let too many through and the
machine crashes with a blue screen.

| Player sprite | Bug sprite | Game over |
| --- | --- | --- |
| ![Sysadmin sprite sheet](images/sysadm.png) | ![Bug sprite sheet](images/bug.png) | ![Blue screen game over](images/tela-azul.jpg) |

## Gameplay

- Bugs spawn at the bottom every 3 seconds and climb toward the sysadmin.
- Press **Space** to drop apples. A falling apple that hits a bug squashes it and adds a kill.
- A bug that reaches the top costs one of your **5 lives**.
- The game gets harder as you lose lives:
  - **Below 4 lives:** hits can fail. Each hit has a 30% chance of not killing the bug.
  - **Below 3 lives:** bugs can **teleport** sideways mid-climb.
  - **Below 2 lives:** bugs can **clone** themselves next to their position.
- At zero lives the screen turns into a Windows-style blue screen, a shutdown sound plays and your kill count is shown.

### Controls

| Key | Action |
| --- | --- |
| ← / → | Move the sysadmin |
| Space | Drop an apple |
| Esc | Quit |

## Code structure

| Class | Responsibility |
| --- | --- |
| `Main` | Entry point |
| `Jogo` | Window, game loop, spawn timers, difficulty rules, HUD (kills and lives) and game over |
| `Sysadm` | Player sprite (extends `JPlay.Sprite`): movement, animation frames, shooting, lives and kills |
| `Bug` | Enemy sprite with upward movement, animation and teleport/clone flags |
| `Shot` | Apple projectile with gravity, removed when it reaches the floor |

OOP concepts used: inheritance from the JPlay `Sprite` class, encapsulation with getters and setters,
method overriding (`draw`, `moveX`) and collections of game objects (`ArrayList<Bug>`, `ArrayList<Shot>`).

## How to run

The project was made in **NetBeans** and depends on the **JPlay** library (`JPlay.jar`), which is not included in this repository.

1. Get `JPlay.jar` (the library used in UFF's OOP course) and add it to the project's libraries.
2. Open the folder in NetBeans (`nbproject/` is included) and fix the library reference under Project Properties → Libraries.
3. Run the project. The game opens an 800 × 600 window and loads assets from `images/`, so run it from the project root.

Without NetBeans:

```bash
javac -cp JPlay.jar -d out src/bug/*.java
java -cp out:JPlay.jar bug.Main        # on Windows use ; instead of :
```

## Tech stack

Java · JPlay · NetBeans · Ant

## Author

**Lucas Amaral** — [GitHub](https://github.com/Lucas-Amaral-Santos) · [Portfolio](https://lucas-amaral-santos.github.io/portfolio)
