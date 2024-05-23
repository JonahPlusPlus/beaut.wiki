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

[option/index.ts:454](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/option/index.ts#L454)
