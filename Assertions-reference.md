**STH** provides a lot of build-int assertions. Here is the exhaustive list of assertions, with explainations and examples. 

# Synchronous assertions

For synchronous assertion explanation, please refer to [this page](writing-tests#synchronous-assertions).

## Assertion shortcuts

## `assert_that`

This utility contains basic assertions that you will need every time you write a test. By composing those assertions, you can express any kind of verification.

### `is_true`

Is an assertion to verify if the given value is of type `bool` and is strictly `true`

```gdscript
assert_that(true).is_true() # OK

assert_that(false).is_true() # KO
assert_that(null).is_true() # KO
assert_that(Vector2()).is_true() # KO
```

### `is_false`

Is an assertion to verify if the given value is of type `bool` and is strictly `false`

```gdscript
assert_that(false).is_false() # OK

assert_that(true).is_false() # KO
assert_that(null).is_false() # KO
assert_that("").is_false() # KO
```

### `is_null`

Is an assertion to verify if the given value is strictly `null`

```gdscript
assert_that(null).is_null() # OK

assert_that(Vector3()).is_null() # KO
assert_that("").is_null() # KO
assert_that(false).is_null() # KO
assert_that(0).is_null() # KO
```

### `is_not_null`

Is an assertion to verify if the given value is not `null`

```gdscript
assert_that(0).is_not_null() # OK
assert_that("").is_not_null() # OK
assert_that([]).is_not_null() # OK

assert_that(null).is_not_null() # KO
```

### `is_equal_to`

Is an assertion to verify if the given value is equal to another value. Equality is checked using `==` operator.

```gdscript
assert_that(0).is_equal_to(0) # OK
assert_that(null).is_equal_to(null) # OK
assert_that(Vector2(5, 8)).is_equal_to(Vector2(5, 8)) # OK

assert_that(null).is_equal_to(Vector2(5, 8)) # KO
assert_that("").is_equal_to("a") # KO
assert_that(5).is_equal_to([]) # KO
```

### `is_not_equal_to`

Is an assertion to verify if the given value is not equal to another value. Equality is checked using `==` operator.

```gdscript
assert_that(0).is_not_equal_to(1) # OK
assert_that(null).is_not_equal_to("") # OK
assert_that(Vector2(5, 8)).is_not_equal_to(Vector2(1, 6)) # OK

assert_that(null).is_not_equal_to(null) # KO
assert_that("").is_not_equal_to("") # KO
assert_that([]).is_not_equal_to([]) # KO
```

### `is_same_has`

Is an assertion to verify if the given value is:
- for value types, the same value as another one,
- for reference types, the same reference as another one.

```gdscript
var arrayA:Array = []
var arrayB:Array = []

assert_that(0).is_same_has(0) # OK
assert_that(Vector2(0, 0)).is_same_has(Vector2(0, 0)) # OK
assert_that(arrayA).is_same_has(arrayA) # OK

assert_that(5).is_same_has(6) # KO
assert_that(arrayA).is_same_has(arrayB) # KO
```

### `is_not_same_has`

Is an assertion to verify if the given value is:
- for value types, not the same value as another one,
- for reference types, not the same reference as another one.

```gdscript
var arrayA:Array = []
var arrayB:Array = []

assert_that(0).is_not_same_has(1) # OK
assert_that(Vector2(0, 0)).is_not_same_has(Vector2(5, 8)) # OK
assert_that(arrayA).is_not_same_has(arrayB) # OK

assert_that(5).is_not_same_has(5) # KO
assert_that(arrayA).is_not_same_has(arrayA) # KO
```

## `assert_that_int`

TODO

# Asynchronous assertions

For asynchronous assertion explanation, please refer to [this page](writing-tests#asynchronous-assertions).

## `await_for`

TODO