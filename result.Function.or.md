[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / or

# Function: or()

> **or**\<`T`, `E`\>(`res`): (`self`) => [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

Returns `res` if the result is `Err`, otherwise returns the `Ok` value of `self`.

Arguments passed to `or` are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `orElse`, which is lazily evaluated.

## Type parameters

• **T**

• **E**

## Parameters

• **res**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

## Returns

`Function`

### Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

### Returns

[`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

## Source

[result/index.ts:379](https://github.com/JonahPlusPlus/beaut/blob/60fa610afa8c9a3593f853ba1647520445b0c4f7/src/result/index.ts#L379)
