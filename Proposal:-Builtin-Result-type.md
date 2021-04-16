# Proposal: Builtin `Result` type

## Motivation
Right now in the language, there's no way to communicate the notion of success or failure. Functions can `return` values, which can be treated as an implicit success, but there's no `throw`/`raise` equivalent (and I don't want there to be). Providing `Result` as a builtin type can be used to return a value while expressing the intent that this value represents the end product of a successful or failed operation.

## API Changes
This introduces a new type, `Result<V, E>` as well as 2 functions, `Ok` and `Err`. These additions would be to the `prelude` module, and would be globally accessible everywhere without the need for an import. This also introduces a new keyword, `try`, which provides a new type of expression, the "try expression".

### `Result<V, E>`
The Result type would look something like this in equivalent Abra (though its actual implementation will be natively back in Rust):
```
export enum Result<V, E> {
  Ok(value: V)
  Err(error: E)

  func unwrap(self): V? {
    match self {
      Result.Err => None
      Result.Ok(v) => v
    }
  }
}

export func Ok<V>(value: V): Result<V, Placeholder> = Result.Ok(value: value)
export func Err<E>(error: E): Result<Placeholder, E> = Result.Err(error: error)
```
The `Ok` and `Err` functions would just be convenience aliases for `Result.Ok` and `Result.Err`; these would be common enough operations as to warrant a shorthand.

Note the explicit usage of `Placeholder` in the function definitions above. This is a bit awkward; internally, this needs to be represented in this way so the generics will resolve correctly at typecheck-time. For example, the value `Ok("asdf")` should have a "successful" value `V` of `String`, but we can't say anything about what it's error-type should be (because it doesn't have one). So the most we can say about the type of that value is that it's `Result<String, ?>`. The `?` will take on the type of the usage-site, ie
```
func abc(r: Result<String, Int>) { ... }
abc(Ok("asdf")) // This is fine

func def(): Result<String, String[]> = Ok("asdf") // This is also fine

func ghi(): Result<String, Int> = Err("asdf") // This is NOT fine
```
In the final example above, this should raise a typechecker error, since `Err("asdf")` is of type `Result<?, String>` which mismatches with the required `Result<String, Int>`. 

#### Match expressions
Since `Result` is an ordinary enum, it's possible to `match` on it:
```
val res = Ok(["a", "b", "c"])
match res {
  Result.Ok(v) => println(v)
  Result.Err(e) => println(e)
}
```
There is, however, a more convenient paradigm for interacting with `Result` instances: the `try` expression.

### `try` expressions
#### Parsing
There will be a new keyword token `try`, and a corresponding try-expression. Its grammar is very simple, just the `try` terminal followed by an expression:
```
try_expr ::= "try" <expr>
```
Its precedence should be such that the following parse correctly:
```
try a || b    => (try a) || b
try a && b    => (try a) && b
try a == b    => (try a) == b
try a >= b    => (try a) >= b
try a + b     => (try a) + b
try a * b     => (try a) * b
try a ** b    => (try a) ** b
!try a || b   => (!(try a)) || b
try a()       => try (a())
try a.b()     => try (a.b())
try a[0]      => try (a[0])
```

#### Typechecking
An expression can only be `try`'d if it conforms to a certain interface/protocol. Since there's currently no language-level implementation of interfaces, this will just be implemented internally. The resulting type of a try-expression will be defined by the type implementing this imaginary "`Tryable<T>`" interface, and will be equivalent to the `T`.

The try-expression _must_ be called from within a function whose return type matches the type of the expression being `try`'d:
```
func readFile(): Result<String, Int> = ...

func countLines(): Result<Int, Int> {
  val file = try readFile()
  ...
}
```
Note that the return type of `readFile` is `Result<String, Int>`, but the return type of `countLines` is `Result<Int, Int>`; this is allowed since the error type is the same (this may be difficult to implement and/or express in the type system).

#### Runtime
At runtime, the try-expression will call the `unwrap()` method on the instance, which should return a `T?`. If this return value is `None`, then this will result in a `return` from the enclosing function; otherwise, the unwrapped value will be used. In essence, the following code will be transformed into the following:
```
func readFile(): Result<String, Int> = ...

func parseFile(): Result<String, Int> {
  val contents: String = try readFile()
  parseLines(contents.lines())
  ...
}
--- becomes ---
func parseFile(): Result<String, Int> {
  val $expr = readFile()
  val contents: String = if $expr.unwrap() |v| { v } else { return $expr }
  parseLines(contents.lines())
  ...
}
```

## Advanced ideas
### Collection of `Tryable<T>`s
How should Abra handle `try`-ing a _collection_ of `Tryable<T>`s? This is an interesting question, and I don't think the language itself is the right place to solve that. I think there could be a static method on `Result` for example, called `tryAll`:
```
type Result<V, E> {
  ...
  
  func tryAll<V, E>(results: Result<V, E>[]): Result<V[], E> = ...
}
```
which would convert an array of `Result`s into a `Result` of that array, failing on the first failure it encounters. Delegating this responsibility to the `Result` type is nicer than baking it into the `try` keyword, since it also allows for other methods to exist, such as `Result.anyOk`, `Result.anyErr`, etc.

### Other uses for `try`
I could also foresee `try`ing on `Option<T>` values:
```
func sumHeads(l1: Int[], l2: Int[]): Int? {
  val head1 = try l1[0]
  val head2 = try l2[0]
  head1 + head2
}
```
In fact, any type could be able to conform to this imaginary `Tryable<T>` interface/protocol (the paradigm of which doesn't yet exist in Abra).





