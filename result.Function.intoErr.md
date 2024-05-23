[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / intoErr

# Function: intoErr()

> **intoErr**\<`E`\>(`self`): `E`

Returns the contained `Err` value, but does not check if it is`Ok`.

Since the sucess type is constrained to `never`, it can only be called on error values.

## Type parameters

• **E**

## Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`never`, `E`\>

## Returns

`E`

## Source

[result/index.ts:326](https://github.com/JonahPlusPlus/beaut/blob/d33b0bbfe6ee29ccf00797619cd38404616f6f29/src/result/index.ts#L326)
