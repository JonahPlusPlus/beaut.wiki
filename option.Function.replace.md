[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / replace

# Function: replace()

> **replace**\<`T`\>(`value`): (`self`) => [`Option`](../wiki/option.Class.Option)\<`T`\>

Replaces the actual value in the option by the value given in parameter,
returning the old value if present, leaving a `Some` in its place without deinitializing either one.

## Type parameters

• **T**

## Parameters

• **value**: `T`

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Option`](../wiki/option.Class.Option)\<`T`\>

## Source

[option/index.ts:418](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/option/index.ts#L418)
