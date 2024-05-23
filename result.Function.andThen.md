[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / andThen

# Function: andThen()

> **andThen**\<`T`, `E`, `U`\>(`op`): (`self`) => [`Result`](../wiki/result.Class.Result)\<`U`, `E`\>

Calls `op` if the result is `Ok`, otherwise returns the `Err` value of `self`.

This function can be used for control flow based on result values.

## Type parameters

• **T**

• **E**

• **U**

## Parameters

• **op**

## Returns

`Function`

### Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

### Returns

[`Result`](../wiki/result.Class.Result)\<`U`, `E`\>

## Source

[result/index.ts:363](https://github.com/JonahPlusPlus/beaut/blob/46522b3830abb28e1ef418c55b73894727d05b7a/src/result/index.ts#L363)
