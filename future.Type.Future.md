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

[future/index.ts:124](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/future/index.ts#L124)
