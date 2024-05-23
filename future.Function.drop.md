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

[future/index.ts:91](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/future/index.ts#L91)
