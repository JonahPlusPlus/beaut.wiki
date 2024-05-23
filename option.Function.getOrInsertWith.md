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

[option/index.ts:378](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/option/index.ts#L378)
