## `mentiontoggle`
**Usage**: `!mentiontoggle/mt <role>`

Enables or disables the "role can be tagged" setting for the role provided.


## `welcome`
**Usage**: `!welcome [@member]`

Test welcome on yourself or mentioned member


## `announce`
**Usage**: `!announce/say [message]`

Prompts to provide a title, if no message provided will prompt for message, prompts for destination channel.


## `archive`
**Usage**: !archive

Marks a raid channel for archival.


## `addjoin`
**Usage**: `!addjoin/aj <discord invite link> [region]`

Adds a join link for the region provided so it can be access with `!join <region>`. If no region is provided, will set the default invite link. Be careful not to change the default link unintentionally!


## `grantroles`
**Usage**: `!grantroles/gr <member> <role(s)>`

Provide a username followed by 1 or a list of role names and those roles will be assigned to that user.


## `ungrantroles`
**Usage**: `!ungrantroles/ug <member> <role(s)>`

Provide a username followed by 1 or a list of role names and those roles will be removed from that user.


## `get prefix`
Returns the current command prefix for this server.


## `get perms`
Show Kyogre's permissions for the guild and channel.



### The following commands are only available when running a self hosted instance.

## `eval`
Evaluates python code within the bot environment. Useful for debugging and viewing current state of the configuration and report dictionaries.


## `save`
Saves the various config and data files.


## `restart`
Saves the bot state and restarts.


## `exit`
Saves and shuts down the bot.


## `load`
**Usage**: `!load <extension> [,*extensions]`

Loads new extensions into Kyogre without requiring a restart.


## `reload`
**Usage**: `!reload <extension> [,*extensions]`

Reloads extensions already loaded.


## `unload`
**Usage**: `!unload <extension> [,*extensions]`

Unloads extensions already loaded.


## `outputlog`
"""**Usage**: `!outputlog/opl`

Replies with a file download of the current log file(s)."""


## `reload_json`
**Usage**: `!reload_json`

Reloads the JSON files for the server. Useful to avoid a full restart if boss list changed


## `raid_json/raiddata/rd`
Displays the current raid bosses.


### `raiddata/rd add`
**Usage**: `!raiddata add 3 Mr Mime, Jynx, Alolan Raichu`

Adds all pokemon provided as arguments to the specified raid level in the raid data.


### `raiddata/rd replace/rp`
**Usage**: `!raiddata replace 4 Tyranitar, Absol, Alolan Marowak`

All pokemon provided will replace the specified raid level in the raid data.


### `raiddata/rd remove/rm/delete/del`
**Usage**: `!raiddata remove 2 Sneasel, Sableye`

All pokemon provided will be removed from the specified raid level in the raid data.


### `raiddata/rd save`
**Should be run after using any of the add/replace/remove commands to save the current boss list.**


### `raiddata/rd populate/pop`
Sets the current raid boss list to whatever is listed on TSR's Raid boss list. Use sparingly.