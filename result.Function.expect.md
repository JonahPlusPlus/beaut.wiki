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

[result/index.ts:234](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/result/index.ts#L234)
