# Minilib.Common.Common

Defined in minilib-common@0.16.2

Common functions such as `id` and `flip`.

## Values

### namespace Minilib.Common.Common

#### apply

Type: `a -> (a -> b) -> b`

`apply(a, f)` is equal to `f(a)`.
You can write it as `apply(a) $ f`, `a.apply $ f` or `f.apply(a)`.

##### Parameters

- `a`: a value
- `f`: a function to be applied

##### Example

```fix
assert_eq(|_|"", 42 * 42, 42.apply $ |x| x * x);;
assert_eq(|_|"", "42", let apply_42 = apply(42) in to_string.apply_42)
```

#### compose2

Type: `(a -> b -> c) -> (c -> d) -> a -> b -> d`

`compose2` composes a two-argument function with a one-argument function.

##### Parameters

- `f`: a two-argument function
- `g`: a one-argument function

##### Example

```fix
assert_eq(|_|"", [3, 2, 1], let push_reverse = compose2(push_back, reverse) in [1, 2].push_reverse(3));;
assert_eq(|_|"", "hello world.", let add_period = compose2(add, flip(add, ".")) in add_period("hello ", "world"))
```

#### const

Type: `a -> b -> a`

`const` is a constant function. It returns its first argument ignoring its second argument.
ie. `const(a,b)` returns `a`.
Note that `const(id)(a,b)` returns `b`, since `const(id)(a,b) = const(id,a)(b) = id(b) = b`.

##### Parameters

- `a`: a value to be kept

##### Example

```fix
assert_eq(|_|"", 42, const(42) $ "answer");;
assert_eq(|_|"", "hello", "world".const("hello"))
```

#### curry

Type: `((a, b) -> c) -> a -> b -> c`

`curry` converts an uncurried function to a curried function.

##### Parameters

- `f`: an uncurried function

##### Example

```fix
let f: (I64, I64) -> I64 = |(x, y)| x*x + y*y;
let g = curry(f);
assert_eq(|_|"", 25, g(3, 4))
```

#### flip

Type: `(a -> b -> c) -> b -> a -> c`

`flip(f)` swaps the first argument and the second argument.

##### Parameters

- `f`: a two-argument function

##### Example

```fix
assert_eq(|_|"", [1, 2, 3], let push_to = flip(push_back) in 3.push_to([1, 2]));;
assert_eq(|_|"", 21, let div_2 = flip(div, 2) in 42.div_2)
```

#### id

Type: `a -> a`

`id` is an identity function.

##### Parameters

- `a`: a value

##### Example

```fix
assert_eq(|_|"", 42, id(42));;
assert_eq(|_|"", "hello", "hello".id)
```

#### ifelse

Type: `Std::Bool -> a -> a -> a`

`ifelse(b, v1, v2)` returns `v1` if `b` is true, returns `v2` if `b` is false.

##### Parameters

- `b`: a condition
- `v1`: a value which will be returned when `b` is true
- `v2`: a value which will be returned when `b` is false

##### Example

```fix
let check = |x, y| ifelse(x == y, ok(), err("not equal"));
assert_eq(|_|"", ok(), check("hello", "hello"));;
assert_eq(|_|"", err("not equal"), check("hello", "world"))
```

#### mod_if

Type: `Std::Bool -> (a -> a) -> a -> a`

`a.mod_if(b, f)` returns `f(a)` if `b` is true, returns `a` if `b` is false.

##### Parameters

- `b`: a condition
- `f`: a modifier function
- `a`: a value to be modified

##### Example

```fix
let arr = [1, 2];
let x = 3;
let arr = arr.mod_if(x > 0, push_back(x));
let x = -3;
let arr = arr.mod_if(x > 0, push_back(x));
assert_eq(|_|"", [1, 2, 3], arr)
```

#### mod_unless

Type: `Std::Bool -> (a -> a) -> a -> a`

`a.mod_unless(b, f)` returns `a` if `b` is true, returns `f(a)` if `b` is false.

##### Parameters

- `b`: a condition
- `f`: a modifier function
- `a`: a value to be modified

##### Example

```fix
let arr = [1, 2];
let x = 3;
let arr = arr.mod_unless(x > 0, push_back(x));
let x = -3;
let arr = arr.mod_unless(x > 0, push_back(x));
assert_eq(|_|"", [1, 2, -3], arr)
```

#### pair

Type: `a -> b -> (a, b)`

`pair(a,b)` returns `(a, b)`.

##### Parameters

- `a`: a left value
- `b`: a right value

##### Example

```fix
assert_eq(|_|"", (42, "hello"), pair(42) $ "hello");;
assert_eq(|_|"", (100, "world"), flip(pair, "world") $ 100)
```

#### swap

Type: `(a, b) -> (b, a)`

`swap` is a function that swaps the first component and the second component of `Tuple2`.
ie. `(a,b).swap` returns `(b, a)`.

##### Parameters

- `pair`: a pair

##### Example

```fix
assert_eq(|_|"", ("answer", 42), swap $ (42, "answer"));;
assert_eq(|_|"", ("world", "hello"), ("hello", "world").swap)
```

#### uncurry

Type: `(a -> b -> c) -> (a, b) -> c`

`uncurry` converts a curried function to an uncurried function.

##### Parameters

- `f`: a curried function

##### Example

```fix
let arr = [("hello ", "world"), ("foo ", "bar")];
assert_eq(|_|"", ["hello world", "foo bar"], arr.map(uncurry(add)))
```

## Types and aliases

## Traits and aliases

## Trait implementations