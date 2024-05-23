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

[option/index.ts:418](https://github.com/JonahPlusPlus/beaut/blob/60fa610afa8c9a3593f853ba1647520445b0c4f7/src/option/index.ts#L418)
