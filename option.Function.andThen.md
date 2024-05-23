[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / andThen

# Function: andThen()

> **andThen**\<`T`, `U`\>(`f`): (`self`) => [`Option`](../wiki/option.Class.Option)\<`U`\>

Returns `None` if the option is `None`, otherwise calls `f` with the wrapped value and returns the result.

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

[option/index.ts:279](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/option/index.ts#L279)
