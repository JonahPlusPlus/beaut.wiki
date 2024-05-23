[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / andThen

# Function: andThen()

> **andThen**\<`T`, `U`\>(`f`): (`self`) => [`Option`](../wiki/option.Class.Option)\<`U`\>

Returns `None` if the option is `None`, otherwise calls `f` with the wrapped value and returns the result.

## Type parameters

• **T**

• **U**

## Parameters

• **f**

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Option`](../wiki/option.Class.Option)\<`U`\>

## Source

[option/index.ts:279](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/option/index.ts#L279)
