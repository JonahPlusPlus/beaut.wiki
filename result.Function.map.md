[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / map

# Function: map()

> **map**\<`T`, `U`\>(`f`): \<`E`\>(`self`) => [`Result`](../wiki/result.Class.Result)\<`U`, `E`\>

Maps a `Result<T, E>` to `Result<U, E>` by applying a function to a contained `Ok` value, leaving an `Err` value untouched.

This function can be used to compose the results of two functions.

## Type parameters

• **T**

• **U**

## Parameters

• **f**

## Returns

`Function`

### Type parameters

• **E**

### Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

### Returns

[`Result`](../wiki/result.Class.Result)\<`U`, `E`\>

## Source

[result/index.ts:137](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/result/index.ts#L137)
