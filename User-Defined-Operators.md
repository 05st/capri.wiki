Capri is designed with extensibility in mind. Because of that, defining your own operators is a key feature that it offers.
## Defining Operators
Defining an operator is similar to defining a function, except you must specify a fixity and precedence.
```
// Example exponentiation operator
op infixr 10 ** (base, exp) {
    mut exp_ := exp;
    mut res := 1;
    while exp_ > 0 {
        res = res * base;
        exp_ = exp_ - 1;
    };
    return res;
};

// 2 ** 6 = 64
```
All possible fixities are: `infix` `infixl` `infixr` `prefix` `postfix`. The precedence can be an arbitrarily large positive integer.
## Built-in Operators Precedence
For reference, here is a table of built-in operators and their precedence:
| Operators | Precedence |
| --------- | ---------- |
| * /       | 10         |
| + -       | 5          |
| > >= < <= | 4          |
| == !=     | 3          |
| &&        | 2          |
| \|\|      | 1          |