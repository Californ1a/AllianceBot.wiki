#### Syntax: `num [min|max] [min|max]`
>Start a random number guessing game, with custom min and max, lasts 15s. Default is between 1 and 10.

##### Parameter(s):
* `min`
  * Minimum number to be guessed.
* `max`
  * Maximum number to be guessed. Min and max must be at least 50 apart.

##### Example(s):
* RegUser: `!num 0 100`
  * This would start a number guess game between 0 and 100.
* RegUser: `!num`
  * This would start a number guess game between 0 and 10.