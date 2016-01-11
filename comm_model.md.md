# COMMUNICATION MODEL #


### CLIENT TO SERVER ###
* to place a ship
```javascript
message = "x y orientation"
```

* to shoot on a ship
```javascript
message = "x y"
```

### SERVER TO CLIENT ###


* send when starting a game (so when you create a new socket), to determine if on the client if he is the first (`true`) or the second player (`false`):
```javascript
START = {
  state = START
  firstPlayer = boolean
}
```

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