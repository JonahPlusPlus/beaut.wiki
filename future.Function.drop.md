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

[future/index.ts:100](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/future/index.ts#L100)
