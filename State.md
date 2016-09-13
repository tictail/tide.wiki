Your State is just a simple immutable data object, using one of the structures available from the [`Immutable` library](https://facebook.github.io/immutable-js/). Consider using a [`Record`](https://facebook.github.io/immutable-js/docs/#/Record), which enforces a a specific set of allowed keys and has default values.

```JavaScript
import {Record, List} from 'immutable'

const State = Record({
  todos: List(),
  todoInputText: '',
})

export default State
```
