[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / zip

# Function: zip()

> **zip**\<`T`, `U`\>(`other`): (`self`) => [`Option`](../wiki/option.Class.Option)\<[`T`, `U`]\>

Zips `this` with another `Option`.

If `this` is `Some(s)` and other is `Some(o)`, this method returns `Some([s, o])`. Otherwise, `None` is returned.

## Type parameters

• **T**

• **U**

## Parameters

• **other**: [`Option`](../wiki/option.Class.Option)\<`U`\>

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Option`](../wiki/option.Class.Option)\<[`T`, `U`]\>

## Source

[option/index.ts:432](https://github.com/JonahPlusPlus/beaut/blob/60fa610afa8c9a3593f853ba1647520445b0c4f7/src/option/index.ts#L432)
