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

```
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

### Calendar of the current year

This Lobster script creates a calendar of the current year in a new TreeSheets document. The 12 months are laid out in a 3×4 grid, and each month is a sub-grid with:

- the ISO 8601 calendar week (CW) in front of every week, so the first days of January can belong to the last week of the previous year
- weeks starting on Monday
- Saturdays in light orange and Sundays in light red
- today's date in bold

To use it, save the script as `Calendar.lobster` and run it with **Script > Run...**, or add it to the Script menu with **Script > Add...** (Ctrl+Alt+L). The month and weekday names are in two arrays at the top of the script, so they are easy to translate, and the colors are defined right below them.

```lobster
// This example script creates a calendar of the current year in a new document.

// Each month is a grid with the ISO 8601 calendar week (CW) in front of every week, Saturdays and
// Sundays are colorized, and today is bold.

import std
import color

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

// Find the year and day of the year (0 = January 1st) of today, counting from 1970-01-01.
var year = 1970
var today = ts.get_current_time() / 86400000
var jan1 = 0  // Days from 1970-01-01 to January 1st of year.
while today >= days_in_year(year):
    today -= days_in_year(year)
    jan1 += days_in_year(year)
    year++

// 1970-01-01 was a Thursday, so weekday 3 when Monday is 0.
let jan1_weekday = (jan1 + 3) % 7

// The ISO week of a day is the week of the Thursday in it: the n-th Thursday of a year is in
// week n, so a Thursday on day 0-6 is in week 1. day can be outside the year.
def calendar_week(day):
    var thursday = day - (jan1_weekday + day) % 7 + 3
    if thursday < 0: thursday += days_in_year(year - 1)
    elif thursday >= days_in_year(year): thursday -= days_in_year(year)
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

ts.new_document(3, 4)
ts.goto_root()
var first = 0  // Day of the year of the first day of the month.
for(12) m:
    let days = days_in_month(year, m)
    let offset = (jan1_weekday + first) % 7
    let weeks = (offset + days + 6) / 7
    ts.goto_child(m)
    ts.set_text("{month_names[m]} {year}")
    ts.set_style_bits(1)
    ts.create_grid(8, weeks + 1)
    set_cell(0, 0, "CW", header_color, 1)
    for(day_names) name, i: set_cell(i + 1, 0, name, weekday_color(i, header_color), 1)
    for(weeks) w:
        set_cell(0, w + 1, string(calendar_week(first + w * 7 - offset)), header_color, 0)
        for(7) i:
            let d = w * 7 + i - offset
            if d >= 0 and d < days:
                set_cell(i + 1, w + 1, string(d + 1), weekday_color(i, color_white),
                         if first + d == today: 1 else: 0)
    ts.goto_parent()
    first += days
ts.set_status_message("Created the calendar of {year}")
```

### Calendar of any year

This Lobster script creates a calendar of a year in a new TreeSheets document. The 12 months are laid out in a 3×4 grid, and each month is a sub-grid with:

- the ISO 8601 calendar week (CW) in front of every week, so the first days of January can belong to the last week of the previous year
- weeks starting on Monday
- Saturdays in light orange and Sundays in light red
- today's date in bold

By default it creates the calendar of the current year. For another year, change the `year` line at the top of the script, e.g. `let year = 2030`.

To use it, save the script as `Calendar.lobster` and run it with **Script > Run...**, or add it to the Script menu with **Script > Add...** (Ctrl+Alt+L). The month and weekday names are in two arrays at the top of the script, so they are easy to translate, and the colors are defined right below them.

```lobster
// This example script creates a calendar of a year in a new document.

// Each month is a grid with the ISO 8601 calendar week (CW) in front of every week, Saturdays and
// Sundays are colorized, and today is bold.

import std
import color

let year = 0  // The year of the calendar, e.g. 2030, or 0 for the current year.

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

// Find the current year and the day of the year (0 = January 1st) of today, counting from
// 1970-01-01.
var this_year = 1970
var today = ts.get_current_time() / 86400000
while today >= days_in_year(this_year):
    today -= days_in_year(this_year)
    this_year++
let cal_year = if year > 0: year else: this_year
if cal_year != this_year: today = -1

// The weekday of January 1st (Monday is 0), with Gauss's algorithm.
let y1 = cal_year - 1
let jan1_weekday = (y1 % 4 * 5 + y1 % 100 * 4 + y1 % 400 * 6) % 7

// The ISO week of a day is the week of the Thursday in it: the n-th Thursday of a year is in
// week n, so a Thursday on day 0-6 is in week 1. day can be outside the year.
def calendar_week(day):
    var thursday = day - (jan1_weekday + day) % 7 + 3
    if thursday < 0: thursday += days_in_year(cal_year - 1)
    elif thursday >= days_in_year(cal_year): thursday -= days_in_year(cal_year)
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

ts.new_document(3, 4)
ts.goto_root()
var first = 0  // Day of the year of the first day of the month.
for(12) m:
    let days = days_in_month(cal_year, m)
    let offset = (jan1_weekday + first) % 7
    let weeks = (offset + days + 6) / 7
    ts.goto_child(m)
    ts.set_text("{month_names[m]} {cal_year}")
    ts.set_style_bits(1)
    ts.create_grid(8, weeks + 1)
    set_cell(0, 0, "CW", header_color, 1)
    for(day_names) name, i: set_cell(i + 1, 0, name, weekday_color(i, header_color), 1)
    for(weeks) w:
        set_cell(0, w + 1, string(calendar_week(first + w * 7 - offset)), header_color, 0)
        for(7) i:
            let d = w * 7 + i - offset
            if d >= 0 and d < days:
                set_cell(i + 1, w + 1, string(d + 1), weekday_color(i, color_white),
                         if first + d == today: 1 else: 0)
    ts.goto_parent()
    first += days
ts.set_status_message("Created the calendar of {cal_year}")
```




