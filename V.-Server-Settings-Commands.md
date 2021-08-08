#### These commands are used to configure server settings for Table BOT.

```
?prefixes
```

#

```
?prefix [set|add|remove] [prefix]
```

#

```
?settings
```

#

```
?set [settingName] [value]
```

#
### Configurable Server Settings
>Here are all of Table BOT's configurable server settings. Keep in mind that much of these settings are *defaults*, meaning they can be overridden by individual tablers. The defaults just allow for a better experience for those who don't want to manually override Table BOT's factory defaults by including the specific parameters for each table every time.

##### `IgnoreLargeTimes` 

Configure how/when tables in your server suppress large finish time warnings. For example, let's say you want to make tables in your server ignore large finish times only if they are 5v5 or 6v6 wars. By setting your `IgnoreLargeTimes` setting to `5v5+`, that is what would happen. Alternatively, let's say you want to only ignore large finish times for 3v3s. You would then set the setting to `3v3`. And finally, you can even be very selective about which formats to suppress large finish time warnings for: by separating your setting value with commas, you can include multiple different formats. To illustrate, `2v2, 5v5+` would ignore large finish time warnings for 2v2s, 5v5s, and 6v6s.

**Overridden in:** `?start`, `?showLargeTimes`, `?pic`

**Setting values:** `Always, Never, FFA, FFA+, 2v2, 2v2+, 3v3, 3v3+, 4v4, 4v4+, 5v5, 5v5+, 6v6`

#
##### `graph`

Configure the default graph choice for tables in your server. The graph is attached as a footer on the table picture from https://gb.hlorenzi.com/table. note that the `Difference` setting will only apply to tables that have 2 teams. So if someone is tabling a 3v3 with 4 teams, the server's default graph setting of `Difference` will not apply.

**Overridden in:** `?graph`

**Setting values:** `None, Absolute, Difference`

#
##### `style`

Configure your server's default table style (also called theme). Unfortunately, there is a limited selection of preset styles, but hopefully once https://gb2.hlorenzi.com/table is out of beta, there will be much greater opportunities for further customization.

**Overridden in:** `?style`

**Setting values:** `Default, Dark, Rank, MKU, 200L, Americas, Euro, Japan, CWL, Runners, MKWorlds`
 