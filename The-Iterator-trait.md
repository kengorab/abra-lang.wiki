# `Iterator<T>`

This requires the concept of a `trait` to be introduced to the language, which is not yet a thing. I explore ideas on traits in [this doc](https://github.com/kengorab/abra-lang/wiki/Traits).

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

---
### Full example
This is just the raw contents of my noodling around with concepts, not formatted or summarized at all

<details>
<summary>Noodling</summary>

```
type Int {
  func naturals(): Iterator<Int> = Int.countFrom(0)
  func countFrom(start: Int, step = 1): Iterator<Int> = CountingIterator(start: start, step: step)
}

type CountingIterator : Iterator<Int> {
  start: Int
  step: Int = 1
  count: Int = 0

  func next(self): Int? {
    val num = self.start + self.count
    self.count += self.step
    num
  }
}

func range(start: Int, end: Int, stepBy = 1): Iterator<Int> = Int.countFrom(start, stepBy).takeWhile(n => n < end)

type ForeverIterator<T> : Iterator<T> {
  fn: () => T

  func next(self): T? = self.fn()
}

trait Iterator<T> {
  func next(self): T?

  func forever<T>(fn: () => T): Iterator<T> = ForeverIterator(fn: fn)

  func map<U>(self, fn: (T) => U): Iterator<U> = MappingIterator(self, fn)
  func filter(self, fn: (T) => Bool): Iterator<T> = FilteringIterator(self, fn)
  func reduce<U>(self, initial: U, fn: (U, T) => U): U = ...
  func take(self, limit: Int): Iterator<T> = TakingIterator(self, limit)
  func takeWhile(self, fn: (T) => Bool): Iterator<T> = ...
  func skip(self, count: Int): Iterator<T> = SkippingIterator(self, count)
  func skipWhile(self, fn: (T) => Bool): Iterator<T> = ...
  func zip<U>(self, other: Iterator<U>): Iterator<ZipItem<T, U>> = ZippingIterator(self)

  func all(self, fn: (T) => Bool): Bool {
    while self.next() |item| {
      if !fn(item) return false
    }

    true
  }

  func some(self, fn: (T) => Bool): Bool {
    while self.next() |item| {
      if fn(item) return true
    }

    false
  }
  
  func none(self, fn: (T) => Bool): Bool {
    while self.next() |item| {
      if fn(item) return false
    }

    true
  }

  func collect<U>(self, collector: IteratorCollector<U>): U = collector.collect(self)

  func groupBy<K>(self, keyFn: (T) => K): Map<K, T[]> = self.collect(GroupingCollector(keyFn))
  func indexBy<K>(self, keyFn: (T) => K): Map<K, T> = self.toMap(keyFn, v => v)

  func toArray(self): T[] = self.collect(ArrayCollector())
  func toSet(self): Set<T> = self.collect(SetCollector())
  func toMap<K, V>(self, mapKey: (T) => K, mapVal: (T) => V, onCollision: ((V, V) => V)? = None): Map<V, K> {
    val onCollisionFn = onCollision ?: ((first, second) => first)
    self.collect(MapCollector(mapKey, mapVal, onCollisionFn))
  }
}

enum ZipItem<T, U> {
  Left(t: T)
  Right(u: U)
  Both(t: T, u: U)
}
type ZippingIterator<T, U> : Iterator<ZipItem<T, U>> {
  ...
}

trait IteratorCollector<I, O> {
  func collect(self, iter: Iterator<I>): O
}

type GroupingCollector<T, K> : IteratorCollector<T, Map<K, T[]>> {
  keyFn: (T) => K

  func collect(self, iterator: Iterator<T>): Map<K, T[]> {
    val map: Map<K, T[]> = {}
    while iterator.next() |item| {
      val key = self.keyFn(item)
      if map[key] |group| {
        group.push(item)
      } else {
        map[key] = [item]
      }
    }
    map
  }
}

type ArrayCollector<T> : IteratorCollector<T, T[]> {
  func collect(self, iterator: Iterator<T>): T[] {
    val items: T[] = []
    while iterator.next() |item| items.push(item)
    items
  }
}

type SetCollector<T> : IteratorCollector<T, Set<T>> {
  func collect(self, iterator: Iterator<T>): Set<T> {
    val items: Set<T> = #{}
    while iterator.next() |item| items.insert(item)
    items
  }
}

type MapCollector<T, K, V> : IteratorCollector<T, Map<K, V>> {
  keyFn: (T) => K
  valFn: (T) => V
  onCollision: (V, V) => V

  func collect(self, iterator: Iterator<T>): Map<K, V> {
    val items: Map<K, V> = {}
    while iterator.next() |item| {
      val k = self.keyFn(item)
      val v = self.valFn(item)
      if items[k] |orig| {
        items[k] = self.onCollision(orig, v)
      } else {
        items[k] = v
      }
    }
    items
  }
}

func sum(nums: Iter<Int>): Int = nums.reduce(0, (acc, i) => acc + i)
func sum(nums: Int...): Int = nums.reduce(0, (acc, i) => acc + i)

type Array<T> {
  ...

  func iterator(self): Iterator<T> = ArrayIterator(array: self)
  func map<U>(self, fn: (T) => U): Iterator<U> = self.iterator().map(fn)
  func filter(self, fn: (T) => Bool): Iterator<T> = self.iterator().filter(fn)
  ...
}

type ArrayIterator<T> : Iterator<T> {
  array: T[]
  idx: Int = 0

  func next(self): T? {
    if self.array[self.idx] |item| item else None
  }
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

type TakingIterator<T> : Iterator<T> {
  inner: Iterator<T>
  limit: Int
  count: Int = 0

  func next(self): T? {
    if self.count >= limit {
      None
    } else {
      self.count += 1
      self.inner.next()
    }
  }
}
```

</details>