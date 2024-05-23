[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / Option

# Class: Option\<T\>

Optional values.

Type `Option` represents an optional value: every `Option` is either `Some` and contains a value, or `None`, and does not.

## Throws

All methods throw if the option has already been consumed.

## Type parameters

• **T**

## Constructors

### new Option()

> **new Option**\<`T`\>(`inner`): [`Option`](../wiki/option.Class.Option)\<`T`\>

#### Parameters

• **inner**: `None` \| `Some`\<`T`\>

#### Returns

[`Option`](../wiki/option.Class.Option)\<`T`\>

#### Source

[option/index.ts:38](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/option/index.ts#L38)

## Properties

### inner?

> `private` `optional` **inner**: `None` \| `Some`\<`T`\>

#### Source

[option/index.ts:36](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/option/index.ts#L36)

## Methods

### toString()

> **toString**(): `string`

#### Returns

`string`

#### Source

[option/index.ts:42](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/option/index.ts#L42)
