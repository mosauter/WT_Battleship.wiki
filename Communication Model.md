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
PLACESTATE = { 	// PLACE1, PLACE2, FINALPLACE1, FINALPLACE2
  state = IMasterController.getCurrentState()
  map = Self.IMasterController.fillMap()
}
```
-> so this comes to this:

```javascript
{
	0: []
	1: []
	.
	.
	.
	9: []
}
```

is the field representation:


```
  0 1 2 3 4 5 6 7 8 9 
0 O O O O O O O O O O
1 O O O O O O O O O O
2 O O O O O O O O O O
3 O O O O O O O O O O
4 O O O O O O O O O O
5 O O O O O O O O O O
6 O O O O O O O O O O
7 O O O O O O O O O O
8 O O O O O O O O O O
9 O O O O O O O O O O
```


And:

```javascript
{
	0: [0, 1]
	1: [4]
	.
	.
	.
	9: []
}
```

is the field representation:

```
  0 1 2 3 4 5 6 7 8 9 
0 S S O O O O O O O O
1 O O O O S O O O O O
2 O O O O O O O O O O
3 O O O O O O O O O O
4 O O O O O O O O O O
5 O O O O O O O O O O
6 O O O O O O O O O O
7 O O O O O O O O O O
8 O O O O O O O O O O
9 O O O O O O O O O O
```

* when an error occurs
  * PLACEERR

```javascript
PLACEERR = {
  errShipLength = int // the shiplenght which caused the error
}
```

  * WRONGINPUT

```javascript
INVALID = {
  type = WRONGINPUT
}
```


* send while SHOOTSTATE( 1 | 2 ) to the client
```javascript
SHOOTSTATE = { 	//	    	SHOOT1, SHOOT2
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
  winner = IPlayer winner -> name
  looser = IPlayer looser -> name
  winnerMap = WuiController.getShipMap(winner)
  looserMap = WuiController.getShipMap(looser)
  winnerShootMap = looser.BoardField.field
  looserShootMap = winner.BoardField.field
}
```