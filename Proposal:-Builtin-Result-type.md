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