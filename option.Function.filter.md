[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / filter

# Function: filter()

> **filter**\<`T`\>(`predicate`): (`self`) => [`Option`](../wiki/option.Class.Option)\<`T`\>

Returns None if the option is None, otherwise calls predicate with the wrapped value and returns:
- Some(t) if predicate returns true (where t is the wrapped value), and
- None if predicate returns false.

## Type parameters

• **T**

## Parameters

• **predicate**

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Option`](../wiki/option.Class.Option)\<`T`\>

## Source

[option/index.ts:295](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/option/index.ts#L295)
