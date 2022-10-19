Welcome to the tic-tac-toe-plus wiki!

# `Sector(sector_id)`
When initializing sector class, you need to give it a tuple of (col, row) both out of range 0-2.

***

## `Sector()` attributes:

### `symbols`
Defines symbols used in boards' dictionaries. Default is `['o', 'x', '-']`

***

### `turn_symbol`
Set to the first position of `symbols` list.

***

### `blank`
Set to the third position of `symbols` list.

***

### `board_turn`
Set to 0. Used to determine if (1, 1) sector is blocked (it is on the first turn) and to set `turn_symbol` to the next one, after the turn.

***

### `symbols_written`
Dictionary, that keeps track of all the symbols written inside the sectors and on the board. 

`symbols_written[sector_id][tile_id] = symbol`

***

## `Sector()` instance attributes:

### `self.id`
Id from (0, 0) to (2, 2) or (3, 3) for board.

***

### `self.turn`
Set to 0, if 9, the sector is full.

***

### `self.last_col`
Used to `check_winner()` to check only the column of lastly placed symbol.

***

### `self.last_row`
Used to `check_winner()` to check only the row of lastly placed symbol.

***

## `Sector()` methods:

### `write_board(self)`
Writes a primitive board in the terminal.

***Input:***
```
sector = Sector((1, 2))
sector.write_board()
```

***Output:***
```
(1, 2)
- - - 
- - - 
- - - 
```

***

### `write_symbol(self)`
`write_symbol(self, col, row, symbol=None) -> Boolean`

Writes a `symbol` if given or `turn_symbol` (defalut is 'o') if not, inside the `Sector.symbols_written[self.id]` dictionary. Key to it is a tuple of (`col`, `row`). Returns True if symbol has been written, False otherwise.

***Input:***
```
sector = Sector((2, 0))
sector.write_board()

sector.write_symbol(0, 1, 'x')
sector.write_board()
```

***Output:***
```
(2, 0)
- - - 
- - - 
- - - 
(2, 0)
- - - 
x - - 
- - - 
```

***

### `check_winner(self)`
`check_winner(self) -> Integer`

Checks the status of the object's board. Returns 0 if no one won, 1 when there's a winner (does not return winner's symbol), -1 if there's a draw (only when the board is full and nobody won)

***Input:***
```
sector = Sector((1, 0))

sector.write_symbol(2, 0, 'o')
sector.write_symbol(0, 2, 'o')
sector.write_board()
print(sector.check_winner())

sector.write_symbol(0, 0, 'o')
sector.write_board()
print(sector.check_winner())
```

**Output:***
```
(1, 0)
- - o 
- - - 
o - - 
0
(1, 0)
- - o 
- o - 
o - - 
1
```

***

# `Board()`
Child of `Sector()`, `self.id` is set to (3, 3).

***

## `Board()` instance attributes:

### all from `Sector()`

***

### `self.next_sector`
Default set to 4, 4 which means freetake (you can place a symbol on every sector, unless it's first turn - middle sector is blocked - or the chosen sector is finished). In most cases it's being set to the sector_ids, which indicates which sector is unlocked (you cannot place a symbol in other sectors).

***

## `Board()` methods:

### `check_sector(self)`
`check_sector(self, sector_col, sector_row, next_sector_to) -> Boolean`

Checks if the correct sector has been chosen. If it's not freetake, returns True if `(sector_col, sector_row)` is the `self.next_sector`, otherwise unless the `Sector.board_turn` is 0, which means it returns True if `(sector_col, sector_row)` is not (1, 1), the function returns True if the `(sector_col, sector_row)` sector is not already finished. If the `status` variable is True at the end of the function, the `Sector.next_sector` is being set to `next_sector_to`.

***

### `next_turn(self)`
`next_turn(self, tile_col, tile_row)`

Increases `Sector.board_turn` by one, sets `Sector.turn_symbol` to the next symbol from `Sector.symbols` list. Sets `self.next_sector` to 4, 4 if `(tile_col, tile_row)` sector is finished, otherwise sets it to `tile_col, tile_row`. Returns self.next_sector variable.