## Division and remainder

A note on names and function of `Div`, `Rem`, and `DivRem`.

While there is generally no contention among programming languages as far as the quotient and remainder of positive operands are concerned, they do disagree when it comes to the quotient and remainder of negative operands. Here's a quick overview and comparison with other programming languages.

**`Div`** implements **truncating division**, that is,

*   it is the same as the `/` operator in Vim script, C, Java, JavaScript, the Python `decimal` module, Go, and Bash;
*   it is _not_ the same as the `/` operator in Ruby, Python (`//`), and Tcl, which implement floored division.

Similarly, **`Rem`**

*   is the same as the `%` operator in Vim script, C, Java, JavaScript, the Python `decimal` module, Go, Bash, and AWK;
*   it is also the same as `remainder` in Ruby, `rem` in Clojure, `rem` in Haskell, and `Rem` in Go's big integer library;
*   but it is _not_ the same as `%` in Python, Ruby, Perl, and Tcl, which implement floored division.

For `Div`, `Rem`, and `DivRem` the Java standard library class `java.math.BigInteger` is a close model in both name and behaviour: it has `divide`, `remainder`, and `divideAndRemainder`, which produce the same results as the corresponding functions of magnum.vim.
