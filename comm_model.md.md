# COMMUNICATION MODEL #


### CLIENT TO SERVER ###
* to place a ship
  * ```javascript
    place = {
        type = PLACE
	playerAuthentication = string
	gameUID = int / long / string
	x = int
	y = int
	orientation = boolean
    }
    ```

shoot = {
    type = SHOOT
	x = int 
	y = int
	playerAuthentication = string
	gameUID = int / long / string
}

playerName = {
    gameUID = int / long / string
	name = string
	// for future
	// name = login
}

// SERVER TO CLIENT
PLACESTATE = { 	// PLACE1, PLACE2, PLACEERR, FINALPLACE1, FINALPLACE2
	state = IMasterController.getCurrentState()
	map = Self.IMasterController.fillMap()
}

SHOOTSTATE = { 	// SHOOTER; 		SHOT1, SHOT2
	state = IMasterController.getCurrentState()
	isHitMap = Opponent.BoardField.field
}

SHOOTSTATE = { 	// VICTIM;	    	SHOT1, SHOT2
	state = IMasterController.getCurrentState()
	isHitMap = Self.BoardField.field
	map = Self.IMasterController.fillMap();
}

HITMISS = { 	// HIT, MISS
	hit = boolean
}

WIN = { 		// WIN1, WIN2
	state = IMasterController.getCurrentState()
	winner = login // of the winner
	opponentShips = Opponent.IMasterController.fillMap()
	opponentHitMap = Opponent.BoardField.field
	ownShips = Self.IMasterController.fillMap()
	ownHitMap = Self.IMasterController.fillMap()
}
```