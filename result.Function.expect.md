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

[result/index.ts:234](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/result/index.ts#L234)
