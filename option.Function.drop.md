[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / drop

# Function: drop()

> **drop**\<`T`\>(`self`): [`Option`](../wiki/option.Class.Option)\<`T`\>

Moves the value out of the option, leaving nothing behind.

This is useful for preserving ownership, since it makes the old option unusable.

## Type parameters

• **T**

## Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

## Returns

[`Option`](../wiki/option.Class.Option)\<`T`\>

## Source

[option/index.ts:526](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/option/index.ts#L526)
