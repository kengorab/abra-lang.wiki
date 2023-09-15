# Error handling
## Problem
A function, throughout its execution, could want to indicate an incomplete result / failure. Some languages use a special type to indicate this (eg. Rust's `Result` type), some languages return the error as a value (eg. Go), and some languages use a construct like Exceptions/Errors to subvert control flow (eg. Java, Javascript, Python).

## Prior art
### The `Result` type (eg. Rust)
The `Result<V, E>` type represents an enum of two cases: the _success_/`Ok` case (represented by a value of type `V`), and the _failure_/`Err` case (represented by a value of type `E`). 

One upside to this is that, much like the `Error as a return value` option, it is really easy to see based on the return type of a function whether it can possibly fail, and also that errors are treated no differently than any other value in the language. To indicate that the function has failed, you would return `Err(theErrorValue)`; similarly to indicate a success, you would return `Ok(theSuccessValue)`.

One downside to this enum-based approach is that it introduces a lot of additional machinery when dealing with return values. Other types in Abra, such as the Option type `T?`, behave a bit more ergonomically; a value of type `T` is also assignable to type `T?`. It would be nice if, for the sake of convenience, a value of type `T` were _also_ assignable to type `Result<T, _>` where `_` is a stand-in for _any_ error type.

## Proposal
I think a healthy mix between the paradigms is the best approach, taking aspects from all three and doing some smart behind-the-scenes typechecking to make the experience feel smooth. Here we can outline this proposed experience.

### Throwable functions
#### `throws` in function signatures
A function's signature can describe its _error set_ via the `throws` keyword. An error is just an ordinary value, and a function's _error set_ consists of all of the types that are _fallibly returned_ from within that function. A _fallibly returned_ value differs from a normal return value because it uses the `throw` keyword rather than the `return` keyword (or the implicitly-returned last expression in a block).

Consider the following example:
```
func foo(): Int throws String {
  if someCondition()
    throw "uh oh something went wrong"
  else
    16
}
```
The `throws` keyword in the function signature means that the function can possibly throw an error, and the error will be of type `String`.
An error can be of any value, but often an enum is helpful to represent all possible failure cases for a function and help communicate intent:
```
enum FooError {
  LessThanZero
  IsOdd
  TooBig
}
func foo(a: Int): Int throws FooError {
  if a < 0 throw Error.LessThanZero
  if a > 100 throw Error.TooBig

  return a + 1
}
```
The type annotation following `throws` is optional. Without it, the function's _error set_ would be inferred based on the types of the values `throw`n within the function's body. For example, the signatures of the following function and the one above would be identical:
```
func foo(a: Int): Int throws {
  if a < 0 throw Error.LessThanZero
  if a > 100 throw Error.TooBig

  return a + 1
}
```

Sometimes it's helpful to specify the error set explicitly to limit the types of values that can be thrown within a function body. For example, the following code will fail to typecheck, since the second `throw` attempts to expand the error set from `#{FooError}` to #{FooError, String}, which is not assignable to the error type described in the signature:
```
func foo(a: Int): Int throws FooError { 
  if a < 0 throw Error.LessThanZero
  if a > 100 throw "Too Big"

  return a + 1
}
```

Another situation where specifying the error set's types explicitly is when the compiler cannot determine the datatype on its own. This can happen in the case of generics, for example:
```
type MyError<T> { value: T[] }
func a() throws = if true throw MyError(value: [])
         ^^^^^^ Error: error set member MyError<T> has unbound generic T
```

Specifying a `throws` keyword on a function which has an empty error set will fail to typecheck, and similarly `throw`ing a value within a function which does not include a `throws` keyword in its signature will also fail to typecheck. For example:
```
func a(): Int throws { return 123 }
              ^^^^^^ Error: No error values thrown within function body
func b(): Int { if someCondition() throw "foo" else 16 }
          ^^^ Error: Error value thrown in function body but function not specified as `throws`
```

When describing the type signature for a function, the `throws` keyword can be used to denote a function that _may_ throw an error of the optionally-specified error set. A function _without_ a `throws` keyword is said to have an empty error set, or in other words `throws Nothing` (see details about the special type [`Nothing`](https://github.com/kengorab/abra-lang/wiki/%60Any%60-and--%60Nothing%60-types#the-nothing-type)). The type hierarchy for assignability here is as follows:
```
val fn = (s: String): Int throws => {
  if s.isEmpty() throw "Empty string!"
  s.length
}

val _: (String) => Int throws = fn         // This is ok (trivially)
val _: (String) => Int throws String = fn  // This is also ok, since the required error set matches that of `fn`
val _: (String) => Int = fn                // This is NOT ok
val _: (String) => Int throws Bool = fn    // This is NOT ok, `fn` throws a String, not a Bool

val fn = (s: String) => s.length
val _: (String) => Int throws = fn  // This is ok, `fn` is implied to have `throws Nothing`
val _: (String) => Int = fn         // This is also ok (trivially)
```

#### Throwable functions as arguments
// When passing a function as an argument, it's possible that that function may throw. We can denote such a
// `throws` function in a similar manner, although this doesn't necessarily represent the state accurately.
// For example, consider the following:
func a(fn: () throws => Int): Int throws = try fn()
// This means that the function `a` can receive as its argument a function which returns an Int and _can_ throw 
// an error; it can also receive a function which returns an Int and does not throw an error. Consider the 
// following examples:
func f1(): Int throws = if true throw "foobar" else 16
func f2(): Int = 16

try a(f1) // The yielded type here is `Int` with an error set of `String`. The `try` keyword is required.
a(f2) // The yielded type here is `Int` with an empty error set. The `try` keyword isn't required here.
// For the function `a`, the error set of the parameter `fn` at each callsite "flows through" the signature
// to become the error set of the invocation expression. This is similar to the way that generics work.

// Also, in the event of multiple such function parameters, the error set will "flow through" the function at
// its callsite based on the arguments and will consist of the merged error sets.
func a(fn1: () throws => Int, fn2: (Int) => throws => Int): Int throws = try fn2(try fn1())
func f1(): Int = 16
func f2(i: Int): Int throws = if true throw "foobar" else i
val _ = try a(f1, f2) // Type is `Int` with an error set of `#{String, Nothing}`, reducing to just `String`.

// Occasionally it may be useful to capture the error set that can be thrown by a function which is a parameter
// to a function (or field of a type/enum). This can be done with generics similarly to how it works in other
// situations. If a non-throwing function is passed, then the type of the generic will be `Nothing`.
func getError<E>(fn: () throws E => Int): E? {
  try fn() else |err| return err.value
  None
}
func f1(): Int throws = if true throw "foobar" else 16
func f2(): Int = 16
val _ = getError(f1) // yields a value of type String?
val _ = getError(f2) // yields a value of type Nothing? (but will be `None` in this case)

func a(fn: () throws E => Int): Int throws E = try fn()
func a(fn1: () throws E1 => Int, fn2: (Int) => throws E2 => Int): Int throws (E1 | E2) = try fn2(try fn1())
// Note, the return types of these functions can also omit the `throws` type since the error set can be inferred from the body:
func a(fn: () throws E => Int): Int throws = try fn()
func a(fn1: () throws E1 => Int, fn2: (Int) => throws E2 => Int): Int throws = try fn2(try fn1())

// This is the mechanism that needs to be used in stubbed files (like the prelude), since there is no function
// body from which to infer the error set.
type Array<T> {
  ...
  func map<U, E>(self, fn: (T, Int) throws E => U): U[] throws E
  ...
}

func f1(i: Int): Int throws = if true throw "foobar" else i
func f2(i: Int): Int = i + 1
val arr = [1, 2, 3]
// The inner `try` is required here, which makes the type of the lambda `(Int) throws String => Int`.
val _ = try arr.map(i => try f1(i))
// No inner `try` required, since `f2` cannot throw; also, no outer `try` is required since the `fn` parameter has an empty
// error set (aka the generic `E` is automatically inferred to be of type `Nothing`).
val _ = arr.map(i => f2(i)) 

// For convenience, the `try` keyword can un-nest nested thrown errors. For example:
func error(i: Int): Int throws String = throw "asdf"
val arr = [1, 2, 3]
val _ = arr.map(i => error(i)) // yielded type is (Int throws String)[], illegal without preceeding `try`
val _ = arr.map(i => try error(i)) // yielded type is still (Int throws String)[], this is equivalent to above
val _ = try arr.map(i => error(i)) // yielded type is now Int[]

// TRY
// The `try` keyword is a prefix unary operator that can be used in the expression or statement position.

// If an error is thrown but we don't care about the error value, an `else` expr/block can be used to provide 
// a default value. The type must be equivalent to the non-error return type.
val x = try foo(9) else 0
val y = try foo(9) else "foo"
                        ^^^^^ Error: expected Int but got String

// If an error is thrown and we want to match on the possible set of errors (which should be captured in the
// function's signature), we _could_ bind the error in the `else` block and then `match` on it, but that's a
// little clunky. Instead, this can be omitted and `else match` can be used. If a `match` is missing an
// expression within the `else` clause of a `try`/`else` expression, it's assumed to be matching on the error's
// possible error set options.
val x = try foo(9) else match { 
  Error.LessThanZero => 0
  Error.TooBig => 100
}

// An error object is actually a wrapper around the thrown value, which has a `value`, `stacktrace`, and other fields.
// When a value is thrown, that location is recorded as the "bottom" of the stack trace for the error. 
// The stacktrace is appended to at each `try` site until it either reaches the top-level scope (which would
// result in the program terminating and the stacktrace being printed to stderr), or by an `else` clause.
type Error<T> {
  stacktrace: readonly String[]
  value: readonly T
}
// If ever you want access to the underlying error wrapper object that's being referenced behind the scenes (eg. in an
// `else`/`else match` clause), you can capture it in an optional binding.
val x = try foo(9) else |err| {
  err.printStacktrace()
  // Type of `err.value` will be inferred/determined from the error set of the function signature
  println(err.value)
  16
}
val x = try foo(9) else |err| match {
  Error.LessThanZero => 0
  _ => {
    err.printStackTrace()
    process.exit(1)
  }
}

// If a `throw` happens within the `else` clause of a `try`/`else`, its stacktrace is automatically nested within the
// newly-thrown error's stacktrace.
/* file.abra */
func a() throws = throw "foobar"
func b() throws = throw 123
func c() throws {
  try a()
  try b()
}
func d() throws {
  try c() else throw 3.14
}
func e() throws = try d()
e()
/*
Stacktrace:
Error: 3.14 at /file.abra:8:16
  at /file.abra:10:19
  at /file.abra:11:1
Previous error: "foobar" at /file.abra:1:19
  at /file.abra:4:3
  at /file.abra:8:3
--- no need to show this, it's already been covered by the above stacktrace
  at /file.abra:10:19
  at /file.abra:11:1
*/

func a() throws {
  // If you're in a fallible context (eg. a `throws` function), you can omit the `else`/`catch` block and just
  // use `try` on the function. The function's possible error set will be added to the outer context's error set.
  // If the outer context's error set is explicitly defined (eg. `func a() throws SomeError`) and the `try`-ed
  // expression's error set is _not_ a subset of that error set, then this will fail to typecheck.
  val x = try foo(9) 

  // Attempting to call a `throws` function without `try` will fail to typecheck.
  val y = foo(9) 
}

func a() {
  // Attempting to use a bare `try` in a non-fallible context (eg. a non-`throws` function) will fail to typecheck.
  val x = try foo(9)
}

// Using a bare `try` in the top-level scope is allowed; if an error was thrown then the program would terminate.
val x = try foo(9)

// A `try` expression may only accept an expression on its right-hand side which is fallible (eg. the invocation of
// a `throws`-function, or a block which contains one or many `try` expressions). Using `try` on an infallible target
// will fail to typecheck.
val x = try (1 + 2)

// A `try`-block will behave like any other block; expressions will execute in order, and the last expression within
// the block will be the "return value" of the block. There can be subexpressions in the block which utilize the `try`
// operator, and they can be bare `try` expressions; their errors will be bubbled up to the parent `try` block.
// Note that the type of an `else` clause's yielded value must still match the type of the yielded value of the `try` block.
val z = try {
  val x = try foo(1)
  val y = try foo(x)
  x + y
} else {
  ... errors handled here
}

// If the resulting error set of a `try`-block is empty, then that should fail to typecheck. This could happen if no
// `try`-expressions are used within the block, or if all `try`-expressions are handled via either `else` clauses.
// For example:
val z = try { 1 + 2 } 
val z = try {
  val x = try foo(1) else 0
  x + 1
}
