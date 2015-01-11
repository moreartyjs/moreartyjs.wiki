* [Creating context](#creating-context)
* [Write your app](#write-your-app)
* [Create bootstrap component](#create-bootstrap-component)
* [Start rendering](#start-rendering)

### Creating context

First of all, create Morearty context:

```javascript
var ctx = Morearty.createContext();
```

Initial state and options can be passed when creating context. See API [documentation](https://rawgit.com/moreartyjs/moreartyjs/master/doc/Morearty.html#createContext) for details.

### Write your app

`App` is just an ordinary Morearty component: it defines Morearty mixin and receives binding through `binding` attribute and therefore gets auto-defined `shouldComponentUpdate` method. Its skeleton can be something like this (JSX syntax is completely optional):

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

### Create bootstrap component

Next, create bootstrap component:

```javascript
var Bootstrap = ctx.bootstrap(App);
```

### Start rendering

```javascript
React.render( // or renderToString for server-side rendering
  <Bootstrap />,
  document.getElementById('root')
);
```