* [How Morearty is implemented](#how-morearty-is-implemented)
* [Components API](#components-api)
  * [Getting Morearty context](#getting-morearty-context)
  * [Getting component's binding](#getting-components-binding)
* [Custom shouldComponentUpdate](#custom-shouldcomponentupdate)
* [Multi-binding components and default binding](#multi-binding-components-and-default-binding)

### How Morearty is implemented

**Morearty.js** is implemented as a React [mixin](http://facebook.github.io/react/docs/reusable-components.html#mixins). Mixins allow to enrich components API, i.e. methods defined on a mixin become available on a component instance.

So, every Morearty component should include:

```javascript
mixins: [Morearty.Mixin]
```

in its class declaration.

### Components API

In addition to casual [component API](http://facebook.github.io/react/docs/component-api.html) methods Morearty provides the following capabilities.

#### Getting Morearty context

Morearty.js context is available throught `getMoreartyContext` method:

```javascript
var ctx = this.getMoreartyContext();
// do whatever you want with context
```

See dedicated page on [context](Context) for a set o available operations on it.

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

### Custom shouldComponentUpdate

If customized `shouldComponentUpdate` is needed, declare `shouldComponentUpdateOverride` method accepting original `shouldComponentUpdate`, `nextProps`, and `nextState`, e.g.:

```javascript
shouldComponentUpdateOverride: function (shouldComponentUpdate, nextProps) {
  return shouldComponentUpdate() ||
    (this.props && nextProps && this.props.language !== nextProps.language);
}
```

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