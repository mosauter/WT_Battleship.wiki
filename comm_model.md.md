# COMMUNICATION MODEL #


### CLIENT TO SERVER ###
* to place a ship
```javascript
place = {
  type = PLACE
  playerAuthentication = string
  gameUID = int / long / string
  x = int
  y = int
  orientation = boolean
}
```

* to shoot on a ship
```javascript
shoot = {
  type = SHOOT
  x = int 
  y = int
  playerAuthentication = string
  gameUID = int / long / string
}
```

* to name a player
```javascript
playerName = {
  gameUID = int / long / string
  name = string
  // for future
  // name = login
}
```

### SERVER TO CLIENT ###


* send while PLACESTATE( 1 | 2 ) to the client
```javascript
PLACESTATE = { 	// PLACE1, PLACE2, PLACEERR, FINALPLACE1, FINALPLACE2
  state = IMasterController.getCurrentState()
  map = Self.IMasterController.fillMap()
}
```

* send while SHOOTSTATE( 1 | 2 ) to the client
```javascript
SHOOTSTATE = { 	//	    	SHOT1, SHOT2
  state = IMasterController.getCurrentState()
  shootMapOpponent = Opponent.BoardField.field
  shootMapOwn = Self.BoardField.field
  hitMapOpponent = Opponent....
  hitMapOwn = Self....
  map = Self.IMasterController.fillMap();
}
```

* if someone has won
```javascript
WIN = { 	// WIN1, WIN2
  state = IMasterController.getCurrentState()
  winner = login // of the winner
  opponentShips = Opponent.IMasterController.fillMap()
  opponentHitMap = Opponent....
  ownShips = Self.IMasterController.fillMap()
  ownHitMap = Self....
  shootMapOpponent = Opponent.BoardField.field
  shootMapOwn = Self.BoardField.field
}
```