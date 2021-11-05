Defining your own data types is a key concept in Capri, and many other statically typed languages. One way to do that is with algebraic data types (ADTs), which are created by composing other types. If you're familiar with Rust, these are exactly like enums. _(Note: structs are also essentially algebraic data types, the only difference being they allow the programmer to label fields.)_
## Defining a Type
```
type IntOrBool = Int(i32) | Bool(bool);

type MaybeStr = Just(str) | Nothing();

type Position = Position(f32, f32);
type Shape = Circle(Position, f32) | Rectangle(Position, Position);
```
When using algebraic data types, each variant must be considered. This means one can't "extract" any value from an ADT without a match expression and pattern matching. 
