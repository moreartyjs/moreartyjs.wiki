* [Big picture](#big-picture)
* [How bindings are used in Morearty](#how-bindings-are-used-in-morearty)
* [Immutability](#immutability)
* [Working with bindings](#working-with-bindings)
  * [Retrieving data](#retrieving-data)
  * [Updating data](#updating-data)
  * [Deleting and clearing data](#deleting-and-clearing-data)
  * [Merging data](#merging-data)
  * [Transactions and chaining](#transactions-and-chaining)
* [Using sub-bindings](#using-sub-bindings)
* [Listening for changes](#listening-for-changes)

### Big picture

_Binding_ is a central component of **Morearty.js** library.

It is responsible for:

* keeping an application state as an [Immutable.js](https://github.com/facebook/immutable-js) data structure;
* state modification using a well-defined interface that supports atomicity of changes, like Clojure's [atom](http://clojure.org/atoms) on steroids;
* restricting, or narrowing, visibility to the state's sub-part using _sub-bindings_ which are similar to cursors in some other implementations;
* providing state change notifications to registered listeners;
* attaching meta-information to the state's nodes.

### How bindings are used in Morearty

To create Morearty context initial state should be passed to `Morearty.createContext(...)` method. Morearty wraps it into binding and register change listener on it to be notified when re-rendering needs to be performed. This binding is accessible through `ctx.getBinding()` and points to the state's root. Sub-components receive bindings to the relevant sub-parts of the state by creating sub-bindings using `binding.sub('sub.path')` method.

### Immutability

Bindings are designed to work with Immutable.js. So, every time you get data from bindings, it's represented as primitives or immutable data structures. That means that some Immutable.js API knowledge is required to be able to use bindings effectively. Immutable.js is very powerful, easy to use, and quickly evolving library, see its [page](https://github.com/facebook/immutable-js) for documentation and tutorials.

### Working with bindings

Many binding methods accept `subpath` parameter. It may be specified as a string with `.` separators or as an array of strings and numbers (the latter - to access nested lists elements by index), e.g. `'path.to.nested.location'` or `['path', 'to', 'nested', 'location']`. In the examples below single string syntax will be used for better readability.

Bindings define a set of operations on data.

#### Retrieving data

```javascript
var immutableValue = binding.get();
// or
var immutableValueAtSubpath = binding.get('sub.path');
```

#### Updating data

```javascript
// directly
binding.set('key', 'value');

// or using a function
binding.update('optional.sub.path', function (immutableValue) {
  return immutableValue.set('key', 'value');
});
```

#### Deleting and clearing data

```javascript
binding.delete('optional.sub.path');
// or
binding.clear('optional.sub.path');
```

The latter does `coll.clear()` on nested immutable collection preserving its type.

#### Merging data

```javascript
var optionalPreserveConflicting = true;
binding.merge('optional.sub.path', optionalPreserveConflicting, Immutable.Map({ 'key': 'new value' }));
```

#### Transactions and chaining

Most of operations about (except `get`) return `this` binding and allow chaining. But it's usually required to make a set of changes at once, only notifying listeners at the end (re-rendering once). This functionality reminds database transactions and can be used like this:

```javascript
binding.atomically().
  set('key', 'new value').
  clear('sub.path').
  update(someAnotherBinding, 'another.sub.path', updateFunction).
  commit();
```

If you need to make changes silently (skipping listeners notification), pass `{ notify: false }` options object to `commit`.

### Using sub-bindings

Sub-bindings are created using `sub` method:

```javascript
var subBinding = binding.sub('sub.path');
```

Updates through sub-binding are visible to parent bindings and are fully synchronized:

```javascript
subBinding.set('key', 'new value');
binding.get('sub.path.key'); // === 'new value'
```

There's not much to say about sub-bindings, they are easy and intuitive to use.

### Listening for changes

Bindings support attaching change listeners:

```javascript
var listenerId = binding.addListener('optional.sub.path', function (changes) {
  // use changes.getPath/isValueChanged/getPreviousValue/etc methods
  // see API documentation for details
});
```

Listeners can be removed:

```javascript
binding.removeListener(listenerId);
```

or enabled/disabled/disabled during an operation:

```javascript
binding.disableListener(listenerId);
binding.enableListener(listenerId);
binding.withDisabledListener(listenerId, someOperationFunction);
```