# `Pen()`

## WinMg.py global variables:

### General window variables

***

### Thin lines variables

***

### Thick lines variables

***

### Symbols general variables

***

### Miscellaneous variables

***

### Size variables

***

### Screen message variables

***

### Watermark variables

***

### General cursor variables (commented out)

***

### Symbol cursors variables (commented out)

***

## `Pen()` instance variables:

### `self.tiles_rects`
Dictionary for tiles' rectangles, symbols are written in them.

***

### `self.sectors_rects`
Dictionary for sectors' rectangles, symbols are written in them.

***

### `self.col`


***

### `self.row`


***

### `self.cursors`


***

### `self.cursor_index`


***

### `self.screen`


***

## `Pen()` methods:

### `draw_lines()`
`draw_lines(self, ln_quantity, ln_width, ln_color)`

Draws `ln_quantity` vertical and horizontal lines of given width and color. Used in `draw_default_board(self)`.

***

### `draw_rects()`
`draw_rects(self, rect_quantity, target, rect_len_diff)`

Creates rectangles' grid of width and height equal to `rect_quantity`. All rectangles are written into the `target` dictionary. Rectangles dimensions are `rect_len_diff` smaller than spaces between the lines.

***

### `draw_default_board()`
`draw_default_board(self, sector=None)`

Draws a board. Draws shadow behind the active sector if sector is not (4, 4).

***

### pos_system_translate()
`pos_system_translate(pos1, pos2=None) -> Tuple`

Static method used to translate positions between 9x9 and 3x3 x 3x3 systems. To translate from 9x9 format, give it to function as `pos1`. To translate the other way, give sector id to `pos1` and tile id to `pos2`. Function returns translated position.

***

### `pos_translate()`
`pos_translate(self, position) -> Tuple`

Translates 'position' which is x, y coordinates to tile in 9x9 system. Sets `self.col` and `self.row` to tiles id and returns them.

***

### `fin_msg()`
`fin_msg(self, msg)`

Displays `msg` formatted with `info_` variables.

***

### `refresh()`
`refresh(self, written_symbols_dic, next_sector, msg=None, draw_board=None, change_cur=False)`

Draws everything on the screen. 

Symbols based on `written_symbols_dic`. 

Shadow based on `next_sector`. 

`msg` not implemented yet. 

If `draw_board` given, draws the board with it.

If `change_cur`, the cursor is changed.