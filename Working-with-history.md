* [Initializing history](#initializing-history)
* [History module API](#history-module-api)
  * [Checking for undo/redo information](#checking-for-undoredo-information)
  * [Undoing/redoing](#undoingredoing)
  * [Clearing history](#clearing0history)
  * [Shutting down history](#shutting-down-history)

### Initializing history

**Morearty.js** provides history module that can be used to implement undo/redo in a straightforward way.

Having a binding pointing to an application state part you want to enable history for:

```javascript
var binding = this.getDefaultBinding().sub('formData');
Morearty.History.init(binding);
```

This will initialize history and enable appropriate listener. History is kept in binding's meta state and does not pollute the main state. See [Binding](Binding#attaching-meta-information) documentation for more information on meta-info support in bindings.

### History module API

History module API provides the following:

#### Checking for undo/redo information

```javascript
var hasUndo = Morearty.History.hasUndo(binding);
var hasRedo = Morearty.History.hasRedo(binding);
```

#### Undoing/redoing

```javascript
Morearty.History.undo(binding);
// or
Morearty.History.redo(binding);
```

#### Clearing history

```javascript
Morearty.History.clear(binding);
```

#### Shutting down history

```javascript
Morearty.History.destroy(binding);
```