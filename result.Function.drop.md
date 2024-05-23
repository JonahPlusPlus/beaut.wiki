[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / drop

# Function: drop()

> **drop**\<`T`, `E`\>(`self`): [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

Moves the value out of the result, leaving nothing behind.

This is useful for preserving ownership, since it makes the old result unusable.

## Type parameters

• **T**

• **E**

## Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

## Returns

[`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

## Source

[result/index.ts:442](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/result/index.ts#L442)
