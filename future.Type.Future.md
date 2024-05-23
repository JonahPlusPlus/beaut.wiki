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

[future/index.ts:124](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/future/index.ts#L124)
