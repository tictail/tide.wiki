Extend the `Actions` class from the Tide library to create your actions.

```JavaScript
import {List} from 'immutable'
import {Actions} from 'tide'

class TodoActions extends Actions {
  addTodo(todo) {
    this.mutate('todos', (todos) => todos.push(todo))
  }

  loadTodos() {
    const todos = List.of(1, 2, 3).map((i) => ({
      id: i,
      text: `Item ${i + 1}`,
      done: false
    }))

    this.mutate('todos', todos)
  }
}

export default TodoActions
```

## Properties
#### `<Tide> tide`
The tide instance that the actions are registered on.

## Methods
#### `initialize()`
Called after the class has been instantiated. Use this for any additional setup.

#### `<State> getState()`
Return the current global state.

#### `setState(<State> state)`
Set the global state. This also triggers a change event.

#### `updateState(<Function> updater)`
Update the global state with the given updater function. The updater will be called with the current global state as the first argument. A change event will trigger after the state has been updated.

#### `mutate(keyPath, <Anytype> value |<Function> updater)`
Update the global state under the provided key path with the given value. One can also chose to pass a updater function which gets called with the existing value. The return value of the updater function will be the new value set for the passed key path. A change event will trigger after the state has been updated. These change events are deferred to the end of the calling function, so you can safely call `mutate` multiple times without performance impact.

#### `get(keyPath)`
Get the value from the global state under the provided key path.

#### `<Actions> getActions(<String> name)`
Get a registered `Actions` instance by its name. Returns all actions if name is left out.
