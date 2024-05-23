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

[option/index.ts:378](https://github.com/JonahPlusPlus/beaut/blob/d33b0bbfe6ee29ccf00797619cd38404616f6f29/src/option/index.ts#L378)
