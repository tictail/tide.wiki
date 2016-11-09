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

#### `setState(<State> state, [<Object> options])`
Shorthand for `this.tide.setState(state, options)`. See [[Base]].

#### `updateState(<Function> updater, [<Object> options])`
Shorthand for `this.tide.updateState(updater, options)`. See [[Base]]. 

#### `mutate(keyPath, <Anytype> value |<Function> updater, [<Object> options])`
Shorthand for `this.tide.mutate(keyPath, value, options)`. See [[Base]].

#### `get(keyPath)`
Get the value from the global state under the provided key path.

#### `<Actions> getActions(<String> name)`
Get a registered `Actions` instance by its name. Returns all actions if name is left out.
