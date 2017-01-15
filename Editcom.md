#### Syntax: `editcom <command name> <mod-only> <reply-in-pm> <message>`
>Edit already-existing custom commands.

##### Parameter(s):
* `command name`
  * Name of command without prefix.
* `mod-only (true|false)`
  * Make it so only Moderators can use the custom command.
* `reply-in-pm (true|false)`
  * Reply in a PM rather than in-channel.
* `message`
  * The message to be sent when the command is given.

##### Example(s):
* ModUser: `!editcom spook false false BOO! Scared ya!`
  * The custom command to edit would be `!spook` which would be enabled for all members to use, would reply in-channel, and the returned message would be `BOO! Scared ya!`.