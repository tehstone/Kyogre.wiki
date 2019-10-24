When a full change over of tasks occurs it may be quicker to rebuild the `questdata.json` file, delete `questtable` from the db, and restart Kyogre. At some point commands will be added to facilitate this change over.

For events which add only a handful of research tasks, the following commands should prove sufficient.
A common workflow for this is to add each task, noting the returned IDs along the way. Then add each reward, using the IDs gathered previously. Alternately you can provide a JSON string detailing the rewards when adding a task.

*Note that these commands are only available when self-hosting.*


***

## `quest info`
**Usage**: `!quest info <name>` or `!quest info <id>`

Look up a quest by name or ID, returning the quest ID and details
        

## `quest add`
**Usage**: `!quest add <name>[, reward_pool]`

Add a new quest and associated reward pool, separated by comma.
Reward pool should be provided as a JSON string. If not provided, an empty default will be used.


## `quest remove`
**Usage**: `!quest remove <id>`

Remove a quest by its ID
        

## `rewards add`
**Usage**: `!rewards add <ID>, <type>, <value>`

Adds a reward to reward pool for a given quest using provided comma-separated values. ID must correspond to an existing quest.

Type can be one of: encounter, stardust, xp. Or it will be assumed to be an item.


## `rewards remove`
**Usage**: `!rewards remove <ID>, <type>, <value>`

Removes a reward to reward pool for a given quest using provided comma-separated values.ID must correspond to an existing quest.

Type can be one of: encounter, stardust, xp. Or it will be assumed to be an item.