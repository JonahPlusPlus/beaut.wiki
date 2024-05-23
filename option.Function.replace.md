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

[option/index.ts:418](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/option/index.ts#L418)
