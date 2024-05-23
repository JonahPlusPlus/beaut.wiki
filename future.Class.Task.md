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

[future/index.ts:27](https://github.com/JonahPlusPlus/beaut/blob/d33b0bbfe6ee29ccf00797619cd38404616f6f29/src/future/index.ts#L27)

## Properties

### inner?

> `private` `optional` **inner**: `TaskInner`\<`T`\>

#### Source

[future/index.ts:25](https://github.com/JonahPlusPlus/beaut/blob/d33b0bbfe6ee29ccf00797619cd38404616f6f29/src/future/index.ts#L25)
