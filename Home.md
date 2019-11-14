Tictac-Track
============

Simple but powerful timesheet recorder for the commandline
----------------------------------------------------------

## Zero Installation, No Dependencies

* The application consists from a single executable file
* No server or database needed: Timetracking entries are recorded directly to an HTML file
* No background processes: Starting a new entry just records the current time, than tictac-track gets out of your way
* A default configuration file is created on first run


Features
--------

* Works directly from CLI, on Linux and Mac OS (not tested on Windows)
* Stores all work entries into an HTML file, ready to be printed
* CLI viewer: The timesheet can be viewed pretty-printed user-friendly formatted, directly within CLI
* No external editor needed: Entries can be edited directly from CLI (start/end-time, comment, task)
* Task-reference and comments: Timesheet entries contain start- and end-time and optionally a task-number and comment
* Search filter: The CLI viewer can use search filters (by date, week, month, task-number, comment)
* Time sum calculation: Recorded work times are additionally summed: per entry / task per day / day / filtered view / in total
* Overtime saldo: Required vs. recorded work time per day is calculated automatically
* Timesheet entries can be merged, split and deleted from the commandline
* Automatic backup / undo option: Before modifications are done, a backup of the timesheet is recorded,
  every modification command can be undone. Note: currently only one previous command can be undone.
* Terminal color themes: There are several color presets built-in to support different terminal color palettes
* Export: Timesheets can be exported to a CSV file
* External URL-linking: Referenced items can be dynamically opened in web-browser: all tasks of a day / week / month
* Timesheet can be recorded in multiple languages (de, dk, en, es, fi, fr, hu, it, lv, nl, no, pl, pt, ro, ru, sv, tr)
