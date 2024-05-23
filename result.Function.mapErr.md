[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / mapErr

# Function: mapErr()

> **mapErr**\<`T`, `E`, `F`\>(`f`): (`self`) => [`Result`](../wiki/result.Class.Result)\<`T`, `F`\>

Maps a `Result<T, E>` to `Result<T, F>` by applying a function to a contained `Err` value, leaving an `Ok` value untouched.

This function can be used to pass through a successful result while handling an error.

## Type parameters

• **T**

• **E**

• **F**

## Parameters

• **f**

## Returns

`Function`

### Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

### Returns

[`Result`](../wiki/result.Class.Result)\<`T`, `F`\>

## Source

[result/index.ts:185](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/result/index.ts#L185)
