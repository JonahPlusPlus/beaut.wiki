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

[result/index.ts:393](https://github.com/JonahPlusPlus/beaut/blob/60fa610afa8c9a3593f853ba1647520445b0c4f7/src/result/index.ts#L393)
