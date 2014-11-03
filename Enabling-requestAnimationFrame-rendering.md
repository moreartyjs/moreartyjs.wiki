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