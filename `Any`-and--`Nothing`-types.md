# The `Any` type
`Any` is a special builtin type such that for every type `T` the following typechecks correctly:
```
val t: T = ...
val _: Any = t
```
In other words, an instance of type `T` is always assignable to type `Any`. An instance of type `Any` is _never_ assignable to type `T`.

Every type by default conforms to the `Any` trait, which is (incompletely) defined as:
```
trait Any {
  func toString(self): String
  func eq(self, other: Any): Bool
  func hash(self): Int
}
```

The `Any` type is useful when the type of a value is not known or is irrelevant, as in the builtin `print`/`println` function, as well as the `eq` function as defined on the `Any` trait itself.

---
# The `Nothing` type
The `Nothing` type is the inverse of the `Any` type; for every type `T` the following typechecks correctly:
```
val n: Nothing = ...
val _: T = n
```
In other words, an instance of type `Nothing` is always assignable to type `T`. An instance of type `T` is _never_ assignable to type `Nothing`.

The `Nothing` type is the type of a `return`/`continue`/`break` statement, as well as builtin functions such as `process.exit`.

## Proposal: The `todo` builtin
It could be useful to have a builtin function `todo` which can take the place of functionality that is yet to be written, kind of like Python's `pass` keyword, or Rust's `todo!()` macro. It could optionally take a `String` and return `Nothing`, thus satisfying any Type:
```
val s: String = todo("We'll get to this eventually")
```