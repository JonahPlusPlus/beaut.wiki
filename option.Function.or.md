[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / or

# Function: or()

> **or**\<`T`\>(`optb`): (`self`) => [`Option`](../wiki/option.Class.Option)\<`T`\>

Returns the option if it contains a value, otherwise returns `optb`.

Arguments passed to `or` are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `orElse`, which is lazily evaluated.

## Type parameters

• **T**

## Parameters

• **optb**: [`Option`](../wiki/option.Class.Option)\<`T`\>

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Option`](../wiki/option.Class.Option)\<`T`\>

## Source

[option/index.ts:313](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/option/index.ts#L313)
