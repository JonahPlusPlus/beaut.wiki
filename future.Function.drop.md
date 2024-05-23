[@jonahplusplus/beaut](../wiki/modules) / [future](../wiki/future) / drop

# Function: drop()

> **drop**\<`T`\>(`self`): [`Task`](../wiki/future.Class.Task)\<`T`\>

Moves the value out of the task, leaving nothing behind.

This is useful for preserving ownership, since it makes the old option unusable.

## Type parameters

• **T**

## Parameters

• **self**: [`Task`](../wiki/future.Class.Task)\<`T`\>

## Returns

[`Task`](../wiki/future.Class.Task)\<`T`\>

## Source

[future/index.ts:100](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/future/index.ts#L100)
