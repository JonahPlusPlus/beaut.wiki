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

[option/index.ts:432](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/option/index.ts#L432)
