By default, all variables are immutable. This means you cannot assign to them.
```
x := "hello";
x = "goodbye"; // ERROR: 'x' is immutable
```
## Declaring as Mutable
To declare a variable as mutable, prepend the `mut` keyword before the variable identifier.
```
mut x := "hello";
x = "goodbye";
```
