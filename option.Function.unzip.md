[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / unzip

# Function: unzip()

> **unzip**\<`A`, `B`\>(`self`): [[`Option`](../wiki/option.Class.Option)\<`A`\>, [`Option`](../wiki/option.Class.Option)\<`B`\>]

Unzips an option containing a tuple of two options.

If `this` is `Some([a, b])` this method returns `(Some(a), Some(b))`. Otherwise, `(None, None)` is returned.

## Type parameters

• **A**

• **B**

## Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<[`A`, `B`]\>

## Returns

[[`Option`](../wiki/option.Class.Option)\<`A`\>, [`Option`](../wiki/option.Class.Option)\<`B`\>]

## Source

[option/index.ts:477](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/option/index.ts#L477)
