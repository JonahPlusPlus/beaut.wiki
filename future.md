[@jonahplusplus/beaut](../wiki/modules) / future

# future

## Index

### Enumerations

| Enumeration | Description |
| :------ | :------ |
| [TaskStatus](../wiki/future.Enumeration.TaskStatus) | Task status state. |

### Classes

| Class | Description |
| :------ | :------ |
| [Task](../wiki/future.Class.Task) | An extension of `Promise<T>`. |

### Type Aliases

| Type alias | Description |
| :------ | :------ |
| [Future](../wiki/future.Type.Future) | - |

### Functions

| Function | Description |
| :------ | :------ |
| [andThen](../wiki/future.Function.andThen) | Executes another future after this one resolves successfully. |
| [assertDefined](../wiki/future.Function.assertDefined) | Used to assert that the `Task` is not consumed. |
| [cancel](../wiki/future.Function.cancel) | Cancels a task. |
| [drop](../wiki/future.Function.drop) | Moves the value out of the task, leaving nothing behind. |
| [isPending](../wiki/future.Function.isPending) | Immediately checks if a task is pending. |
| [isRejected](../wiki/future.Function.isRejected) | Immediately checks if a task is rejected. |
| [isResolved](../wiki/future.Function.isResolved) | Immediately checks if a task is resolved. |
| [map](../wiki/future.Function.map) | Map this future’s output to a different type, returning a new future of the resulting type. |
| [run](../wiki/future.Function.run) | Runs a future. |
| [spawn](../wiki/future.Function.spawn) | Spawns a new task from a future. |
| [status](../wiki/future.Function.status) | Returns the current status of the task. |
| [then](../wiki/future.Function.then) | Chain on a computation for when a future finished, passing the result of the future to the provided closure `f`. |
| [use](../wiki/future.Function.use) | Get the promise of the task. |
