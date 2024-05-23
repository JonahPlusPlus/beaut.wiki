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

[result/index.ts:442](https://github.com/JonahPlusPlus/beaut/blob/60fa610afa8c9a3593f853ba1647520445b0c4f7/src/result/index.ts#L442)
