[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / ok

# Function: ok()

> **ok**\<`T`, `E`\>(`self`): [`Option`](../wiki/option.Class.Option)\<`T`\>

Converts from `Result<T, E>` to `Option<T>`.

Converts `this` into an `Option<T>`, consuming `this`, and discarding the error, if any.

## Type parameters

• **T**

• **E**

## Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

## Returns

[`Option`](../wiki/option.Class.Option)\<`T`\>

## Source

[result/index.ts:95](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/result/index.ts#L95)
