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

[result/index.ts:234](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/result/index.ts#L234)
