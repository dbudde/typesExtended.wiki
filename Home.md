**typesExtended** is a library that extends the base Javascript types by adding helper methods to the base types safely. The base types are first examined to see if a method already exists and if it does not exist, then the method is added.

# Static vs Instance
Each method that is added to a base type can be **static** based, **instance** based, or both. A static based method means that you do not need an instance of the object in order to run the method. The method can be called like:

`*Boolean.doSomething();*`

An instance based method on the other hand can only be called on an instance of a type:

`*var myNum = Number(1);*`

`*myNum.doSomething();*`

# Boolean
* **toBoolean()** / (static)

   Converts the following into a Boolean. String case does not matter. (true, false, "true", "false", 0, 1, "0", "1", "Yes", "No)

   Ex: `Boolean.toBoolean("Yes");`






