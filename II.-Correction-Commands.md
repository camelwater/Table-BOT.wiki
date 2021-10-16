#### These commands are used to correct the table. These commands are sometimes necessary, as the [website from which room data is scraped from](https://wiimmfi.de) is regularly unreliable and may report information that contradicts actual in-game results. Remember, your in-game results will **always** be correct over the table's results, except in exceedingly rare cases of extremely high lag (in which case everyone in the room should compare results).

```
?dc [dcNum] ["on"/"during"|"off"/"before"]
```
ex. `?dc 1 on` - sets the DC status of player 1 to "on"

This command is used to set the DC status of a player to either on/during or off/before. If a player is not on the results screen, that means they DCed before the race, and if they are on the results screen that means they DCed during the race. Use this command if the table reports a different DC status than what you saw on your results screen - your results screen is always right, whereas Wiimmfi can be wrong.
#

```
?editplacement [raceNum] [playerNum] [position]
```
ex. `?editplacement 2 5 3` - edits player 5's race 2 position to 3rd

Use this command to correct incorrect placements. This is most commonly necessary if 2 or more races have the exact same finish time. Check your results screen against the table's results, as again, your results screen will always be correct.
#
```
?changeroomsize [raceNum] [roomSize]
```
ex. `?changeroomsize 2 12`

This command manually changes the room size of a particular race, overriding the actual number of players. This command only needs to be used when the table's DC status of player(s) in a particular race are incorrect, but the table doesn't tell you who DCed. This doesn't happen often, in all other cases, it is heavily advised to use the `?dc` command.
