_Binding_ is a central component of **Morearty.js** library.

It is responsible for:

* keeping an application state as an [Immutable.js](https://github.com/facebook/immutable-js) data structure;
* state modification using a well-defined interface that supports atomicity of changes, like Clojure's [atom](http://clojure.org/atoms) on steroids;
* restricting, or narrowing, visibility to the state's sub-part using _sub-bindings_ which are similar to cursors in some other implementations;
* providing state change notifications to registered listeners;
* attaching meta-information to the state's nodes.