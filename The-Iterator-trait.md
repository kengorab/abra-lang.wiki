# `Iterator<T>`

This requires the concept of a `trait` to be introduced to the language, which is not yet a thing.

---

The idea is that there is a base `Iterator<T>` trait which simply speaking can be defined as:
```
trait Iterator<T> {
  func next(self): T?
}
```

This crystallizes the idea that's currently (and implicitly) present in collections (Array, Set, and Map), but expands on it quite further. The core idea that's being explored with Iterators is to delay execution of each operation until collection-time, in most cases, ideally resulting in fewer intermediate allocations (and operations, if a `filter` operation is involved).

There are 3 main concepts with Iterators: the `next(self)` method, transformation operations, and collection/terminal operations.

- The `next(self): T?` method is mentioned above in the `trait` contract for `Iterator<T>`, and is the core method that drives an Iterator. This method should return a value of type `T` if there is one available, or should return `None` indicating that the Iterator is exhausted and will not produce any more values.
- Transformations are operations such as `map`, `filter`, `take`, `skip`, `zip`, etc. Each operation can be represented as an implementation of the `Iterator` trait which provides an implementation of `next(self)` - internally, that implementation can defer to nested Iterator instances and apply logic (more examples below)
- Collection represents operations such as `toArray`, `toSet`, and `toMap` which collect the Iterator into the respective data structure, but it also encompasses operations like `all`, `none`, and `some` which return a Bool. There is also the notion of `collect(...)` which allows for custom implementations of an `IteratorCollector` trait.

## `next(self): T?`
The core functionality of an Iterator is contained within the `next(self)` method, which either provides the next item in the Iterator (or `None` if the Iterator is exhausted).

This is similar to the approach taken in many other languages, and is overall a very tidy way of representing this concept. It also allows for things like `forever` which would create an `Iterator<Int>` that will keep producing a value no matter how many times its `next` method is called. For example:
```
type ForeverIterator<T> : Iterator<T> {
  fn: () => T

  func next(self): T? = self.fn()
}

func forever<T>(fn: () => T): Iterator<T> = ForeverIterator(fn: fn)

val it = forever(() => 123)
it.next() // 123
it.next() // 123
it.next() // 123
...
```

## Transformations
There are common transformation operators on Iterators are `map` and `filter`, and others as well. Each of these can be represented as a `type` which conforms to the `Iterator` trait, wrapping a parent Iterator and providing additional functionality in its `next()` method. These operations can then be chained so that when the top-level `next()` method gets called, the logic cascades through the whole chain. For example, consider the `map` and `filter` operations:
```
trait Iterator<T> {
  func next(self): T?

  func map<U>(self, fn: (T) => U): Iterator<U> = MappingIterator(self, fn)
  func filter(self, fn: (T) => Bool): Iterator<T> = FilteringIterator(self, fn)
  ...
}

type MappingIterator<T, U> : Iterator<U> {
  inner: Iterator<T>
  fn: (T) => U

  func next(self): U? = if inner.next() |item| fn(item) else None
}

type FilteringIterator<T> : Iterator<T> {
  inner: Iterator<T>
  fn: (T) => Bool

  func next(self): T? {
    if inner.next() |item| {
      var it: T? = item
      while !!it && !self.fn(it) {
        it = inner.next()
      }
      it
    } else {
      None
    }
  }
}

val iter = [1, 2, 3, 4]
  .map(x => x * 2)
  .filter(x => x < 5)
  .map(x => x.toString())

iter.next() // "2"
iter.next() // "4"
iter.next() // None
```

The only piece missing from what's been mentioned here so far is how the initial `Array#map` method works. The methods on Arrays/Sets/Maps are often the entrypoint into the Iterator chain, and can also be accomplished using types which conform to the `Iterator` trait. For example, with Arrays:
```
type ArrayIterator<T> : Iterator<T> {
  array: T[]
  idx: Int = 0

  func next(self): T? {
    if self.array[self.idx] |item| item else None
  }
}

type Array<T> {
  ...

  func iterator(self): Iterator<T> = ArrayIterator(array: self)
  func map<U>(self, fn: (T) => U): Iterator<U> = self.iterator().map(fn)
  func filter(self, fn: (T) => Bool): Iterator<T> = self.iterator().filter(fn)
  ...
}
```
The `Array#iterator` method is what's used behind the scenes when an array is the subject of a for-loop, and it's also used in the Iterator-entrypoint methods as well (such as `map`, `filter`, etc). A similar thing applies to Set and Map as well.