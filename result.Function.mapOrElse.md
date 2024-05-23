[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / mapOrElse

# Function: mapOrElse()

> **mapOrElse**\<`T`, `E`, `U`\>(`d`, `f`): (`self`) => `U`

Maps a `Result<T, E>` to `U` by applying fallback function `d` to a contained `Err` value, or function `f` to a contained `Ok` value.

This function can be used to unpack a successful result while handling an error.

## Type parameters

• **T**

• **E**

• **U**

## Parameters

• **d**

• **f**

## Returns

`Function`

### Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

### Returns

`U`

## Source

[result/index.ts:168](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/result/index.ts#L168)
