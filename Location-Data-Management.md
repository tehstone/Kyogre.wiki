Admins have a variety of commands to look up info about the currently stored Pokestops and Gyms as well as commands to  add/edit/remove locations.

## Location Info

**Usage**: `!location_match_test/lmt <type (stop/gym)>, <name>, [region]`

Looks up all locations with a name matching the one provided of the type provided. Can optionally be filtered to a particular region.

Additionally the commands `!lmts` and `!lmtg` are available as a shortcut to the `!lmt` command so the type may be omitted.


## Location Management

**Usage**: `!location/loc add <type (gym/stop)>, <name>, <latitude>, <longitude>, <region>, [ex_eligible]`

Adds a new location to the database. ex_eligible is optional, but all other items are required.

*Note*: Order of information must be completely correct.


**Usage**: `!location/loc convert/c <pokestop>`

Changes a location stored as a Pokestop into a Gym. There is no command to reverse this. If run incorrectly or if for any reason a gym reverts to a Pokestop, the `delete` command should be used and the Pokestop should be re-added.


**Usage**: `!location/loc extoggle/ext <gym>`

Toggles the EX-eligible status of a gym.


**Usage**: `!location/loc changeregion/cr <type (stop/gym)>, <name>, <region>`

Changes the region of the provided location to the new region specified.


**Usage**: `!location/loc delete/del <type (stop/gym), <name>`

Removes the specified location from Kyogre's database.

*Note*: Does not prompt for confirmation, use with caution.