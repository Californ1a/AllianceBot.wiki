#### Syntax: `role set|del @<mention> <role name>`
>Moderators can assign and remove roles from other users by \@mentioning them, if both they and the bot have the permission to do so.

##### Parameter(s):
* `set|del`
  * Whether to assign or remove the role.
* `@mention`
  * The user you want to assign or remove the role to/from.
* `role name`
  * The name of the role to assign or remove, case-sensitive.

##### Example(s):
* ModUser: `!role set @Cali Member`
  * This will assign the role `Member` to the user `Cali`.
* ModUser: `!role del @Cali Member`
  * This will remove the role `Member` from the user `Cali`.