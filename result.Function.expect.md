[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / expect

# Function: expect()

> **expect**(`msg`): \<`T`, `E`\>(`self`) => `T`

Returns the contained `Ok` value.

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

`T`

## Throws

An `Error` with the passed message and the contents of `Err`.

## Source

[result/index.ts:234](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/result/index.ts#L234)
