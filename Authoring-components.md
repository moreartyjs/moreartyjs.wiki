* [How Morearty is implemented](#how-morearty-is-implemented)
* [Passing bindings to sub-components](#passing-bindings-to-sub-components)
 * [Using an attribute](#using-an-attribute)
 * [Using observed bindings](#using-observed-bindings)
   * [Observed bindings limitations](#observed-bindings-limitations)
* [Components API](#components-api)
  * [Getting Morearty context](#getting-morearty-context)
  * [Getting component's binding](#getting-components-binding)
  * [Listening for state changes](#listening-for-state-changes)
* [Auto-defined services components provide](#auto-defined-services-components-provide)
  * [Auto-defined shouldComponentUpdate](#auto-defined-shouldcomponentupdate)
  * [Default state publication](#default-state-publication)
    * [Default meta-state publication](#default-meta-state-publication)
* [Custom shouldComponentUpdate](#custom-shouldcomponentupdate)
  * [Using observed props](#using-observed-props)
* [Multi-binding components and default binding](#multi-binding-components-and-default-binding)
* [Component skeleton to start with](#component-skeleton-to-start-with)

### How Morearty is implemented

**Morearty.js** is implemented as a React [mixin](http://facebook.github.io/react/docs/reusable-components.html#mixins). Mixins allow to enrich components API, i.e. methods defined on a mixin become available on a component instance.

So, every Morearty component should include:

```javascript
mixins: [Morearty.Mixin]
```

in its class declaration.

Morearty listens for state changes and triggers re-rendering from the top. Since components get [shouldComponentUpdate](http://facebook.github.io/react/docs/component-specs.html#updating-shouldcomponentupdate) implementation based on the state they bind to, only components whose state was altered are re-rendered.

### Passing bindings to sub-components

[Binding](Binding) is a central concept in Morearty. As of Morearty *0.7.8* there are several ways to pass bindings to sub-components and make them eligible for auto-generated `shouldComponentUpdate`. Both approaches can be freely combined.

#### Using an attribute

Components can receive bindings to their state section using `binding` attribute:

```javascript
<MyComponent binding={ binding.sub('sub.path') } />
```

Attribute name can be set to a different value by passing appropriate option to `Morearty.createContext` method. See API documentation for details.

See [Multi-binding components and default binding](#multi-binding-components-and-default-binding) section below if you need to pass multiple bindings.

#### Using observed bindings

Morearty *0.7.8* introduced new less intrusive way of passing bindings around inspired by Om's [reference cursors](https://github.com/swannodette/om/wiki/Advanced-Tutorial#reference-cursors). It's less strict and is simpler for refactoring and experiments.

In a nutshell, instead of relying on binding attribute, just store your bindings in a shared module and add any required bindings to component's `observedBindings` array field:

```javascript
{
  observedBindings: [SharedBindings.prefsBinding],
  render: function () {
    var prefs = SharedBindings.prefsBinding.get();
    // ...
  }
}
```

Alternatively, use component's `observeBinding` method which will register binding as observed for you:

```javascript
{
  render: function () {
    this.observeBinding(SharedBindings.prefsBinding);
    var prefs = SharedBindings.prefsBinding.get();
    // ...
  }
}
```

Or in functional style:

```javascript
{
  render: function () {
    return this.observeBinding(SharedBindings.prefsBinding, function (prefs) {
      // ...
    });
  }
}
```

#### Observed bindings limitations

This approach feels more natural and is easier to work with in many scenarios but it has one major limitation: any observed binding in a component should also be 'observed' in any sense in all components above it. Otherwise parent's component `shouldComponentUpdate` may return `false`, and the rendering process will stop.

So, the **general rule** is: if some component observes path `/a/b/c` then all its ancestors should also be bound (using any method of passing bindings to sub-components) to that path or path above it (`/a/b/c`, `/a/b`, `/a`, or `/`).

### Components API

In addition to casual [component API](http://facebook.github.io/react/docs/component-api.html) methods Morearty provides the following capabilities.

#### Getting Morearty context

Morearty.js context is available throught `getMoreartyContext` method:

```javascript
var ctx = this.getMoreartyContext();
// do whatever you want with context
```

See dedicated page on [context](Context) for a set of available operations on it.

#### Getting component's binding

Component's bindings can be retrieved using `getDefaultBinding` or `getBinding` methods:

```javascript
var binding = this.getDefaultBinding();
var someValue = binding.get('sub.path');
// or
var namedBinding = this.getBinding('name');
var someOtherValue = namedBinding.get('sub.path');
```

See the section on [multi-binding components](#multi-binding-components-and-default-binding) for a difference between these two.

#### Listening for state changes

Components can leverage lifecycle bound changes notification using `addBindingListener` method:

```javascript
componentDidMount: function () {
  this.addBindingListener(this.getDefaultBinding(), 'optional.sub.path', function (changes) { /* ... */ });
}
```

The advantage of this approach in comparison with [manual](Binding#listening-for-changes) listener registration is that you don't need to keep listener id and remove the listener in `componentWillUnmount` - Morearty will do all this for you. To enable listener auto-removal on unmount, add

```javascript
shouldRemoveListeners: function () { return true; },
```

to you component class specification.

### Auto-defined services components provide

#### Auto-defined shouldComponentUpdate

Morearty components get correctly defined `shouldComponentUpdate` [method](http://facebook.github.io/react/docs/component-specs.html#updating-shouldcomponentupdate) that compares the component's state using straightforward JavaScript strict equals operator `===`. This gives good performance without any additional coding. See dedicated [section](#custom-shouldcomponentupdate) below if you need to override the default behavior.

#### Default state publication

Often, component needs to initialize its state on mount. In Morearty model, when component is mounted, its state may already contain some data. For example, you can persist application state to local storage by converting it to [transit-js](https://github.com/cognitect/transit-js) format and restore it on start (see [this](Serializing application state) section for examples). For this to work Morearty supports four merge strategies out of the box and the custom one:

* `Morearty.MergeStrategy.OVERWRITE` - overwrite existing state;
* `Morearty.MergeStrategy.OVERWRITE_EMPTY` - overwrite if existing state is empty (undefined or null);
* `Morearty.MergeStrategy.MERGE_PRESERVE` (default) - perform deep merge preserving existing values;
* `Morearty.MergeStrategy.MERGE_REPLACE` - perform deep merge replacing existing values;
* custom function accepting `currentState`, `defaultState` and returning merge result.

To initialize component's state on mount declare `getDefaultState` method:

```javascript
getDefaultState: function () {
  return Immutable.Map({
    name: null,
    status: '...'
  });
}
```

or for multi-binding component:

```javascript
getDefaultState: function () {
  return {
    default: Immutable.Map({
      name: null,
      status: '...'
    }),
    language: 'en'
  };
}
```

You can customize merge strategy by declaring `getMergeStrategy` method:

```javascript
getMergeStrategy: function () {
  return Morearty.MergeStrategy.OVERWRITE;
}
```

or for multi-binding component:

```javascript
getMergeStrategy: function () {
  return {
    default: Morearty.MergeStrategy.MERGE_PRESERVE,
    language: Morearty.MergeStrategy.OVERWRITE
  };
}
```

#### Default meta-state publication

In the same manner default meta state publication is supported since *0.7.12*. The only difference is method name: `getDefaultMetaState` instead of `getDefaultState`. Both methods share common merge strategy defined using `getMergeStrategy`.

### Custom shouldComponentUpdate

If customized `shouldComponentUpdate` is needed, declare `shouldComponentUpdateOverride` method accepting original `shouldComponentUpdate`, `nextProps`, and `nextState`, e.g.:

```javascript
shouldComponentUpdateOverride: function (shouldComponentUpdate, nextProps) {
  return shouldComponentUpdate() ||
    (this.props && nextProps && this.props.language !== nextProps.language);
}
```

#### Using observed props

In the preceding example declaring custom `shouldComponentUpdateOverride` method can be avoided by using observed props added in *0.7.13*:

```javascript
observedProps: ['language']
```

Observed props make auto-generated `shouldComponentUpdate` method to check additional properties for changes.

### Multi-binding components and default binding

For some components single binding may be not enough. For example, you display some data but display language is set globally in other state section. You can choose to pass language as an attribute and override `shouldComponentUpdate` method as above (if you don't do this, the component won't be re-rendered on attribute change). Alternatively, you can supply multiple bindings to your component in JavaScript object:

```javascript
render: function () {
  return MyComponent({ binding: { default: defaultBinding, language: languageBinding } });
}
```

When checking for modifications every component's binding will be assumed.

To comfortably extend your components to multiple bindings default binding concept is introduced. You start with single binding and acquire it using `this.getDefaultBinding()` method which always return single binding for single-binding components (no matter how it was passed - directly or in an object) and binding with key `default` (hence the name) for multi-binding components. When you move to multiple-binding you access your auxiliary bindings with `this.getBinding(name)` method while existing code stays intact:

```javascript
var binding = this.getDefaultBinding(); // no changes required
var languageBinding = this.getBinding('language');
var language = languageBinding.val();
// ...
```

As an alternative, consider using [observed bindings](#using-observed-bindings) introduced in *0.7.8*.

### Component skeleton to start with

Below is a component skeleton you can copy-paste and start play with:

```javascript
var MyComponent = React.createClass({
  displayName: 'UnnamedComponent', // TODO give name
  mixins: [Morearty.Mixin],

  render: function () {
    return null; // TODO render something
  }
});
```