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

[result/index.ts:326](https://github.com/JonahPlusPlus/beaut/blob/60fa610afa8c9a3593f853ba1647520445b0c4f7/src/result/index.ts#L326)
