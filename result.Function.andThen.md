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

[result/index.ts:363](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/result/index.ts#L363)
