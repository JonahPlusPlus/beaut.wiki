[@jonahplusplus/beaut](../wiki/modules) / [future](../wiki/future) / then

# Function: then()

> **then**\<`T`, `U`\>(`f`): (`fut`) => [`Future`](../wiki/future.Type.Future)\<`U`\>

Chain on a computation for when a future finished, passing the result of the future to the provided closure `f`.

The closure must return a new future and is only run *after* successful completion of the self future.

## Type parameters

• **T**

• **U**

## Parameters

• **f**

## Returns

`Function`

### Parameters

• **fut**: [`Future`](../wiki/future.Type.Future)\<`T`\>

### Returns

[`Future`](../wiki/future.Type.Future)\<`U`\>

## Source

[future/index.ts:158](https://github.com/JonahPlusPlus/beaut/blob/8c5310a61944956a81c9a59a0ad9d739aae4a929/src/future/index.ts#L158)
