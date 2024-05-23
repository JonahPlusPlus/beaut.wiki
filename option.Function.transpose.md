[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / transpose

# Function: transpose()

> **transpose**\<`T`, `E`\>(`self`): [`Result`](../wiki/result.Class.Result)\<[`Option`](../wiki/option.Class.Option)\<`T`\>, `E`\>

Transposes an `Option` of a `Result` into a `Result` of an `Option`.

`None` will be mapped to `Ok(None)`. `Some(Ok(_))` and `Some(Err(_))` will be mapped to `Ok(Some(_))` and `Err(_)`.

## Type parameters

• **T**

• **E**

## Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<[`Result`](../wiki/result.Class.Result)\<`T`, `E`\>\>

## Returns

[`Result`](../wiki/result.Class.Result)\<[`Option`](../wiki/option.Class.Option)\<`T`\>, `E`\>

## Source

[option/index.ts:491](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/option/index.ts#L491)
