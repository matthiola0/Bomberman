# Bomberman: Bocchi the Rock Edition

A Bomberman-style game for one or two players, made with C++ and Allegro 5. Play as Hitori Gotoh, Nijika Ijichi, Ryo Yamada, or Ikuyo Kita from *Bocchi the Rock!*.

## How to play

Use bombs to claim floor tiles. The player with the most tiles when time runs out wins. Getting caught in any explosion costs you all the tiles you've claimed. Bombs can also break some obstacles and reveal speed boosts.

The maps are set at school, at STARRY, and in Bocchi's room.

| Player | Move | Place a bomb |
| --- | --- | --- |
| 1 | `W A S D` | `Space` |
| 2 | Arrow keys | `Enter` |

## Computer opponents

Computer opponents turn when blocked, try to dodge nearby bombs, and can place bombs next to breakable obstacles. The computer in the fourth player slot (Kita by default) uses breadth-first search (BFS) to chase Player 1 through open tiles. It tries to dodge bombs first and falls back to the standard behavior if it can't find a path. It can also bomb next to an opponent's tile when standing outside its own territory.

## Screenshots and demo

![Screenshot 1](src/images/image1.png)
![Screenshot 2](src/images/image2.png)
![Screenshot 3](src/images/image3.png)
![Screenshot 4](src/images/image4.png)

[![Watch the demo](https://img.youtube.com/vi/plwuGUrNsGw/0.jpg)](https://www.youtube.com/watch?v=plwuGUrNsGw)

## Build and run on Windows

Install MinGW with `g++` and `mingw32-make`. The Allegro 5 headers and libraries are in `allegro/`. The source code, maps, and assets are in `src/`.

Start in the repository root.

```powershell
cd src
mingw32-make
cd ..
./Bomberman.exe
```

You can also open the repository in VS Code and press F5 to build and run it. See [the Allegro setup guide](src/tutorial/Allegro_install_i2p2.pdf) for installation help.

## Developers

- Chun-Yun Chang
- Po-Yu Pan
