```
    decorator Requires<D> for decorator {
      #constraint {
        if count(self.other, target) != 1 {
          error(target, "The ${self.other} decorator is required on ${target}")
        }
      }

      other: Decorator<D>
    }

    decorator NoConstruct for type {
      #constraint {
        if self.instead {
          if !canParseAsFunctionDescriptor(self.instead) {
            error(self.instead, "Cannot parse malformed \"${self.instead}\" as a function descriptor")
          }
          if !isValidFunctionDescriptor(self.instead) {
            error(self.instead, "\"${self.instead}\" describes no valid function")
          }
        }
      }

      instead: String?
    }

    @NoConstruct(instead: "Foo.make")
    type Foo {
      _privateThing: Int

      func make(num: Int): Result<Foo, String> = if num < 0 Err("Too small") else Ok(Foo(_privateThing: num))
    }

```