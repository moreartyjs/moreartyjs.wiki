* [Enabling requestAnimationFrame-rendering](#enabling-requestanimationframe-rendering)
  * [Adjacent updates are merged if possible](#adjacent-updates-are-merged-if-possible)

### Enabling requestAnimationFrame-rendering

**Morearty** supports rendering in [requestAnimationFrame](https://developer.mozilla.org/en/docs/Web/API/window.requestAnimationFrame). Just pass `requestAnimationFrameEnabled` property to `createContext` function:

```javascript
var ctx = Morearty.createContext(
  { // initial state
  },
  { // empty meta state
  },
  { // configuration
    requestAnimationFrameEnabled: true
  }
);
```

Note that enabling this feature will produce strange results when using controlled inputs, e.g. focus jumping to the end of the line. To fix that, Morearty provides requestAnimationFrame-friendly wrappers `Morearty.DOM.input`, `Morearty.DOM.textarea`, and `Morearty.DOM.option` like Om [does](https://github.com/swannodette/om/blob/master/src/om/dom.cljs).

If you use these wrappers, it's safe to enable `requestAnimationFrame` rendering. From our experience, it has proved to work well and is recommended. It is the default rendering mode in Om, and may become so in Morearty in the future.

#### Adjacent updates are merged if possible

In RAF-rendering mode Morearty merges adjacent updates into single render if there is a queued update which hasn't been rendered yet. This means that these two binding updates may be rendered in one pass:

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
