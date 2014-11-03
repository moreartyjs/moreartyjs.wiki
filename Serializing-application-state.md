It's easy to serialize and deserialize Immutable.js data structures to [transit-js](https://github.com/cognitect/transit-js) format using the following helper:

```javascript
define(['transit', 'immutable'], function (Transit, Imm) {
  'use strict';

  var reader = Transit.reader('json', {
    arrayBuilder: {
      init: function () { return Imm.List.of().asMutable(); },
      add: function (ret, val) { return ret.push(val); },
      finalize: function (ret) { return ret.asImmutable(); },
      fromArray: function (arr) { return Imm.List(arr); }
    },
    mapBuilder: {
      init: function () { return Imm.Map().asMutable(); },
      add: function (ret, key, val) { return ret.set(key, val);  },
      finalize: function (ret) { return ret.asImmutable(); }
    },
    handlers: {
      set: function (arr) {
        return Imm.Set(arr);
      },
      orderedMap: function (arr) {
        return Imm.OrderedMap(arr);
      }
    }
  });

  var writer = Transit.writer("json-verbose", {
    handlers: Transit.map([
      Imm.List, Transit.makeWriteHandler({
        tag: function () { return 'array'; },
        rep: function (v) { return v; },
        stringRep: function () { return null; }
      }),
      Imm.Map, Transit.makeWriteHandler({
        tag: function () { return 'map'; },
        rep: function (v) { return v; },
        stringRep: function () { return null; }
      }),
      Imm.Set, Transit.makeWriteHandler({
        tag: function () { return 'set'; },
        rep: function (v) { return v.toArray(); },
        stringRep: function () { return null; }
      }),
      Imm.OrderedMap, Transit.makeWriteHandler({
        tag: function () { return 'orderedMap'; },
        rep: function (v) { return v.toArray().filter(function (x) { return x; }); },
        stringRep: function () { return null; }
      })
    ])
  });

  return {

    toTransit: function (immutableValue) {
      return writer.write(immutableValue);
    },

    fromTransit: function (ts) {
      return reader.read(ts);
    }

  };

});
```

Note that this doesn't limit you to just maps and lists but supports sets and ordered maps as well, allowing to model your app state more expressively.

Serialization example:

```javascript
var ctx = this.getMoreartyContext();
var currentState = ctx.getBinding().get();
var serializedState = TransitSvc.toTransit(currentState);
// persist serializedState
```

De-serialization example:

```javascript
var serializedState = ...; // retrieve serialized state
var restoredState = TransitSvc.fromTransit(serializedState);
ctx.replaceState(restoredState);
```