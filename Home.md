# Welcome to the NVE-Project wiki!

The name of the game is still unknown !


## Description of the game

### Playground
* Rectangular (for the moment)
* Walls as limit
* Ball 
* Goalkeeper zones
* 1-8 players (for the moment)
* middle zone

### Avatars
* 1 general body
* Name of the player
* 2 colors (Red and Blue)
* Rigid body

### Actions in the game
* Shot the ball
* Catch the ball
* Attack player to get the ball
* Jump
* Move
* Ability to directly shoot without picking the ball
* (Sprint)

### State of a player
* Without ball
* With ball
* K.O.
* GoalKeeper
* Team


## Network architecture
### Authentication server
* Keep track of all game servers
* Accept incoming clients
* List all servers for the clients

### Game server
* Lobby for clients
* Running game
* Keep consistant game

### Client
* Connect to Auth server
* Join a Game server
* Wait in lobby
* Play game



## Appstates game
* Menu
* Lobby
* Game
*