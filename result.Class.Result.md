[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / Result

# Class: Result\<T, E\>

Monadic error handling.

Type `Result` represents a success or error; every `Result` is either `Ok` and contains a value `T`, or `Err`, and contains an error `E`.

## Throws

All methods throw if the result has already been consumed.

## Type parameters

• **T**

• **E**

## Constructors

### new Result()

> **new Result**\<`T`, `E`\>(`inner`): [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

#### Parameters

• **inner**: `Ok`\<`T`\> \| `Err`\<`E`\>

#### Returns

[`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

#### Source

[result/index.ts:36](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/result/index.ts#L36)

## Properties

### inner?

> `private` `optional` **inner**: `Ok`\<`T`\> \| `Err`\<`E`\>

#### Source

[result/index.ts:34](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/result/index.ts#L34)

## Methods

### toString()

> **toString**(): `string`

#### Returns

`string`

#### Source

[result/index.ts:40](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/result/index.ts#L40)
