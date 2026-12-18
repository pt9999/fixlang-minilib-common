# Minilib.Common.IteratorEx

Defined in minilib-common@0.16.0

Extensions for `Std::Iterator`.

## Values

### namespace Minilib.Common.IteratorEx

#### drop

Type: `[i : Std::Iterator] Std::I64 -> i -> i`

Drop the first `n` elements of an iterator.

##### Parameters

* `n` - The number of elements to be dropped.
* `iter` - The iterator to be taken from.

##### Example

```fix
let a = range(0, 10).drop(5).to_array;
assert_eq(|_|"", [5, 6, 7, 8, 9], a)
```

#### drop_while

Type: `[i : Std::Iterator, Std::Iterator::Item i = a] (a -> Std::Bool) -> i -> i`

Drop elements from an iterator while a predicate holds.

##### Parameters

* `predicate` - The predicate function to be applied to each element of the iterator.
* `iter` - The iterator to be taken from.

##### Example

```fix
let a = range(0, 10).drop_while(|i| i < 5).to_array;
assert_eq(|_|"", [5, 6, 7, 8, 9], a)
```

#### repeat

Type: `[?o : Std::Iterator, Std::Iterator::Item ?o = a] a -> ?o`

#### scan

Type: `[?o : Std::Iterator, i : Std::Iterator, Std::Iterator::Item ?o = s, Std::Iterator::Item i = a] s -> (a -> s -> s) -> i -> ?o`

Create an iterator that generates the inclusive scan of an iterator.

Conceptually, `[a0, a1, a2, ...].to_iter.scan(s, op) = [s1, s2, ...].to_iter` such that
`s0 = s, s1 = op(a0,s0), s2 = op(a1,s1), ...`.

##### Parameters

* `state` - The initial state.
* `op` - The function to be called on the pair of an element and the current state.
* `iter` - The iterator to be scaned.

##### Example

```fix
let a = [1, 2, 3, 4, 5].to_iter.scan(0, add).to_array;
assert_eq(|_|"", [1, 3, 6, 10, 15], a)
```

#### scan_ex

Type: `[?o : Std::Iterator, i : Std::Iterator, Std::Iterator::Item ?o = s, Std::Iterator::Item i = a] s -> (a -> s -> s) -> i -> ?o`

Create an iterator that generates the exclusive scan of an iterator.

Conceptually, `[a0, a1, a2, ...].to_iter.scan_ex(s, op) = [s0, s1, s2, ...].to_iter` such that
`s0 = s, s1 = op(a0,s0), s2 = op(a1,s1), ...`.

##### Parameters

* `state` - The initial state.
* `op` - The function to be called on the pair of an element and the current state.
* `iter` - The iterator to be scaned.

##### Example

```fix
let a = [1, 2, 3, 4, 5].to_iter.scan_ex(0, add).to_array;
assert_eq(|_|"", [0, 1, 3, 6, 10, 15], a)
```

#### tails

Type: `[?o : Std::Iterator, i : Std::Iterator, Std::Iterator::Item ?o = i] i -> ?o`

Creates an iterator that yields a tail starting from each element.

Conceptually, `[a1, a2, ..., an].to_iter.tails = [t1, t2, ..., tn, nil].to_iter` such that
`t1 = [a1, a2, ..., an].to_iter, t2 = [a2, a3, ..., an].to_iter, ..., tn = [an].to_iter, nil = [].to_iter`.

##### Parameters

* `iter` - An iterator.

##### Example

```fix
let a = range(0, 5).tails.map(to_array).to_array;
assert_eq(|_|"", [[0, 1, 2, 3, 4], [1, 2, 3, 4], [2, 3, 4], [3, 4], [4], []], a)
```

#### transpose

Type: `[?o : Std::Iterator, ?o2 : Std::Iterator, i : Std::Iterator, i2 : Std::Iterator, Std::Iterator::Item ?o = a, Std::Iterator::Item ?o2 = ?o, Std::Iterator::Item i = a, Std::Iterator::Item i2 = i] i2 -> ?o2`

Transposes an iterator of iterators.

Conceptually, `[a1, a2, ..., an].to_iter.transpose = [b1, b2, ..., bm].to_iter` where
`a1 = [a11, a12, ..., a1m].to_iter, ..., an = [an1, an2, ..., anm].to_iter` then
`b1 = [a11, a21, ..., an1].to_iter, ..., bm = [a1m, a2m, ..., anm].to_iter`.

##### Parameters

* `iter_iter` - An iterator of iterators. It must be a finite iterator.

##### Example

```fix
let a = [[1, 2, 3], [4, 5, 6]].to_iter.map(to_iter).transpose.map(to_array).to_array;
assert_eq(|_|"", [[1, 4], [2, 5], [3, 6]], a)
```

## Types and aliases

### namespace Minilib.Common.IteratorEx

#### ScanIterator

Defined as: `type ScanIterator i s a = unbox struct { ...fields... }`

##### field `state`

Type: `s`

##### field `op`

Type: `a -> s -> s`

##### field `iter`

Type: `i`

#### TailsIterator

Defined as: `type TailsIterator i = unbox struct { ...fields... }`

##### field `opt_iter`

Type: `Std::Option i`

#### TransposeIterator

Defined as: `type TransposeIterator i = unbox struct { ...fields... }`

##### field `iters`

Type: `Std::Array i`

## Traits and aliases

## Trait implementations

### impl `[i : Std::Iterator, Std::Iterator::Item i = a] Minilib.Common.IteratorEx::ScanIterator i s a : Std::Iterator`

### impl `[i : Std::Iterator] Minilib.Common.IteratorEx::TailsIterator i : Std::Iterator`

### impl `[i : Std::Iterator] Minilib.Common.IteratorEx::TransposeIterator i : Std::Iterator`