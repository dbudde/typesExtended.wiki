**typesExtended** is a library that extends the base Javascript types by adding helper methods to the base types safely. The base types are first examined to see if a method already exists and if it does not exist, then the method is added.

# Static vs Instance
Each method that is added to a base type can be **static** based, **instance** based, or both. A static based method means that you do not need an instance of the object in order to run the method. The method can be called like:

`Boolean.doSomething();`

An instance based method on the other hand can only be called on an instance of a type:

`var myNum = Number(1);`

`myNum.doSomething();`

# Extended Types
* [Boolean Extended](https://github.com/dbudde/typesExtended/wiki/Boolean-Extended)
* [Date Extended](https://github.com/dbudde/typesExtended/wiki/Date-Extended)
* [Number Extended](https://github.com/dbudde/typesExtended/wiki/Number-Extended)
* [String Extended](https://github.com/dbudde/typesExtended/wiki/String-Extended)







