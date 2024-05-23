[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / orElse

# Function: orElse()

> **orElse**\<`T`, `E`\>(`op`): (`self`) => [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

Calls `op` if the result is `Err`, otherwise returns the `Ok` value of `self`.

This function can be used for control flow based on result values.

## Type parameters

• **T**

• **E**

## Parameters

• **op**

## Returns

`Function`

### Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

### Returns

[`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

## Source

[result/index.ts:393](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/result/index.ts#L393)
