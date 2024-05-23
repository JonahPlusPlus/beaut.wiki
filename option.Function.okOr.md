[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / okOr

# Function: okOr()

> **okOr**\<`T`, `E`\>(`err`): (`self`) => [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

Transforms the `Option<T>` into a `Result<T, E>`, mapping `Some(v)` to `Ok(v)` and `None` to `Err(err)`.

Arguments passed to `okOr` are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `okOrElse`, which is lazily evaluated.

## Type parameters

• **T**

• **E**

## Parameters

• **err**: `E`

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

## Source

[option/index.ts:237](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/option/index.ts#L237)
