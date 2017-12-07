# First to do

## Client
* Connect to Auth
* Receive and print list of gaming servers available
* (Refresh list)
* Connect to one of the server


## Auth. server
* Wait incoming connection, from Client or Game server
* If Game server, refresh list
* If client, send list

## Game server
* Connect to Auth. server
* Wait for client
* Send periodically number of players and status of the game



## Packets type
### Client - Auth
* GameServerListsMessage
* RefreshMessage

### Client - Game
* JoinGameMessage
* JoinAckMessage
* LobbyInformationMessage

### Auth - Game
* GameInformationMessage





