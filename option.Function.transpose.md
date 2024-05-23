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

[option/index.ts:491](https://github.com/JonahPlusPlus/beaut/blob/d33b0bbfe6ee29ccf00797619cd38404616f6f29/src/option/index.ts#L491)
