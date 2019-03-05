# String

* **insert(value, position)** / (instance)
   * **value** - The string value to insert into the current string.
   * **position** - The position to insert the string value into. 0 represents the front of the string; 1 after the first character; and so on.

   Inserts a string into the current string at a set position.

   `myString.insert(" is awesome", 5);`

<div><br /></div>

* **left(count)** / (instance)

   Returns a specific (**count**) number of characters from the beginning (left) of the string.

   `myString.left(4);`

<div><br /></div>

* **repeat(count)** or **repeatString(count)** / (instance)
   * **count** - The number of times to repeat the current string.

   Repeats a string a given number of times.

   `String("Everything is awesome! ").repeat(1000);`

<div><br /></div>

* **right(count)** / (instance)

   Returns a specific (**count**) number of characters from the end (right) of the string.

   `myString.right(7);`

<div><br /></div>

* **trim()** / (instance)

   Trims all white space from the beginning and end of the current string.

   `myString.trim();`