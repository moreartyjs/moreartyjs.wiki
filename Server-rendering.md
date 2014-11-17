The "official" Morearty approach to server-side rendering is to ensure that it is performed in one render cycle to save server resources. To ensure this behavior `renderOnce` configuration parameter may be passed when creating Morearty context. In this mode any state changes will be ignored.

This means that application state (just its relevant sub-part) should be pre-populated before calling `React.renderToString(bootstrappedComponent)`.

Server rendering is a relatively new topic, expect more details here in the near future. To summarize:

* enable "render once" mode by passing `renderOnce` parameter when creating context;
* prepare relevant app state in advance (just update root binding retrieved with `ctx.getBinding()`);
* [bootstrap](Bootstrapping the app#create-bootstrap-component) your application or its sub-set;
* render bootstrapped component to string.