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

[option/index.ts:251](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/option/index.ts#L251)
