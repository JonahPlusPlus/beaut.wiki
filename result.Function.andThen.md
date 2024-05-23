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

[result/index.ts:363](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/result/index.ts#L363)
