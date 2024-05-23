[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / and

# Function: and()

> **and**\<`U`, `E`\>(`res`): \<`T`\>(`self`) => [`Result`](../wiki/result.Class.Result)\<`U`, `E`\>

Returns `res` if the result is `Ok`, otherwise returns the `Err` value of `self`.

Arguments passed to `and` are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `andThen`, which is lazily evaluated.

## Type parameters

• **U**

• **E**

## Parameters

• **res**: [`Result`](../wiki/result.Class.Result)\<`U`, `E`\>

## Returns

`Function`

### Type parameters

• **T**

### Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

### Returns

[`Result`](../wiki/result.Class.Result)\<`U`, `E`\>

## Source

[result/index.ts:349](https://github.com/JonahPlusPlus/beaut/blob/60fa610afa8c9a3593f853ba1647520445b0c4f7/src/result/index.ts#L349)
