* [Big picture](#big-picture)
* [Context API](#context-api)
  * [Checking if state node is changed](#checking-if-state-node-is-changed)
  * [Getting root bindings](#getting-root-bindings)
  * [Resetting state to initial value](#resetting-state-to-initial-value)
  * [Replacing state](#replacing-state)
  * [Sharing context between multiple root components](#sharing-context-between-multiple-root-components)

### Big picture

Context encapsulates Morearty.js rendering state by keeping references to previous application state (and metadata state) and current. Both are immutable persistent data structures. This allows to determine if a component's state it's bound to is changed using straightforward equality check. If so, component is re-rendered, if no - the whole components sub-tree is skipped.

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

It performs deep comparison of immutable data structures (in contrast with equality check in render) and strict equality check for primitives. You can override this behavior by supplying a custom compare function as a third argument.

#### Getting root bindings

Context keeps references to bindings that hold the application state and meta-info state. They can be retrieved using `getBinding` and `getMetaBinding` methods.

#### Resetting state to initial value

Application state (or its sub-part) can be reset to its initial value specified when Morearty context was created.

```javascript
var optionalOptions = {
  notify: false, // notify listeners, true by default
  resetMeta: false, // reset metadata state as well, true by default
};
ctx.resetState('optional.sub.path', optionalOptions);
```

#### Replacing state

You may replace the whole application state. This can be used when you persist app state to some storage and restore it on start.

```javascript
ctx.replaceState(savedState, optionalMetaState);
```

#### Sharing context between multiple root components

Context can be shared between multiple root components each having its own React render routine. To achieve this call `copy` on the context before bootstrapping:

```javascript
var Bootstrap1 = Ctx.bootstrap(Foo);
var Bootstrap2 = Ctx.copy().bootstrap(Bar);
// ...
var BootstrapN = Ctx.copy().bootstrap(Baz);
```