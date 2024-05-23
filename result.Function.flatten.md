[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / flatten

# Function: flatten()

> **flatten**\<`T`, `E`\>(`self`): [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

Converts from `Result<Result<T, E>, E>` to `Result<T, E>`.

## Type parameters

• **T**

• **E**

## Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<[`Result`](../wiki/result.Class.Result)\<`T`, `E`\>, `E`\>

## Returns

[`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

## Source

[result/index.ts:421](https://github.com/JonahPlusPlus/beaut/blob/60fa610afa8c9a3593f853ba1647520445b0c4f7/src/result/index.ts#L421)
