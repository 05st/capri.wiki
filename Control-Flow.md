Capri provides a few control flow expressions/statements. At the moment, they are if expressions, match expressions, and while loops.
## If Expressions
If expressions are used to branch control flow based on a condition.
```
// Examples
if 2+3 == 5
    println("2+3 = 5");

xyz := if true { false } else true;
```
The `else` branches are optional. If they are omitted, they are equivalent to `()`.
## Match Expressions
Match expressions are useful for pattern matching, especially with algebraic data types.
```
res := match 123 {
    1 => "It's 1",
    2 => "It's 2",
    _ => "It's not 1 or 2"
};
```
There are currently 4 types of patterns: literals, variables, value constructors, and wildcards.
## While Loops
```
mut x := 1;
while x <= 100 {
    println(x);
    x = x + 1;
};
```
