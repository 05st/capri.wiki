Since Capri aims to be a functional programming language, it is essential that functions can be defined recursively (in terms of themselves).
## Defining Recursive Functions
```
fn factorial(n)
    if n <= 1
        1
    else
        n * factorial(n - 1);
```
