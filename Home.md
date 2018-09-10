Welcome to the Wooble wiki!

The Language
-------------

Wooble is an interpreted language in the Lisp family. If you've never encountered a lisp-like language before, I highly recommend perusing the [Wikipedia entry](https://en.wikipedia.org/wiki/Lisp_(programming_language)). The short explanation is that lisps have an inordinate amount of parentheses and have prefix notation (as opposed to infix or postfix). This can be quite a stumbling block for some people as the large amount of parentheses can be a little bewildering to some and possibly difficult to read.

Inspiration(s)
------------

Wooble is mainly inspired by [Clojure](https://clojure.org/), but with other influences ranging from Python, Scala, C++, and other languages I've worked with.

Quirks/Features
----------------

* Wooble doesn't really have a concept of variable scope. Every variable and function is, essentially, globally accessible. Not a bug, not a feature...a beature!

* All numbers are floats! No more haggling over whether you can divide an int by a float and what results! Simplicity! Floating point errors! Fun!

* Wooble doesn't really support recursion. There goes writing things in a functional paradigm...