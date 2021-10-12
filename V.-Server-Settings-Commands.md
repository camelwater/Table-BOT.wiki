#### These commands are used to configure server settings for Table BOT.

```
?prefixes
```
Lists your server prefixes. Default server prefixes are `?` and `!`. Each server can have up to 5 custom prefixes excluding Table BOT's mention, which will always be a prefix and cannot be changed.

#

```
?prefix [set|add|remove|reset] [prefix]
```
ex. `?prefix add >` - adds `>` as a server prefix that Table BOT will respond to

Set, add, and remove server prefixes with this command. `set` sets your server prefix to what you input, erasing all other prefixes. Essentially, use this if you want to quickly set only one prefix. `add` is pretty self-explanatory: you can add up to 5 custom prefixes. `remove` is also self-explanatory, but if you decide to remove all your prefixes, you must use Table BOT's mention as a prefix. `reset` resets your server prefixes to default (you do not have to provide the `prefix` parameter).

#

```
?settings
```
Displays your server's current settings.

#

```
?set [settingName|reset] [value]
```
ex. `?set IgnoreLargeTimes FFA, 3v3, 5v5+` - sets the server setting `IgnoreLargeTimes` to `FFA, 3v3, 5v5, 6v6`

Configures a specific server setting. Don't worry about case-sensitivity, settings are case-insensitive. The `reset` argument resets all server settings to default if no specific setting is provided after it. If a setting value is provided after it, then only that specific setting will be reset to default (ex. `?set reset` vs. `?set reset IgnoreLargeTimes`).

#
## Configurable Server Settings
>Here are all of Table BOT's configurable server settings. Keep in mind that much of these settings are *defaults*, meaning they can be overridden by individual tablers. The defaults just allow for a better experience for those who don't want to manually override Table BOT's factory defaults by including the specific parameters for each table every time.

##### `IgnoreLargeTimes` 

Configure how/when tables in your server suppress large finish time warnings. For example, let's say you want to make tables in your server ignore large finish times only if they are 5v5 or 6v6 wars. By setting your `IgnoreLargeTimes` setting to `5v5+`, that is what would happen. Alternatively, let's say you want to only ignore large finish times for 3v3s. You would then set the setting to `3v3`. And finally, you can even be very selective about which formats to suppress large finish time warnings for: by separating your setting value with commas, you can include multiple different formats. To illustrate, `2v2, 5v5+` would ignore large finish time warnings for 2v2s, 5v5s, and 6v6s.

**Overridden in:** `?start`, `?showLargeTimes`, `?pic`

**Setting values:** `Always, Never, FFA, FFA+, 2v2, 2v2+, 3v3, 3v3+, 4v4, 4v4+, 5v5, 5v5+, 6v6`

#
##### `graph`

Configure the default graph choice for tables in your server. The graph is attached as a footer on the table picture from https://gb.hlorenzi.com/table. Note that the `Difference` setting will only apply to tables that have 2 teams. So if someone is tabling a 3v3 with 4 teams, the server's default graph setting of `Difference` will not apply.

**Overridden in:** `?graph`

**Setting values:** `None, Absolute, Difference`

#
##### `style`

Configure your server's default table style (also called theme). Unfortunately, currently you can only choose from a limited selection of preset styles, but hopefully once https://gb2.hlorenzi.com/table is out of beta, there will be much greater opportunities for further customization.

**Overridden in:** `?style`

**Setting values:** `Default, Dark, Rank, MKU, 200L, Americas, Euro, Japan, CWL, Runners, MKWorlds`
 