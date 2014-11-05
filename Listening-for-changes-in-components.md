Since bindings support [listeners](Binding#listening-for-changes), it's possible to attach listeners to path nodes and react to changes accordingly, e.g. fetch data from the server, update state, whatever. Disadvantage of this approach is in the need to persist listener id and detach listener when you're done, e.g. in [componentWillUnmount](http://facebook.github.io/react/docs/component-specs.html#unmounting-componentwillunmount).

It's usually easier to rely on React component's [componentDidUpdate](http://facebook.github.io/react/docs/component-specs.html#updating-shouldcomponentupdate) lifecycle method and use Morearty context [isChanged](Context#checking-if-state-node-is-changed):

```javascript
componentDidUpdate: function () {
  var ctx = this.getMoreartyContext();
  if (ctx.isChanged(this.getDefaultBinding(), 'sub.path')) {
    // sub.path changed, do something
  }
}
```

This way every time a component's binding is changed `componentDidUpdate` is called.