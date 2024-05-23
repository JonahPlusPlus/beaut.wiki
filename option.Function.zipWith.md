[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / zipWith

# Function: zipWith()

> **zipWith**\<`T`, `U`, `R`\>(`other`, `f`): (`self`) => [`Option`](../wiki/option.Class.Option)\<`R`\>

Zips `this` and another Option with function `f`.

If `this` is `Some(s)` and other is `Some(o)`, this method returns `Some(f(s, o))`. Otherwise, `None` is returned.

## Type parameters

• **T**

• **U**

• **R**

## Parameters

• **other**: [`Option`](../wiki/option.Class.Option)\<`U`\>

• **f**

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Option`](../wiki/option.Class.Option)\<`R`\>

## Source

[option/index.ts:454](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/option/index.ts#L454)
