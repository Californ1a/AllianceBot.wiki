#### Syntax: `bet <amount> <possible bet>`
>Roulette betting, bet on as many different places as you like until betting duration ends.

##### Parameter(s):
* `amount`
  * Amount of points to bet 
* `possible bet`
  * Place to bet on. Possibilites below.

##### Reference Table:
* http://i.imgur.com/949rfyc.png

##### Possible bet locations:
* [1to18, 19to36, even, odd, red, black]
  * 1:1 payout
* [1st12, 2nd12, 3rd12, 1rd, 2rd, 3rd]
  * 2:1 payout
* [Xline]
  * 5:1 payout, where X is first number of first row, betting on two rows (i.e. 4line bets on 4,5,6,7,8,9 and 25line bets on 25,26,27,28,29,30)
* [5num]
  * 6:1 payout, bets on 0,00,1,2,3
* [Xcorner]
  * 8:1 payout, where X is top left corner when betting on 4 numbers (i.e. 17corner bets on 17,18,20,21)
* [Xstreet, basket]
  * 11:1 payout, where basket bets on 0,00,2, or where X is first number of the row to bet on (i.e. 22street bets on 22,23,24)
* [XsplitY]
  * 17:1 payout, where X is any number and Y is a neighboring number (i.e 35split32 bets on 35 and 32)
* [X]
  * 35:1 payout, where X is any individual number

##### Example(s):
* RegUser: `!bet 10 0split00`
  * This would bet 10 points on the split between 0 and 00.
* RegUser: `!bet 5 1rd`
  * This would bet 5 points on the first column.
* RegUser: `!bet 20 4line`
  * This would bet 20 points on the lines [4,5,6] and [7,8,9]