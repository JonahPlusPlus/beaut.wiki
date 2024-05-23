[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / map

# Function: map()

> **map**\<`T`, `U`\>(`f`): (`self`) => [`Option`](../wiki/option.Class.Option)\<`U`\>

Maps an `Option<T>` to `Option<U>` by applying a function to a contained value (if `Some`) or returns `None` (if `None`).

## Type parameters

• **T**

• **U**

## Parameters

• **f**

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Option`](../wiki/option.Class.Option)\<`U`\>

## Source

[option/index.ts:183](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/option/index.ts#L183)
