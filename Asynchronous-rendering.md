* [Subtleties of asynchronous rendering](#subtleties-of-asynchronous-rendering)
* [Benefits](#benefits)
  * [Adjacent updates are merged](#adjacent-updates-are-merged)

### Subtleties of asynchronous rendering

Starting with version 0.7 **Morearty** always renders asynchronously either in `requestAnimationFrame` or falling back to `setTimeout(render, 1000 / 60)`. You can force fallback rendering mode to prevent console warning if your runtime doesn't support `requestAnimationFrame` by passing `{ requestAnimationFrameEnabled: false }` when creating Morearty context.

To make asynchronous rendering work with controlled inputs, special wrappers under `Morearty.DOM` namespace are introduced (like in [Om](https://github.com/swannodette/om/blob/master/src/om/dom.cljs)):

* `Morearty.DOM.input`;
* `Morearty.DOM.textarea`;
* `Morearty.DOM.option`.

If you see some weird input behavior, like cursor jumping to line's end, it means that ordinary `React.DOM` inputs are used.

### Benefits

Async rendering dramatically simplifies reasoning about the application and improves performance. You don't need to manually wrap your binding changes in `setTimeout` to prevent nested rendering, e.g. when changing state while render is in progress. Just update your bindings as you go and all these changes will be considered when rendering time comes.

#### Adjacent updates are merged

To reiterate: adjacent updates are merged. This means that these two binding updates will be rendered in one pass:

```javascript
binding.set('path.1', 'foo');
binding.set('path.2', 'bar');
```

Nevertheless, it's always better to make them run in transaction explicitly:

```javascript
binding.atomically().
  set('path.1', 'foo').
  set('path.2', 'bar').
  commit();
```

See also: [Implicit transactions](Binding#implicit-transactions)