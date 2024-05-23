[@jonahplusplus/beaut](../wiki/modules) / result

# result

## Index

### Classes

| Class | Description |
| :------ | :------ |
| [Result](../wiki/result.Class.Result) | Monadic error handling. |

### Type Aliases

| Type alias | Description |
| :------ | :------ |
| [ResultObject](../wiki/result.Type.ResultObject) | A plain object representation of a result. |

### Functions

| Function | Description |
| :------ | :------ |
| [Err](../wiki/result.Function.Err) | An error of type `E`. |
| [Ok](../wiki/result.Function.Ok) | A successful value of type `T`. |
| [and](../wiki/result.Function.and) | Returns `res` if the result is `Ok`, otherwise returns the `Err` value of `self`. |
| [andThen](../wiki/result.Function.andThen) | Calls `op` if the result is `Ok`, otherwise returns the `Err` value of `self`. |
| [asMut](../wiki/result.Function.asMut) | Converts from `Result<T, E>` to `Result<Mut<T>, Mut<E>>`. |
| [asRef](../wiki/result.Function.asRef) | Converts from `Result<T, E>` to `Result<Ref<T>, Ref<E>>`. |
| [drop](../wiki/result.Function.drop) | Moves the value out of the result, leaving nothing behind. |
| [eq](../wiki/result.Function.eq) | Tests for shallow equality with another result. |
| [err](../wiki/result.Function.err) | Converts from `Result<T, E>` to `Option<E>`. |
| [expect](../wiki/result.Function.expect) | Returns the contained `Ok` value. |
| [expectErr](../wiki/result.Function.expectErr) | Returns the contained `Err` value. |
| [flatten](../wiki/result.Function.flatten) | Converts from `Result<Result<T, E>, E>` to `Result<T, E>`. |
| [inspect](../wiki/result.Function.inspect) | Calls a function with a reference to the contained value if `Ok`. |
| [inspectErr](../wiki/result.Function.inspectErr) | Calls a function with a reference to the contained value if `Err`. |
| [intoErr](../wiki/result.Function.intoErr) | Returns the contained `Err` value, but does not check if it is`Ok`. |
| [intoOk](../wiki/result.Function.intoOk) | Returns the contained `Ok` value, but does not check if it is `Err`. |
| [isErr](../wiki/result.Function.isErr) | Returns `true` if the result is `Err`. |
| [isErrAnd](../wiki/result.Function.isErrAnd) | Returns `true` if the result is `Err` and the value inside of it matches a predicate. |
| [isOk](../wiki/result.Function.isOk) | Returns `true` if the result is `Ok`. |
| [isOkAnd](../wiki/result.Function.isOkAnd) | Returns `true` if the result is `Ok` and the value inside of it matches a predicate. |
| [map](../wiki/result.Function.map) | Maps a `Result<T, E>` to `Result<U, E>` by applying a function to a contained `Ok` value, leaving an `Err` value untouched. |
| [mapErr](../wiki/result.Function.mapErr) | Maps a `Result<T, E>` to `Result<T, F>` by applying a function to a contained `Err` value, leaving an `Ok` value untouched. |
| [mapOr](../wiki/result.Function.mapOr) | Returns the provided default (if `Err`), or applies a function to the contained value (if `Ok`). |
| [mapOrElse](../wiki/result.Function.mapOrElse) | Maps a `Result<T, E>` to `U` by applying fallback function `d` to a contained `Err` value, or function `f` to a contained `Ok` value. |
| [ok](../wiki/result.Function.ok) | Converts from `Result<T, E>` to `Option<T>`. |
| [or](../wiki/result.Function.or) | Returns `res` if the result is `Err`, otherwise returns the `Ok` value of `self`. |
| [orElse](../wiki/result.Function.orElse) | Calls `op` if the result is `Err`, otherwise returns the `Ok` value of `self`. |
| [toObject](../wiki/result.Function.toObject) | Converts a result to a plain object. |
| [transpose](../wiki/result.Function.transpose) | Transposes a `Result` of an `Option` into an `Option` of a `Result`. |
| [unwrap](../wiki/result.Function.unwrap) | Returns the contained `Ok` value. |
| [unwrapErr](../wiki/result.Function.unwrapErr) | Returns the contained `Err` value. |
| [unwrapOr](../wiki/result.Function.unwrapOr) | Returns the contained `Ok` value or a provided default. |
| [unwrapOrElse](../wiki/result.Function.unwrapOrElse) | Returns the contained `Ok` value or computes it from a closure. |
