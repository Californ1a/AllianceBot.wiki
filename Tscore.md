#### Syntax: `tscore (<@mention>|board|b|set|give) (<@mention>) (<score>)`
>Obtain your or other's score and rank, Moderators can set the score of others.

##### Parameter(s):
* `@mention`
  * Mention the user to obtain the rank/score for. This is also used for Moderators along with the `set` command to say which user to set the score for. 
* `board`
  * View the current top players who have the highest scores.
* `b`
  * Same as `board`.
* `set`
  * Set a user's score to a specific amount, or remove them from the board if negative.
* `give`
  * Same as `set` but add or subtract relative to the user's current score.
* `score`
 * For Moderators, the amount to set or give score for the mentioned user.

##### Example(s):
* RegUser: `!tscore`
  * Display your current rank and score.
* RegUser: `!tscore b`
  * Display the current scoreboard.
* ModUser: `!tscore set @Alliance 10`
  * Set Alliance's score to 10.
* ModUser: `!tscore set @Alliance 0`
  * Remove Alliance from the board.
* ModUser: `!tscore give @Alliance 10`
  * Add 10 to Alliance's current score.
* ModUser: `!tscore give @Alliance -10`
  * Remove 10 from Alliance's current score.