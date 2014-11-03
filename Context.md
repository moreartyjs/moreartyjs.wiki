* [Big picture](#big-picture)
* [Context API](#context-api)
  * [Checking if state node is changed](#checking-if-state-node-is-changed)

### Big picture

Context encapsulates Morearty.js rendering state by keeping references to previous application state (and metadata state) and next ones. Both are immutable data structures. This allows to determine if a component's state it's bound to is changed. If so, component is re-rendered, if no - the whole components sub-tree is skipped.

### Context API

#### Checking if state node is changed

Since context has the knowledge of current and next state, it allows to check if some part of the application state was changed after last render.

```javascript
var ctx = this.getMoreartyContext();
var binding = this.getDefaultBinding();
var changed = ctx.isChanged(binding, 'optional.sub.path');
if (changed) {
  // e.g., re-fetch data from server
}
```

It performs deep comparison of immutable data structures and strict equality check for primitives. You can override this behavior by supplying a custom compare function as a third argument.