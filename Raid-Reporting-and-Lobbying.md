## Reporting

Raids can be reported in any channel designated as a raid reporting channel by an admin.

Reports can be made by simply uploading a screenshot of the active raid boss or raid egg and Kyogre will do its best to identify all the needed information such as gym name, current time, boss or egg tier, and the hatch or expiration time.

Raids can also be reporting via command, and the raid reporting command is one of the most versatile commands available in Kyogre.

**Usage**: `!raid/r/re/egg/regg/raidegg <raid tier/pokemon> <gym name> [weather] [time]`

Kyogre will attempt to find a gym with the name you provide and create a separate channel for the raid report, for the purposes of organizing the raid.

Weather can be any of: `'none', 'extreme', 'clear', 'sunny', 'rainy', 'partlycloudy', 'cloudy', 'windy', 'snow', 'fog'`

Time is optional, and can be provided either as the number of minutes until the egg hatches/raid expires or as a timestamp in the form: hh:mm. For example, if reporting an egg the hatch time might be 2:45 or 10:17. It is not necessary to provide am or pm designations, and for times after noon the hour can be reported either in 12-hour or 24-hour notation.

*Note* Any raid that has already hatched should be reported using the boss name rather than it's egg tier. This is especially confusing when reporting legendary eggs, as many trainers will report simply with "5" rather than using the boss name.


***

## Raid Lobbies

Whenever a raid is reported, a new channel will be created known as a "raid lobby" to help trainers coordinate for that raid. A large number of commands are available within raid lobbies to indicate status, update raid information, and various other things.

### RSVP Commands

The 3 primary commands for RSVPing to a raid are `interested/maybe`, `coming`, `here`. Each of these commands can be used with a detailed description of the other trainers accompanying the person using the command. When specifying a party, the total size must always be provided first, then team counts can optionally be provided after with a number plus letter indicating team.

Examples:
* Trainer has a party of the same team or doesn't wish to indicate team and provides just a single number: `!maybe 3`
* Trainer has a party of multiple teams, total size is provided first followed by team breakdown: `!coming 5 3v 1m 1i`

`!interested/maybe/i`

Indicates that you might attend the raid or are interested if a large enough group forms.


`!coming/c`

Indicates that you're on the way to the raid.


`!here/h`

Indicates that you've arrived at the raid.


`!cancel/x`

Indicates that you are no longer interested or on the way.

### Starting a raid lobby
Once all trainers have arrived and are ready to start, a raid lobby can be initiated with the `!starting/s` command. If other trainers arrive after this time, they can join the lobby in progress with `!lobby` or request the group backout with `!backout`.


## Other raid lobby channel commands

**Usage**: `!shout <message>`

Kyogre will notify all trainers who have expressed interest and include your message. This command has a 2 minute cooldown and if it is used again within those 2 minutes the other trainers will not be notified but your message will still be sent.


**Usage**: `!timerset/ts [HH:MM] or [minutes]`

Sets the time that the egg will hatch or the raid will expire. If using the HH:MM format, provide the time the egg hatches or raid expires. Otherwise provide the number of minutes until the egg hatches or raid expires. For example: `!timerset 10:32`  `!ts 20`


**Usage**: `!starttime/st [HH:MM] or [minutes]`
Sets the time at which a group is planning to start a lobby. If using the HH:MM format, provide the time the group will start. Otherwise, provide the number of minutes until the group will start. For example: `!starttime 10:32`  `!st 20`

Only one start time is allowed at a time and any existing start time will be cleared by the `!starting` command


**Usage**: `!counters [pokemon] [weather] [user]`

Simulate a Raid battle with Pokebattler. If [user] is a valid Pokebattler user id, Kyogre will simulate the Raid with that user's Pokebox. Uses current boss and weather by default if available.


**Usage**: `!weather <weather>`

Sets the current weather at the gym's location.

Weather can be any of: `'none', 'extreme', 'clear', 'sunny', 'rainy', 'partlycloudy', 'cloudy', 'windy', 'snow', 'fog'`


**Usage**: `!changeraid <new pokemon or level>`

Used to change the raid to a different egg tier or boss. Can only be used by users with the manage_channels permission.


