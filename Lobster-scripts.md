This is a page for Lobster scripts contributed by users.

### `AddAscendingRowNumbers.lobster`

This script fills the first column of a selection with _N_ rows with ascending numbers from 1 to _N_.

<img width="125" height="166" alt="image" src="https://github.com/user-attachments/assets/131480c3-1742-4d73-802c-ce1af9e1ea2a" />

```
ts.goto_selection()
var size, start = ts.selection()
ts.goto_parent()

if size[1] < 2:
    ts.set_status_message("Selection needs at least 2 rows, has {size[1]}")
    return

for(size[1]) row:
    ts.goto_column_row(start[0], row + start[1])
    ts.set_text(string(row + 1))
    ts.goto_parent()

ts.set_status_message("Filled the first column of {size[1]} rows with ascending numbers")
```

### `AddDescendingRowNumbers.lobster`

This script fills the first column of a selection with _N_ rows with descending numbers from _N_ to 1.

<img width="125" height="166" alt="image" src="https://github.com/user-attachments/assets/7a3719a2-cfe9-4fc4-8448-50d9a2476fce" />

```
ts.goto_selection()
var size, start = ts.selection()
ts.goto_parent()

if size[1] < 2:
    ts.set_status_message("Selection needs at least 2 rows, has {size[1]}")
    return

for(size[1]) row:
    ts.goto_column_row(start[0], row + start[1])
    ts.set_text(string(size[1] - row))
    ts.goto_parent()

ts.set_status_message("Filled the first column of {size[1]} rows with ascending numbers")
```

### `AlternatingRowColors.lobster`

This script applies alternating row colors (both hardcoded in the script) to a selection.

<img width="125" height="166" alt="image" src="https://github.com/user-attachments/assets/3e113a82-cbd4-419b-8d6c-dd728e873e66" />

```
import color

ts.goto_selection()
var size, start = ts.selection()
ts.goto_parent()

if size[1] < 2:
    ts.set_status_message("Selection needs at least 2 rows, has {size[1]}")
    return

var bgcolor = color_clear

for(size[1]) row:
    // See modules/color.lobster for other color constants
    bgcolor = if row % 2: color_lightest_grey else: color_white

    for(size[0]) col:
        ts.goto_column_row(col + start[0], row + start[1])
        ts.set_background_color(bgcolor)
        ts.goto_parent()

ts.set_status_message("Applied alternating row colors to {size[1]} rows")
```

### `FormatAsTable.lobster`

This script formats a selection as a table (with hardcoded colors), MS Excel-style.

<img width="129" height="166" alt="image" src="https://github.com/user-attachments/assets/e76d475e-72f5-4845-a8de-7b53c4dce9c5" />

```
import color

ts.goto_selection()
var size, start = ts.selection()
ts.goto_parent()

if size[1] < 3:
    ts.set_status_message("Selection needs at least 3 rows, has {size[1]}")
    return

var bgcolor = color { 0.7, 0.7, 0.7, 1.0 }

for(size[0]) col:
    ts.goto_column_row(col + start[0], start[1])
    ts.set_background_color(bgcolor)
    ts.set_style_bits(1)
    ts.goto_parent()

for(size[1] - 1) row:
    // See modules/color.lobster for other color constants
    bgcolor = if row % 2: color_lightest_grey else: color_white

    for(size[0]) col:
        ts.goto_column_row(col + start[0], row + start[1] + 1)
        ts.set_background_color(bgcolor)
        ts.goto_parent()

ts.set_status_message("Formatted selection with {size[1]} rows as table")
```