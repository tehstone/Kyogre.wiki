# Invite Role

The primary use case for this feature originally was to assign a regional role based on a particular invite link so that each region could use its own invite link and new members using each link would automatically have access to that region's channels.


Note that in order to use this feature, invite tracking must be enabled.


***
## `inviterole add`
**Usage**: `!inviterole/ir add <code> <role>`

Sets a role to be assigned to users joining with the provided code. 
Code must be the last part of a discord invite link.
Role must be a role already existing on the server.


## `inviterole remove`
**Usage**: `!inviterole/ir remove <code>`

Deletes the role assignment for the code provided.
Code must be the last part of a discord invite link.


## `inviterole update`
**Usage**: `!inviterole/ir update/up <code> <role>`

Updates the role assignment for the code provided
Code must be the last part of a discord invite link.
Role must be a role set up on the server.


## `inviterole list`
**Usage**: `!inviterole/ir list`

Lists all invite role assignments created.