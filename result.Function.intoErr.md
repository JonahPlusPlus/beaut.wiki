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

[result/index.ts:326](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/result/index.ts#L326)
