You can fork this handy template as a base for your plugin
https://github.com/jnordberg/wintersmith-plugin

Wintersmith plugins are packaged as node.js modules, they are expected to export a function that accepts a environment and callback argument.

``` javascript
function plugin(env, callback) {
```

The `env` is your wintersmith site's environment, at this point no content or templates are loaded.

#### `env.registerContentPlugin(contentGroup, pattern, contentPlugin)`

TODO

#### `env.registerTemplatePlugin(pattern, templatePlugin)`

TODO

#### `env.registerGenerator(contentGroup, generatorFn)`

TODO

#### `env.registerView(name, viewFn)`

TODO

