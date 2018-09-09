Definition of variables
------------------------

```lisp
(def some_var 13.56)

(def some_derived_var
     (* 3
        (/ some_var 2.5)))
```

Definition of functions
------------------------

```lisp
{mulBy2 (p0) (* p0 2)}

{square (x) (* x x)}

(def output (mulBy2 2))

(def output2 (mulBy2 3))

(def square_output (square 4))
```