# Number

* **randomNumber(min, max, decimals)** / (static)
   * **min** - The lower bound number of the range to use to create the number.
   * **max** - The upper bound number of the range to use to create the number.
   * **decimals** - How many decimal places the resulting number should contain. Default (0).

   Create a random number within the minimum and maximum range provided.

   `Number.randomNumber(1, 50);`

<div><br /></div>

* **roundToDecimal(decimals)** / (instance)

   Rounds the number to the number of decimals provided.

   `myMoney = myNum.roundToDecimal(2);`