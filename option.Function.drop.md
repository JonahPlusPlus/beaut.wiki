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

[option/index.ts:526](https://github.com/JonahPlusPlus/beaut/blob/60fa610afa8c9a3593f853ba1647520445b0c4f7/src/option/index.ts#L526)
