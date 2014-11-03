* [Creating context](#creating-context)
* [Create bootstrap component](#create-bootstrap-component)
* [Write your app](#write-your-app)
* [Start rendering](#start-rendering)

### Creating context

First of all, create Morearty context:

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

### Create bootstrap component

Next, create bootstrap component (examples below use JSX syntax that is completely optional):

```javascript
var Bootstrap = React.createClass({
  displayName: 'AppRoot',

  componentWillMount: function () {
    ctx.init(this);
  },

  render: function () {
    return React.withContext({ morearty: ctx }, function () { // pass Morearty context downside
      return <App binding={ ctx.getBinding() } />;            // your App component
    });
  }
});
```

_React context_ feature is used in `render` method to allow each sub-component to access Morearty context.

### Write your app

`App` component above is the first real Morearty component: it receives binding through `binding` attribute and therefore gets auto-defined `shouldComponentUpdate` method.

### Start rendering

```javascript
React.render(
  <Bootstrap />,
  document.getElementById('root')
);
```