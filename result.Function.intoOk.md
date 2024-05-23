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

[result/index.ts:316](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/result/index.ts#L316)
