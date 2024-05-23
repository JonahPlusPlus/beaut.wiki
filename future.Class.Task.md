[@jonahplusplus/beaut](../wiki/modules) / [future](../wiki/future) / Task

# Class: Task\<T\>

An extended definition of `Promise<T>`.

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

[future/index.ts:27](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/future/index.ts#L27)

## Properties

### inner?

> `private` `optional` **inner**: `TaskInner`\<`T`\>

#### Source

[future/index.ts:25](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/future/index.ts#L25)
