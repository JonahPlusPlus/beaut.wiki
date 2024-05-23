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

[future/index.ts:124](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/future/index.ts#L124)
