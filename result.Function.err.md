[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / err

# Function: err()

> **err**\<`T`, `E`\>(`self`): [`Option`](../wiki/option.Class.Option)\<`E`\>

Converts from `Result<T, E>` to `Option<E>`.

Converts `this` into an `Option<E>`, consuming `this`, and discarding the success value, if any.

## Type parameters

• **T**

• **E**

## Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

## Returns

[`Option`](../wiki/option.Class.Option)\<`E`\>

## Source

[result/index.ts:105](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/result/index.ts#L105)
