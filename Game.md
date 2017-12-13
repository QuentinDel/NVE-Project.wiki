#Game description

## First objective
* Playground
* Cube Physics (movements)
* Network movements

## Description connection to game server
1. Connection established assume
2. C: Send join message
3. S: Ack Join
4. S: Send GameConfiguration
5. C: Show lobby (Join team 1, team 2)
6. C: Send TeamJoin
7. S: Send back PlayerMessage

### Packets needed
* Join message, contains: username
* Ack join, contains: unique ID
* GameConfiguration: positions, usernames
* TeamJoin: contains ID of the team to join
 * PlayerMessage: contains playerLite
