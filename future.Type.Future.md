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

[future/index.ts:115](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/future/index.ts#L115)
