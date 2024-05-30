Abra already has decorators to some extent used throughout the prelude and standard library, to denote bindings to external functions (`@CBinding`), functions which are implemented natively within the compiler (`@Intrinsic`), as well as functions which do not yet have an implementation (`@Stub`, although that one will dwindle in usage once I fully implement all standard library methods).

It would be useful to have some kind of way of defining decorators in user-space, as well as providing some manner of type-safety around them. For example, the `@CBinding` decorator above could be declared like
```
decorator CBinding {
  name: String
}
```
and would need to be imported like any other named declaration before it can be used:
```
import CBinding from "./wherever"

@CBinding(name: "fopen")
export func fopen(...)
```

Much like types, these can be constructed using a constructor/initializer style and named arguments can be passed. However, due to the complexities involved, it _may_ be necessary to ensure that these arguments can only be static constant values. This is especially necessary for the `@CBinding` decorator, which requires static introspection at compile-time. For example, the following code should fail to typecheck
```
import CBinding from "./wherever"

val fopen = "fopen"

@CBinding(name: fopen)
//              ^^^^^
// Error: non-constant expression used as decorator argument
export func fopen(...)
```

This would mean that the only valid expressions for decorator arguments are:
- string literals (`"hello"`)
- numeric literals (`123`, `-123`, `0.0123`)
- boolean literals (`true`, `false`)
- tuple literals (`(0, true)`, `(-123, ("a", true))`)
- arrays of any valid such expressions (`["a", "b"]`, `[[1, 2], [3]]`, `[(0, true), (1, false)]`)