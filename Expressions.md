An expression is something that has a value. In Capri, nearly everything is an expression.
```
123

true

false

() // Unit

{
    abc;
    xyz;
    12.34
} // This code block evaluates to 12.34

if cond a b

match xyz {
    // ...
}
```
By default, code blocks will evaluate to `()` (the only value with type `unit`) if no result expression is given. The same applies to `else` branches in if-expressions.
