[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / expectErr

# Function: expectErr()

> **expectErr**(`msg`): \<`T`, `E`\>(`self`) => `E`

Returns the contained `Err` value.

## Parameters

• **msg**: `string`

## Returns

`Function`

### Type parameters

• **T**

• **E**

### Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

### Returns

`E`

## Throws

An `Error` with the passed message and the contents of `Ok`.

## Source

[result/index.ts:289](https://github.com/JonahPlusPlus/beaut/blob/d33b0bbfe6ee29ccf00797619cd38404616f6f29/src/result/index.ts#L289)
