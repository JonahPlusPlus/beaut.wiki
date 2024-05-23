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

[result/index.ts:289](https://github.com/JonahPlusPlus/beaut/blob/60fa610afa8c9a3593f853ba1647520445b0c4f7/src/result/index.ts#L289)
