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

[option/index.ts:526](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/option/index.ts#L526)
