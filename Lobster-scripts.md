This is a page for Lobster scripts contributed by users.

### `AddAscendingRowNumbers.lobster`

This script fills the first column of a selection with _N_ rows with ascending numbers from 1 to _N_. Source: [#1436](https://github.com/aardappel/treesheets/issues/1436)

<img width="125" height="166" alt="image" src="https://github.com/user-attachments/assets/131480c3-1742-4d73-802c-ce1af9e1ea2a" />

```lobster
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

This script fills the first column of a selection with _N_ rows with descending numbers from _N_ to 1. Source: [#1436](https://github.com/aardappel/treesheets/issues/1436)

<img width="125" height="166" alt="image" src="https://github.com/user-attachments/assets/7a3719a2-cfe9-4fc4-8448-50d9a2476fce" />

```lobster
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

This script applies alternating row colors (both hardcoded in the script) to a selection. Source: [#1436](https://github.com/aardappel/treesheets/issues/1436)

<img width="125" height="166" alt="image" src="https://github.com/user-attachments/assets/3e113a82-cbd4-419b-8d6c-dd728e873e66" />

```lobster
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

This script formats a selection as a table (with hardcoded colors), MS Excel-style. Source: [#1436](https://github.com/aardappel/treesheets/issues/1436)

<img width="129" height="166" alt="image" src="https://github.com/user-attachments/assets/e76d475e-72f5-4845-a8de-7b53c4dce9c5" />

```lobster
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

### `Insert Date.lobster`

A command to insert the current date into the cell being edited. Source: [#1461](https://github.com/aardappel/treesheets/issues/1461)

Sets the text of the selected cell to the current date; replaces the cell's text rather than inserting at the text cursor. The final `ts.select()` leaves exactly the stamped cell selected (also when several cells were selected, or you were editing its text); it is available from release 3495 on (drop that line for older releases).

Change the format string to your liking (it takes the usual strftime codes, e.g. `"%Y-%m-%d %H:%M"`), and uncomment `ts.set_style_bits(4)` to show the stamp in the typewriter font.

<img width="142" height="74" alt="image" src="https://github.com/user-attachments/assets/cd09fa82-f157-409e-95b3-5cc6bcf921a3" />

```lobster
ts.goto_selection()
var date = date_time_string_format("%d.%m.%Y")
// ts.set_style_bits(4)
ts.set_text(date)
ts.select()
```

### `Insert Time.lobster`

A command to insert the current time into the cell being edited. Source: [#1461](https://github.com/aardappel/treesheets/issues/1461)

Sets the text of the selected cell to the current time; replaces the cell's text rather than inserting at the text cursor. The final `ts.select()` leaves exactly the stamped cell selected (also when several cells were selected, or you were editing its text); it is available from release 3495 on (drop that line for older releases).

Change the format string to your liking (it takes the usual strftime codes, e.g. `"%Y-%m-%d %H:%M"`), and uncomment `ts.set_style_bits(4)` to show the stamp in the typewriter font.

<img width="101" height="74" alt="image" src="https://github.com/user-attachments/assets/abf3b684-ed1c-4d3c-86a6-1105bb793b16" />

```lobster
ts.goto_selection()
var time = date_time_string_format("%H:%M")
// ts.set_style_bits(4)
ts.set_text(time)
ts.select()
```

### `Word count.lobster`

Shows the number of words in the whole document and in the selected cell (with its sub-grids) in the status bar. A word is a run of characters without spaces, tabs or line breaks. Source: [#1447](https://github.com/aardappel/treesheets/issues/1447)

Add it with **Script > Add to Menu...**, and bind a key to it with **Options > Key bindings...** if you use it often.

<img width="998" height="172" alt="image" src="https://github.com/user-attachments/assets/279bcb3c-99d3-4e4c-ab5f-23e8eab7eec5" />

```lobster
// Shows the number of words in the document and in the selected cell (with its sub-grids).

import std

def count_words() -> int:
    var words = 0
    var inword = false
    for(ts.get_text()) c:
        let space = c == ' ' or c == '\t' or c == '\n' or c == '\r'
        if not space and not inword: words++
        inword = not space
    for(ts.num_children()) i:
        ts.goto_child(i)
        words += count_words()
        ts.goto_parent()
    return words

let total = count_words()
if ts.has_selection():
    ts.goto_selection()
    ts.set_status_message("Words: {total} in the document, {count_words()} in the selected cell")
else:
    ts.set_status_message("Words: {total} in the document")
```

### `Uncheck Selection.lobster`

Unticks every todo checkbox (☑ → ☐) in the selected cells and in everything nested inside them, e.g. to reset a checklist for the next use. Cells outside the selection and open checkboxes stay as they are, and the status bar shows how many checkboxes were unticked. Todo checkboxes (**Edit > Text Style > Toggle todo checkbox**, Ctrl+Shift+X) are available from TreeSheets 2.23.0 on.

Add it with **Script > Add to Menu...**, and bind a key to it with **Options > Key bindings...** if you use it often.

```lobster
// Unticks every todo checkbox (☑ → ☐) in the selected cells and everything nested inside them.
// TreeSheets stores a checkbox as the first character of the cell text: U+2610 open, U+2611 ticked.

import std

let ticked = "☑"
let open = "☐"
var count = 0

def uncheck_subtree() -> void:
    let t = ts.get_text()
    if t.length >= ticked.length and substring(t, 0, ticked.length) == ticked:
        ts.set_text(open + substring(t, ticked.length, t.length - ticked.length))
        count++
    for(ts.num_children()) i:
        ts.goto_child(i)
        uncheck_subtree()
        ts.goto_parent()

if ts.has_selection():
    let size, pos = ts.selection()
    ts.goto_selection()
    ts.goto_parent()  // the cell whose grid holds the selection
    for(size.y) dy:
        for(size.x) dx:
            ts.goto_column_row(pos.x + dx, pos.y + dy)
            uncheck_subtree()
            ts.goto_parent()
    ts.set_status_message("Unchecked " + count + " checkbox(es)")
else:
    ts.set_status_message("Nothing selected")
```

### Calendar of one or more years

This Lobster script creates a calendar in a new TreeSheets document. The 12 months of a year are laid out in a grid (3×4 by default), and each month is a sub-grid with:

- the ISO 8601 calendar week (CW) in front of every week, so the first days of January can belong to the last week of the previous year
- weeks starting on Monday
- Saturdays in light orange and Sundays in light red
- today's date in bold

Three settings at the top of the script choose the years and the layout:

- `year`: the year of the calendar, e.g. `let year = 2030`, or `0` for the current year
- `years`: how many years to add after `year` (e.g. `2` for this year and the next two), before it (e.g. `-2` for the two previous years and this year), or `0` for just `year`. With more than one year, the years are placed one below the other.
- `columns`: how many months side by side, e.g. `3` for 3×4 months, `4` for 4×3, `6` for 6×2, `12` for all months in one row or `1` for one column

To use it, run it with **Script > Run Code...** (TreeSheets 2.11 or newer): paste it there and press **Run**, or save it with **Save and Add to Menu** to keep it in the Script menu. You can also save it as `Calendar.lobster` and use **Script > Run File...** or **Script > Add to Menu...**. The month and weekday names are in two arrays at the top of the script, so they are easy to translate, and the colors are defined right below them.

<img width="761" height="700" alt="image" src="https://github.com/user-attachments/assets/50bc1c5e-15d5-4f0e-b314-be218f98abbb" />

```lobster
// This example script creates a calendar of one or more years in a new document.

// Each month is a grid with the ISO 8601 calendar week (CW) in front of every week, Saturdays and
// Sundays are colorized, and today is bold.

import std
import color

let year = 0  // The year of the calendar, e.g. 2030, or 0 for the current year.
// How many years to add after (e.g. 2) or before (e.g. -2) year, or 0 for just year.
let years = 0
let columns = 3  // How many months side by side, e.g. 3 for a grid of 3 x 4 months.

let month_names = [ "January", "February", "March", "April", "May", "June", "July", "August",
                    "September", "October", "November", "December" ]
let day_names = [ "Mo", "Tu", "We", "Th", "Fr", "Sa", "Su" ]
let header_color = color { 0.85, 0.85, 0.85, 1.0 }
let saturday_color = color { 1.0, 0.9, 0.75, 1.0 }
let sunday_color = color { 1.0, 0.75, 0.75, 1.0 }

def is_leap(y): return y % 4 == 0 and y % 100 != 0 or y % 400 == 0
def days_in_year(y): return if is_leap(y): 366 else: 365
def days_in_month(y, m): return [ 31, if is_leap(y): 29 else: 28, 31, 30, 31, 30, 31, 31, 30, 31,
                                   30, 31 ][m]

// The weekday of January 1st (Monday is 0), with Gauss's algorithm.
def jan1_weekday(y):
    let y1 = y - 1
    return (y1 % 4 * 5 + y1 % 100 * 4 + y1 % 400 * 6) % 7

// Find the current year and the day of the year (0 = January 1st) of today, counting from
// 1970-01-01.
var this_year = 1970
var today = ts.get_current_time() / 86400000
while today >= days_in_year(this_year):
    today -= days_in_year(this_year)
    this_year++

// The ISO week of a day is the week of the Thursday in it: the n-th Thursday of a year is in
// week n, so a Thursday on day 0-6 is in week 1. day can be outside the year.
def calendar_week(y, day):
    var thursday = day - (jan1_weekday(y) + day) % 7 + 3
    if thursday < 0: thursday += days_in_year(y - 1)
    elif thursday >= days_in_year(y): thursday -= days_in_year(y)
    return thursday / 7 + 1

def weekday_color(i, other):
    return if i == 5: saturday_color elif i == 6: sunday_color else: other

def set_cell(col, row, text, background, stylebits):
    ts.goto_column_row(col, row)
    ts.set_text(text)
    ts.set_text_alignment(2)
    ts.set_background_color(background)
    ts.set_style_bits(stylebits)
    ts.goto_parent()

// Fills the grid of the current cell with the months of year y.
def create_months(y):
    let today_of_y = if y == this_year: today else: -1
    var first = 0  // Day of the year of the first day of the month.
    for(12) m:
        let days = days_in_month(y, m)
        let offset = (jan1_weekday(y) + first) % 7
        let weeks = (offset + days + 6) / 7
        ts.goto_child(m)
        ts.set_text("{month_names[m]} {y}")
        ts.set_style_bits(1)
        ts.create_grid(8, weeks + 1)
        set_cell(0, 0, "CW", header_color, 1)
        for(day_names) name, i: set_cell(i + 1, 0, name, weekday_color(i, header_color), 1)
        for(weeks) w:
            set_cell(0, w + 1, string(calendar_week(y, first + w * 7 - offset)), header_color, 0)
            for(7) i:
                let d = w * 7 + i - offset
                if d >= 0 and d < days:
                    set_cell(i + 1, w + 1, string(d + 1), weekday_color(i, color_white),
                             if first + d == today_of_y: 1 else: 0)
        ts.goto_parent()
        first += days

let month_rows = (12 + columns - 1) / columns
let first_year = (if year > 0: year else: this_year) + min(years, 0)
let count = abs(years) + 1
if count == 1:
    ts.new_document(columns, month_rows)
    ts.goto_root()
    create_months(first_year)
    ts.set_status_message("Created the calendar of {first_year}")
else:
    // One year below the other, each with its grid of months.
    ts.new_document(1, count)
    ts.goto_root()
    for(count) i:
        ts.goto_child(i)
        ts.set_text(string(first_year + i))
        ts.set_style_bits(1)
        ts.create_grid(columns, month_rows)
        create_months(first_year + i)
        ts.goto_parent()
    ts.set_status_message("Created the calendar of {first_year} to {first_year + count - 1}")
```





### Calendar with a planner on each day

A variant of the calendar above: every day also gets a sub-grid with the headings **From**, **Until**, **Location** and **Action** and a few empty rows below them, to plan appointments right in the calendar. The day's sub-grid takes the day's color, so weekends stay colorized.

It has the same `year`, `years` and `columns` settings as the calendar above, plus:

- `entries`: how many empty rows each day gets below the headings, e.g. `3`
- `entry_names`: the headings of the day's sub-grid; add, remove or rename them to change its columns (e.g. `[ "Time", "What" ]`)

Run it the same way as the calendar above. A year with a sub-grid on every day is large, so zoom in on a month (**View > Zoom In**, or Ctrl+mouse wheel) to fill it in.

<img width="756" height="305" alt="image" src="https://raw.githubusercontent.com/wiki/aardappel/treesheets/images/calendar-planner.png" />

```lobster
// This example script creates a planner calendar of one or more years in a new document.

// Each month is a grid with the ISO 8601 calendar week (CW) in front of every week, Saturdays and
// Sundays are colorized, and today is bold. Every day has a sub-grid with the columns From, Until,
// Location and Action to fill in.

import std
import color

let year = 0  // The year of the calendar, e.g. 2030, or 0 for the current year.
// How many years to add after (e.g. 2) or before (e.g. -2) year, or 0 for just year.
let years = 0
let columns = 3  // How many months side by side, e.g. 3 for a grid of 3 x 4 months.
let entries = 3  // How many empty rows below the headings of every day.

let month_names = [ "January", "February", "March", "April", "May", "June", "July", "August",
                    "September", "October", "November", "December" ]
let day_names = [ "Mo", "Tu", "We", "Th", "Fr", "Sa", "Su" ]
let entry_names = [ "From", "Until", "Location", "Action" ]
let header_color = color { 0.85, 0.85, 0.85, 1.0 }
let saturday_color = color { 1.0, 0.9, 0.75, 1.0 }
let sunday_color = color { 1.0, 0.75, 0.75, 1.0 }

def is_leap(y): return y % 4 == 0 and y % 100 != 0 or y % 400 == 0
def days_in_year(y): return if is_leap(y): 366 else: 365
def days_in_month(y, m): return [ 31, if is_leap(y): 29 else: 28, 31, 30, 31, 30, 31, 31, 30, 31,
                                   30, 31 ][m]

// The weekday of January 1st (Monday is 0), with Gauss's algorithm.
def jan1_weekday(y):
    let y1 = y - 1
    return (y1 % 4 * 5 + y1 % 100 * 4 + y1 % 400 * 6) % 7

// Find the current year and the day of the year (0 = January 1st) of today, counting from
// 1970-01-01.
var this_year = 1970
var today = ts.get_current_time() / 86400000
while today >= days_in_year(this_year):
    today -= days_in_year(this_year)
    this_year++

// The ISO week of a day is the week of the Thursday in it: the n-th Thursday of a year is in
// week n, so a Thursday on day 0-6 is in week 1. day can be outside the year.
def calendar_week(y, day):
    var thursday = day - (jan1_weekday(y) + day) % 7 + 3
    if thursday < 0: thursday += days_in_year(y - 1)
    elif thursday >= days_in_year(y): thursday -= days_in_year(y)
    return thursday / 7 + 1

def weekday_color(i, other):
    return if i == 5: saturday_color elif i == 6: sunday_color else: other

// Sets the cell at col, row and leaves it as the current cell.
def enter_cell(col, row, text, background, stylebits):
    ts.goto_column_row(col, row)
    ts.set_text(text)
    ts.set_text_alignment(2)
    ts.set_background_color(background)
    ts.set_style_bits(stylebits)

def set_cell(col, row, text, background, stylebits):
    enter_cell(col, row, text, background, stylebits)
    ts.goto_parent()

// Adds the sub-grid with the headings and empty entries to the current day.
def create_entries(background):
    ts.create_grid(entry_names.length, entries + 1)
    for(entry_names) name, i: set_cell(i, 0, name, header_color, 1)
    for(entries) r:
        for(entry_names.length) i: set_cell(i, r + 1, "", background, 0)

// Fills the grid of the current cell with the months of year y.
def create_months(y):
    let today_of_y = if y == this_year: today else: -1
    var first = 0  // Day of the year of the first day of the month.
    for(12) m:
        let days = days_in_month(y, m)
        let offset = (jan1_weekday(y) + first) % 7
        let weeks = (offset + days + 6) / 7
        ts.goto_child(m)
        ts.set_text("{month_names[m]} {y}")
        ts.set_style_bits(1)
        ts.create_grid(8, weeks + 1)
        set_cell(0, 0, "CW", header_color, 1)
        for(day_names) name, i: set_cell(i + 1, 0, name, weekday_color(i, header_color), 1)
        for(weeks) w:
            set_cell(0, w + 1, string(calendar_week(y, first + w * 7 - offset)), header_color, 0)
            for(7) i:
                let d = w * 7 + i - offset
                if d >= 0 and d < days:
                    let background = weekday_color(i, color_white)
                    enter_cell(i + 1, w + 1, string(d + 1), background,
                               if first + d == today_of_y: 1 else: 0)
                    create_entries(background)
                    ts.goto_parent()
        ts.goto_parent()
        first += days

let month_rows = (12 + columns - 1) / columns
let first_year = (if year > 0: year else: this_year) + min(years, 0)
let count = abs(years) + 1
if count == 1:
    ts.new_document(columns, month_rows)
    ts.goto_root()
    create_months(first_year)
    ts.set_status_message("Created the planner of {first_year}")
else:
    // One year below the other, each with its grid of months.
    ts.new_document(1, count)
    ts.goto_root()
    for(count) i:
        ts.goto_child(i)
        ts.set_text(string(first_year + i))
        ts.set_style_bits(1)
        ts.create_grid(columns, month_rows)
        create_months(first_year + i)
        ts.goto_parent()
    ts.set_status_message("Created the planner of {first_year} to {first_year + count - 1}")
```
