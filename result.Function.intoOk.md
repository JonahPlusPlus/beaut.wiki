[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / intoOk

# Function: intoOk()

> **intoOk**\<`T`\>(`self`): `T`

Returns the contained `Ok` value, but does not check if it is `Err`.

Since the error type is constrained to `never`, it can only be called on successful values.

## Type parameters

• **T**

## Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `never`\>

## Returns

`T`

## Source

[result/index.ts:316](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/result/index.ts#L316)
