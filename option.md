[@jonahplusplus/beaut](../wiki/modules) / option

# option

## Index

### Classes

| Class | Description |
| :------ | :------ |
| [Option](../wiki/option.Class.Option) | Optional values. |

### Type Aliases

| Type alias | Description |
| :------ | :------ |
| [OptionObject](../wiki/option.Type.OptionObject) | A plain object representation of an option. |

### Functions

| Function | Description |
| :------ | :------ |
| [None](../wiki/option.Function.None) | No value. |
| [Some](../wiki/option.Function.Some) | Some value of type `T`. |
| [and](../wiki/option.Function.and) | Returns `None` if the option is `None`, otherwise returns `optb`. |
| [andThen](../wiki/option.Function.andThen) | Returns `None` if the option is `None`, otherwise calls `f` with the wrapped value and returns the result. |
| [asArray](../wiki/option.Function.asArray) | Returns an array of the contained value, if any. If this is `None`, an empty array is returned. |
| [asMut](../wiki/option.Function.asMut) | Converts from `Option<T>` to `Option<Mut<T>>`. |
| [asRef](../wiki/option.Function.asRef) | Converts from `Option<T>` to `Option<Ref<T>>`. |
| [assertDefined](../wiki/option.Function.assertDefined) | Used to assert that the `Option` is not consumed. |
| [drop](../wiki/option.Function.drop) | Moves the value out of the option, leaving nothing behind. |
| [eq](../wiki/option.Function.eq) | Tests for shallow equality with another option. |
| [expect](../wiki/option.Function.expect) | Returns the contained `Some` value. |
| [filter](../wiki/option.Function.filter) | Returns None if the option is None, otherwise calls predicate with the wrapped value and returns: |
| [flatten](../wiki/option.Function.flatten) | Converts from `Option<Option<T>>` to `Option<T>`. |
| [getOrInsert](../wiki/option.Function.getOrInsert) | Inserts value into the option if it is `None`, then returns a mutable reference to the contained value. |
| [getOrInsertWith](../wiki/option.Function.getOrInsertWith) | Inserts a value computed from `f` into the option if it is `None`, then returns a mutable reference to the contained value. |
| [insert](../wiki/option.Function.insert) | Inserts value into the option, then returns a mutable reference to it. |
| [inspect](../wiki/option.Function.inspect) | Calls a function with a reference to the contained value if `Some`. |
| [isNone](../wiki/option.Function.isNone) | Returns `true` if the option is a `None` value. |
| [isSome](../wiki/option.Function.isSome) | Returns `true` if the option is a `Some` value. |
| [isSomeAnd](../wiki/option.Function.isSomeAnd) | Returns `true` if the option is a `Some` and the value inside of it matches a predicate. |
| [map](../wiki/option.Function.map) | Maps an `Option<T>` to `Option<U>` by applying a function to a contained value (if `Some`) or returns `None` (if `None`). |
| [mapOr](../wiki/option.Function.mapOr) | Returns the provided default result (if none), or applies a function to the contained value (if any). |
| [mapOrElse](../wiki/option.Function.mapOrElse) | Computes a default function result (if none), or applies a different function to the contained value (if any). |
| [okOr](../wiki/option.Function.okOr) | Transforms the `Option<T>` into a `Result<T, E>`, mapping `Some(v)` to `Ok(v)` and `None` to `Err(err)`. |
| [okOrElse](../wiki/option.Function.okOrElse) | Transforms the `Option<T>` into a `Result<T, E>`, mapping `Some(v)` to `Ok(v)` and `None` to `Err(err())`. |
| [or](../wiki/option.Function.or) | Returns the option if it contains a value, otherwise returns `optb`. |
| [orElse](../wiki/option.Function.orElse) | Returns the option if it contains a value, otherwise calls `f` and returns the result. |
| [replace](../wiki/option.Function.replace) | Replaces the actual value in the option by the value given in parameter, |
| [take](../wiki/option.Function.take) | Takes the value out of the option, leaving a `None` in its place. |
| [takeIf](../wiki/option.Function.takeIf) | Takes the value out of the option, but only if the predicate evaluates to `true` on a mutable reference to the value. |
| [toArray](../wiki/option.Function.toArray) | Returns an array of the contained value, if any. If this is `None`, an empty array is returned. |
| [toObject](../wiki/option.Function.toObject) | Converts an option to a plain object. |
| [transpose](../wiki/option.Function.transpose) | Transposes an `Option` of a `Result` into a `Result` of an `Option`. |
| [unwrap](../wiki/option.Function.unwrap) | Returns the contained `Some` value. |
| [unwrapOr](../wiki/option.Function.unwrapOr) | Returns the contained `Some` value or a provided default. |
| [unwrapOrElse](../wiki/option.Function.unwrapOrElse) | Returns the contained `Some` value or computes it from a closure. |
| [unzip](../wiki/option.Function.unzip) | Unzips an option containing a tuple of two options. |
| [xor](../wiki/option.Function.xor) | Returns `Some` if exactly one of the options is `Some`, otherwise returns `None`. |
| [zip](../wiki/option.Function.zip) | Zips `this` with another `Option`. |
| [zipWith](../wiki/option.Function.zipWith) | Zips `this` and another Option with function `f`. |
