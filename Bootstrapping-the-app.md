* [Creating context](#creating-context)
* [Create bootstrap component](#create-bootstrap-component)
* [Write your app](#write-your-app)
* [Start rendering](#start-rendering)

### Creating context

First of all, create Morearty context:

```javascript
var ctx = Morearty.createContext(
  { /* initial state */ },
  { /* empty meta state */ },
  { /* configuration */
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

_[React context](https://github.com/facebook/react/blob/828efb798a94a631007efe966828fbc5b01613ea/src/core/ReactContext.js)_ feature is used in `render` method to allow each sub-component to access Morearty context.

### Write your app

`App` component used above is the first real Morearty component: it defines Morearty mixin and receives binding through `binding` attribute and therefore gets auto-defined `shouldComponentUpdate` method. Its skeleton can be something like this:

```javascript
var App = React.createClass({
  displayName: 'App',

  mixins: [Morearty.Mixin],

  render: function () {
    var binding = this.getDefaultBinding(); // from mixin
    return ( // it's up to you
      <div>
        <section1 binding={ binding.sub('section1') } />
        <section2 binding={ binding.sub('section2') } />
      </div>
    );
  }
});
```

### Start rendering

```javascript
React.render(
  <Bootstrap />,
  document.getElementById('root')
);
```