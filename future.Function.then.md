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

[future/index.ts:158](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/future/index.ts#L158)
