[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / or

# Function: or()

> **or**\<`T`\>(`optb`): (`self`) => [`Option`](../wiki/option.Class.Option)\<`T`\>

Returns the option if it contains a value, otherwise returns `optb`.

Arguments passed to `or` are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `orElse`, which is lazily evaluated.

## Type parameters

• **T**

## Parameters

• **optb**: [`Option`](../wiki/option.Class.Option)\<`T`\>

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Option`](../wiki/option.Class.Option)\<`T`\>

## Source

[option/index.ts:313](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/option/index.ts#L313)
