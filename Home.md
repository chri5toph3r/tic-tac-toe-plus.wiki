Welcome to the tic-tac-toe-plus wiki!

# TicTacToePlus.py

## `Sector(sector_id)`

When initializing sector class, you need to give it a tuple of (col, row) both out of range 0-2.

***

### `write_board()`

Writes a primitive board in the terminal.

***Input:***
```
sector = Sector((1, 2))
sector.write_board()

board = Board()
board.write_board()
```

***Output:***
```
(1, 2)
- - - 
- - - 
- - - 
(3, 3)
- - - 
- - - 
- - - 
```

***

### `write_symbol(col, row, symbol=None)`

Writes a `symbol` if given or `turn_symbol` (defalut is 'o') if not, inside the `Sector.symbols_written[self.id]` dictionary. Key to it is a tuple of (`col`, `row`).

***Input:***
```
sector.write_board()
sector.write_symbol(0, 1, 'x')
sector.write_board()
```

***Output:***
```
(1, 2)
- - - 
- - - 
- - - 
(1, 2)
- - - 
x - - 
- - - 