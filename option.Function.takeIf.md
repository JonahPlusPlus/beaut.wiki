[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / takeIf

# Function: takeIf()

> **takeIf**\<`T`\>(`predicate`): (`self`) => [`Option`](../wiki/option.Class.Option)\<`T`\>

Takes the value out of the option, but only if the predicate evaluates to `true` on a mutable reference to the value.

In other words, replaces self with `None` if the predicate returns `true`. This method operates similar to `take` but conditional.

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

[option/index.ts:403](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/option/index.ts#L403)
