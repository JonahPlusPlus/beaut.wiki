[@jonahplusplus/beaut](../wiki/modules) / [future](../wiki/future) / Future

# Type alias: Future()\<T\>

> **Future**\<`T`\>: (`resolve`, `reject`) => () => `void` \| `void`

A lazy, extended promise.

A future is simply an executor which has not been used by a task.
The executor may return a callback to cancel the promise.

## Type parameters

• **T**

## Parameters

• **resolve**

• **reject**

## Returns

() => `void` \| `void`

## Source

[future/index.ts:124](https://github.com/JonahPlusPlus/beaut/blob/60fa610afa8c9a3593f853ba1647520445b0c4f7/src/future/index.ts#L124)
