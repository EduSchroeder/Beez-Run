# Beez Run · Multiplayer Java game

<p align="center">
  <img src="assets/bee-flight.gif" width="104" alt="Bee in flight">
  <img src="assets/hornet-flight.gif" width="104" alt="Hornet in flight">
</p>

**SUPMICROTECH-ENSMM · INFO2 · 2025–2026**  
Java · JDBC · MariaDB · Scrum

Up to four players work together to fill a hive with honey. Each player controls a bee, collects three units of pollen from flowers and returns to the hive to deposit them. A hornet patrols the map and chases bees that enter its detection range. Contact costs a life. The team wins when the hive is full and loses if all the bees run out of lives.

<p align="center"><img src="assets/map.png" width="680" alt="Four bees near the hive on a grassy map with a river and bridge"></p>

## My role

I was the Scrum Master on our four-person team. I coordinated sprints and helped integrate the different modules. My main technical challenge was making sure that when one player picked up pollen, every player could see the change on that bee.

I designed the game database and worked on avatar movement, flower and bee states, multiplayer synchronization and the heads-up display (HUD).

## How one bee appears on every screen

Each Java client controls one bee but draws every connected bee. We used MariaDB to share the game state across clients.

```mermaid
flowchart TD
    A["Local keyboard input"] --> B["Avatar.java"]
    B -->|"UPDATE local bee via JDBC"| C[("MariaDB")]
    C -->|"SELECT connected bees"| D["Abeille.java on each client"]
    D --> E["Choose sprite and direction"]
```

On each update, [Avatar.java](Beez-Run/src/jeu/Avatar.java) writes the local bee’s position, direction and state to the database. [Abeille.java](Beez-Run/src/jeu/Abeille.java) reads the connected bees and uses [SpriteSheet.java](Beez-Run/src/jeu/SpriteSheet.java) to select the matching frame. Mirroring the frame horizontally lets the same artwork face either way.

<p align="center"><img src="assets/players.png" width="340" alt="Four player colors near the hive"></p>

## Visual feedback

The HUD shows the local player’s health and pollen. Other players can see a bee’s state directly on its sprite.

| State | What players see |
| --- | --- |
| 0–3 | Flight animation matching the amount of pollen carried |
| 4 | The bee reacts to a hit |
| 5 | The bee has lost all its lives |

<p align="center">
  <img src="assets/bee-animation.gif" width="110" alt="Bee animation from our presentation">
  <img src="assets/hornet-animation.gif" width="110" alt="Hornet animation from our presentation">
</p>

## Team

- **Eduardo Schroeder** — Scrum Master, database design, avatar controls, multiplayer state and HUD.
- **Maria Eduarda Teodoro Dantas** — Product Owner, hornet behavior and interactions with the player.
- **Nara Rodrigues Siqueira Barros Matos** — Map, collisions, sprites and music integration.
- **Arij Ben El Hamdia** — User interfaces, player and score management, and JDBC integration.

## Running the project

The [NetBeans project](Beez-Run/) requires a configured MariaDB database and a valid path to the JDBC driver. The images and animations above come from our project presentation.
