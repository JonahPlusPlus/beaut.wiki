[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / getOrInsertWith

# Function: getOrInsertWith()

> **getOrInsertWith**\<`T`\>(`f`): (`self`) => [`Mut`](../wiki/index.Interface.Mut)\<`T`\>

Inserts a value computed from `f` into the option if it is `None`, then returns a mutable reference to the contained value.

## Type parameters

• **T**

## Parameters

• **f**

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Mut`](../wiki/index.Interface.Mut)\<`T`\>

## Source

[option/index.ts:378](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/option/index.ts#L378)
