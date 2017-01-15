#### Syntax: `rip (<key>|list|add|del) (<quote>)`
>Obtain rip quotes either randomly or via keyword search. Using no parameters returns a random quote. Moderators can add and remove quotes from the list.

##### Parameter(s):
* `key`
  * Supply a keyword to search for a specific quote.
* `list`
  * Obtain a complete list of all the quotes in PM.
* `add`
  * Insert the `quote` into the list of quotes.
* `del`
 * Remove the `quote` from the list of quotes.
* `quote`
  * The quote to be added to the list or removed from the list. For deletion, it must be an exact match. Use `list` and copy+paste from the full list.

##### Example(s):
* RegUser: `!rip nitro`
  * Return a rip message matching `nitro`.
* ModUser: `!rip add Failure!`
  * Add the quote `Failure!` to the list of rip quotes.
* ModUser: `!rip del Totally Awesome!`
  * Remove the quote `Totally Awesome!` from the list of rip quotes.