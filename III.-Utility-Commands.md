#### These commands can be used to edit the table, whether it be to correct other table errors or to enforce a custom ruleset - such as penalizing players.

```
?edit [playerNum] [gpNum] [score]
```
ex. `?edit 2 1 +15` - adds 15 points to player 2's GP 1 score

#

```
?pen [playerNum] [pen]
```
```
?unpen [playerNum] [pen]
```
ex. `?pen 2 5` - adds a -5 penalty to player 2

#

```
?teampen [teamName|teamNum] [pen]
```
```
?teamunpen [teamName|teamNum] [pen]
```
ex. `?teampen Hello 20` - adds a -20 penalty to team "Hello"

#

```
?removerace (raceNum=lastRace)
```
ex. `?removerace 3` - removes race 3 from the table

#

```
?mergeroom [rxx|<miiName>,...]
```
ex. `?mergeroom r1234567` - merges room r1234567 with the current room

#

```
?sub [subOutNum] [subOutRacesPlayed] [subInNum]
```
ex. `?sub 2 4 13` - substitutes player 13 for player 2 after 4 races played

#
```
?editsub [playerNum] [races] [in|out] (outIndex=last)
```
ex. `?sub 3 5 out` - changes the races played for player 3's subbed-out player to 5

#

```
?changename [playerNum] [name]
```
ex. `?changename 2 H` - changes player 2's name to "H"

#

```
?changetag [playerNum] [tag]
```
ex. `?changetag 5 Z` - changes player 5's tag to "Z"

#

```
?edittag [tagName|tagNum] [tag]
```
ex. `?edittag Helo Hello` - edits tag "Helo" to "Hello"

#

```
?tags [tag] [<playerNum>,...]
```
ex. `?tags Z 1 2 / B 3 4` - edits players 1 and 2 tags to "Z" and players 3 and 4 tag to "B"

#

```
?style [styleChoice]
```
```
?graph [graphChoice]
```
ex. `?style default` - changes the table's style/theme to the default

#

```
?showlargetimes [yes|no]
```
ex. `?showlargetimes yes` - enables large finish time warnings

#

```
?undo (all)
```
```
?redo (all)
```
ex. `?undo` - undoes the last table modification

#

```
?reset
```
