Wooble Keywords
--------------

Wooble, like all languages, has certain reserved keywords/symbols (with possibly more to come in the future as development continues). They are as follows:

``def``

Defines a variable. Usage: ``(def SYMBOL EXPRESSION)``

``*``

Product of an arbitrary number of numbers. Usage: ``(* NUMBER+)``

``-``

Subtraction. Again, this is for an arbitrary number of numbers. For two numbers this amounts to just subtraction. For more than 2, subtraction occurs from left to right. For the curious, this is implemented as a reduce operation. Usage: ``(- NUMBER+)``

``+``

Addition or summing. Again, for an arbitrary number of numbers and is a reduce operation. Usage: ``(+ NUMBERS+)``

``/``

Division for an arbitrary number of numbers. As with multiplication, addition, and subtraction, this is a reduce operation. Usage: ``(/ NUMBERS+)``

Function Syntax
----------------

Functions in Wooble are denoted by brackets. The function syntax is structured as follows:

    {my_function (parameter1 parameter2) (operator input1 input2 input3)}

WIP/Wishlist Features
----------------------

* Loops

* Access to attributes/methods for the underlying Python objects

* Expanded set of data structures such as: lists, sets, dictionaries, etc

* `if`/`else`/`while` logic

* Exception handling (perhaps with a custom error)