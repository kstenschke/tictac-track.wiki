Commands Overview
-----------------

* For every command there is also a 1 or 2 letter shortcut.
* For every command there is a help topic with more detailed information and various usage examples.
  Example: More detailed help on the `start` (or `s`) command is displayed via: `./ttt h s`


### 1. Record work entries:

| Command          | Description
|------------------|-------------------------------------------------------------------------------
| start / s        | Start tracking new work entry
| pause / stop / p | Stop currently running entry
| resume / r       | Start new work entry at current time, w/ task and comment from previous entry


### 2. Update recorded entries:

| Command           | Description
|-------------------|-------------------------------------------------------------------------------
| start / s         | Update start-time of given entry
| stop / pause / p  | Update end-time of given entry
| day / d           | Add a full-day entry, useful to log days of e.g. absence, sickness, etc.
| comment / c       | Unset or append to comment of given entry
| task / t          | Update task-number of given entry
| split / sp        | Split given entry at given duration into two
| merge / m         | Merge given entry w/ the following entry
| remove / rm       | Remove given entry / given amout of latest entries / all entries
| undo / z          | Undo last entry creation / modification
| recalculate / rc  | Recalculate all duration sums (per entry, per task per day, per day)


### 3. View and export timesheet and tasks:

| Command           | Description
|-------------------|-------------------------------------------------------------------------------
| browse / b        | Open timesheet in web browser
| view / v          | Display timesheet in commandline
| week / w          | Display week out of timesheet in commandline
| csv               | Export timesheet to CSV file
| url / u           | Open external task URL in web browser
| dayTasks / ud     | Display tasks of day sequentially in CLI and web browser


### 4. Meta Commands:

| Command           | Description
|-------------------|-------------------------------------------------------------------------------
| date / D          | Display date at given offset of days
| help / h          | Describe usage of this program
| version / V       | Display installed version of this program

