[@jonahplusplus/beaut](../wiki/modules) / [option](../wiki/option) / and

# Function: and()

> **and**\<`T`, `U`\>(`optb`): (`self`) => [`Option`](../wiki/option.Class.Option)\<`U`\>

Returns `None` if the option is `None`, otherwise returns `optb`.

Arguments passed to `and` are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `andThen`, which is lazily evaluated.

## Type parameters

• **T**

• **U**

## Parameters

• **optb**: [`Option`](../wiki/option.Class.Option)\<`U`\>

## Returns

`Function`

### Parameters

• **self**: [`Option`](../wiki/option.Class.Option)\<`T`\>

### Returns

[`Option`](../wiki/option.Class.Option)\<`U`\>

## Source

[option/index.ts:269](https://github.com/JonahPlusPlus/beaut/blob/d33b0bbfe6ee29ccf00797619cd38404616f6f29/src/option/index.ts#L269)
