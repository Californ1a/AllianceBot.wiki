#### Syntax: `config --<prefix|membrole|modrole|adminrole> [<prefix>|<member role>|<moderator role>|<admin role>]`
>Set server config. Only the server owner (and bot owner) can use this command until an admin role name is defined. Once an Admin role name is defined, then anyone in the Admin role can use this command.

##### Parameter(s):
* `prefix`
  * Command prefix to use in the server 
* `membrole`
  * Name of the role to have perm level 1  
* `modrole`
  * Name of the role to have perm level 2  
* `adminrole`
  * Name of the role to have perm level 3  

##### Example(s):
* Admin: `!config --prefix ~ --membrole Member --modrole Moderator --adminrole Admin`
  * This would set all of the config options, however, it is also possible to only edit need needed change:
* Admin: `!config --adminrole Admin`
  * This would only set the admin role.
* Admin: `!config --modrole Mod --prefix #`
  * This would set the prefix and moderator role.