[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / okOrElse

# Function: okOrElse()

> **okOrElse**\<`T`, `E`\>(`err`): (`self`) => [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

Transforms the `Option<T>` into a `Result<T, E>`, mapping `Some(v)` to `Ok(v)` and `None` to `Err(err())`.

## Type parameters

• **T**

• **E**

## Parameters

• **err**

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

## Source

[option/index.ts:251](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/option/index.ts#L251)
