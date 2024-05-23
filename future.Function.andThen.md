[@jonahplusplus/beaut](../wiki/modules) / [future](../wiki/future) / andThen

# Function: andThen()

> **andThen**\<`T`, `U`, `E`\>(`f`): (`fut`) => [`Future`](../wiki/future.Type.Future)\<[`Result`](../wiki/result.Class.Result)\<`U`, `E`\>\>

Executes another future after this one resolves successfully.
The success value is passed to a closure to create this subsequent future.

The provided closure `f` will only be called if this future is resolved to an `Ok`.
If this future resolves to an `Err`, rejects or was canceled, then the provided closure will never be invoked.
The `Error` type of this future and the future returned by `f` have to match.

## Type parameters

• **T**

• **U**

• **E**

## Parameters

• **f**

## Returns

`Function`

### Parameters

• **fut**: [`Future`](../wiki/future.Type.Future)\<[`Result`](../wiki/result.Class.Result)\<`T`, `E`\>\>

### Returns

[`Future`](../wiki/future.Type.Future)\<[`Result`](../wiki/result.Class.Result)\<`U`, `E`\>\>

## Source

[future/index.ts:190](https://github.com/JonahPlusPlus/beaut/blob/a768b0f6a62c516ab5d342c6966e47c7b54b828e/src/future/index.ts#L190)
