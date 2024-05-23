[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / getOrInsert

# Function: getOrInsert()

> **getOrInsert**\<`T`\>(`value`): (`self`) => [`Mut`](../wiki/index.Interface.Mut)\<`T`\>

Inserts value into the option if it is `None`, then returns a mutable reference to the contained value.

See also `insert`, which updates the value even if the option already contains `Some`.

## Type parameters

• **T**

## Parameters

• **value**: `T`

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Mut`](../wiki/index.Interface.Mut)\<`T`\>

## Source

[option/index.ts:365](https://github.com/JonahPlusPlus/beaut/blob/d33b0bbfe6ee29ccf00797619cd38404616f6f29/src/option/index.ts#L365)
