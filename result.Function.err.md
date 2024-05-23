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

[result/index.ts:105](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/result/index.ts#L105)
