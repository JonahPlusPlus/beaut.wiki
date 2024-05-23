[@jonahplusplus/beaut](../wiki/modules) / [result](../wiki/result) / mapOr

# Function: mapOr()

> **mapOr**\<`T`, `E`, `U`\>(`d`, `f`): (`self`) => `U`

Returns the provided default (if `Err`), or applies a function to the contained value (if `Ok`).

Arguments passed to `mapOr` are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `mapOrElse`, which is lazily evaluated.

## Type parameters

• **T**

• **E**

• **U**

## Parameters

• **d**: `U`

• **f**

## Returns

`Function`

### Parameters

• **self**: [`Result`](../wiki/result.Class.Result)\<`T`, `E`\>

### Returns

`U`

## Source

[result/index.ts:153](https://github.com/JonahPlusPlus/beaut/blob/a8f7c3ab82c59e05b4931be563fc270bb08ddcf9/src/result/index.ts#L153)
