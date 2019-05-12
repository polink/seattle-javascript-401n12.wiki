![cf](http://i.imgur.com/7v5ASc8.png) Reading 32: Combining Reducers
## Readings
* Read [combine reducers](http://redux.js.org/docs/api/combineReducers.html)<br>

combineReducers(reducer)
helper function that has values of different reducing functions and reduces it to a single reducing <strike>reductive</strike> function.

(reducer) object: reducers that need to be combined into one
Syntax for this can be:
combineReducer({reducer1, reducer2})
which is the same as
combineReducer({reducer1: reducer1, reducer2: reducer2})

End provides code examples via a few different js snippets.