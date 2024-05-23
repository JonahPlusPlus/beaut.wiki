[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / transpose

# Function: transpose()

> **transpose**\<`T`, `E`\>(`self`): [`Option`](../wiki/option.Class.Option)\<[`Result`](../wiki/result.Class.Result)\<`T`, `E`\>\>

Transposes a `Result` of an `Option` into an `Option` of a `Result`.

`Ok(None)` will be mapped to `None`. `Ok(Some(_))` and `Err(_)` will be mapped to `Some(Ok(_))` and `Some(Err(_))`.

## Type parameters

• **T**

• **E**

## Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<[`Option`](../wiki/option.Class.Option)\<`T`\>, `E`\>

## Returns

[`Option`](../wiki/option.Class.Option)\<[`Result`](../wiki/result.Class.Result)\<`T`, `E`\>\>

## Source

[result/index.ts:407](https://github.com/JonahPlusPlus/beaut/blob/60fa610afa8c9a3593f853ba1647520445b0c4f7/src/result/index.ts#L407)
