[@jonahplusplus/beaut](../wiki/modules) / [future](../wiki/future) / Task

# Class: Task\<T\>

An extension of `Promise<T>`.

A task may be canceled.

## Type parameters

• **T**

## Constructors

### new Task()

> **new Task**\<`T`\>(`inner`): [`Task`](../wiki/future.Class.Task)\<`T`\>

#### Parameters

• **inner**: `TaskInner`\<`T`\>

#### Returns

[`Task`](../wiki/future.Class.Task)\<`T`\>

#### Source

[future/index.ts:27](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/future/index.ts#L27)

## Properties

### inner?

> `private` `optional` **inner**: `TaskInner`\<`T`\>

#### Source

[future/index.ts:25](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/future/index.ts#L25)
