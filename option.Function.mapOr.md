[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / mapOr

# Function: mapOr()

> **mapOr**\<`T`, `U`\>(`d`, `f`): (`self`) => `U`

Returns the provided default result (if none), or applies a function to the contained value (if any).

Arguments passed to `mapOr` are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `mapOrElse`, which is lazily evaluated.

## Type parameters

• **T**

• **U**

## Parameters

• **d**: `U`

• **f**

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

`U`

## Source

[option/index.ts:212](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/option/index.ts#L212)
