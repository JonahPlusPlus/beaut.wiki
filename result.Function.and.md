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

[result/index.ts:349](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/result/index.ts#L349)
