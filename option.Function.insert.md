[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / insert

# Function: insert()

> **insert**\<`T`\>(`value`): (`self`) => [`Mut`](../wiki/index.Interface.Mut)\<`T`\>

Inserts value into the option, then returns a mutable reference to it.

If the option already contains a value, the old value is dropped.

See also `getOrInsert`, which doesn’t update the value if the option already contains `Some`.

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

[option/index.ts:352](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/option/index.ts#L352)
