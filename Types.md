Capri is a statically typed programming language. So far, we didn't explicitly annotate any functions or variables because it also features type inference.
## Primitive Types
There are a handful primitive types. All primitive types start with a lowercase letter.
- `i8` `i16` `i32` `i64` (Signed Integers)
- `u8` `u16` `u32` `u64` (Unsigned Integers)
- `f32` `f64`
- `str` `char`
- `bool` `unit`
## Type Annotations
Optionally, we can provide explicit type annotations for function and variable declarations.
```
example: i32 := 123;
```
```
fn factorial(n: i32): i64
    if n <= 1
        1
    else
        n * factorial(n - 1);
```
