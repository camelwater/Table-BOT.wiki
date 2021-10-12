
#### These are the only commands you really *need* to know.

```
?start [format] [numTeams] (rxx|<miiName>,...) (gps=3) (sui=no)
``` 
ex. `?start 5v5 2 camelwater123 beffjeff sui=yes gps=5` - starts a 5v5 with 2 teams table watching a room with the players "beffjeff" and "camelwater123" that will ignore large finish times and have 5 gps

Starts a table with the given format, number of teams, and GPs (defaults to 3). You can include search parameters here for the room that you would like to table and skip the next step.
#

```
?search [mii|rxx] [<miiName>,...|rxx]
```
ex. `?search mii camelwater123, beffjeff` - searches for a room on Wiimmfi with the players "camelwater123" and "beffjeff", and if found, will begin tabling the room

Keep in mind that if your search parameters are too broad (such as providing a common mii name like "Player"), you will need to provide better parameters to narrow your search. So, either more mii names or unique mii names.

#

```
?picture (byrace/race) (showlargetimes=no)
```
ex. `?picture byrace showlargetimes=yes` - displays a table picture organized into single races and with large finish time warnings included

Display a table picture of the room. `byrace/race` is an optional argument that can be included if you would like to see the table scores organized by each race (by default it is every gp, which is every 4 races). `showlargetimes` is another optional argument that will override your server's `IgnoreLargeTimes` setting and your own table's `showlargetimes` setting just for this table picture.
