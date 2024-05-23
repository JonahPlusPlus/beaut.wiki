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

[result/index.ts:95](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/result/index.ts#L95)
