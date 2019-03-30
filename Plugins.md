Plugin listing. If you write a plugin feel free to add it to this list. Plugins published on npm with the keyword `wintersmith-plugin` will also show up in the command line tool's plugin listing `wintersmith plugin list`.

### [wintersmith-asis](https://github.com/luckyrandom/wintersmith-asis)
Pass the content as is, so it will not be modified by other content plugins.

### [wintersmith-nap](https://github.com/etabits/wintersmith-nap)
Minimal plugin to connect wintersmith with [nap](https://github.com/craigspaeth/nap), an asset manager (less/css, coffeescript/javascript and jst)

### [wintersmith-browserify](https://github.com/jnordberg/wintersmith-browserify)

> browser-side require() the node.js way

[browserify](https://github.com/substack/node-browserify) plugin that follows `.js` and `.coffee` files require() calls and bundles them.


### [wintersmith-livereload](https://github.com/jnordberg/wintersmith-livereload)

[LiveReload](https://github.com/livereload) plugin that reloads your browser when a file changes.


### [wintersmith-pandoc](https://github.com/lhagan/wintersmith-pandoc)

Renders markdown content using [Pandoc](http://johnmacfarlane.net/pandoc/) instead of [marked](https://github.com/chjj/marked).


### [wintersmith-markdown-it](https://github.com/dwaite/wintersmith-markdown-it)

Renders markdown content using [Markdown-it](https://github.com/markdown-it/markdown-it) instead of [marked](https://github.com/chjj/marked).


### [wintersmith-component](https://github.com/lvivier/wintersmith-component)

[Component](https://github.com/component/component) plugin for building better web applications with wintersmith.


### [wintersmith-coffee](https://github.com/mnmly/wintersmith-coffee)

[CoffeeScript](http://coffeescript.org/) plugin that renders `.coffee` to `.js`

### [wintersmith-esnext](https://github.com/Aintaer/wintersmith-esnext)

[ES6](https://github.com/square/esnext) plugin that transpiles ES6 Javascrript to ES5 Javascript. Includes the ES6 module transpiler from [square/es6-modules-transpiler](https://github.com/square/es6-module-transpiler)

### [wintersmith-less](https://github.com/jnordberg/wintersmith-less)

[LESS](http://lesscss.org/) plugin that renders `.less` to `.css`

### [wintersmith-autoprefixer-less](https://github.com/altano/wintersmith-autoprefixer-less)

[LESS](http://lesscss.org/) plugin that renders `.less` to `.css` AND uses [Autoprefixer](https://github.com/postcss/autoprefixer) to add vendor prefixes to the resulting css.

### [wintersmith-sassify](https://github.com/btippett/wintersmith-sassify)
The Wintersmith Sassify plugin is the most configurable [Node Sass](https://github.com/sass/node-sass) plugin available for Wintersmith. There are a number of Sass compilation plugins that have been developed throughout the years but Wintersmith Sassify is the first to fully support all configuration options available in Node Sass 3.

### [wintersmith-node-sass](https://github.com/semfact/wintersmith-node-sass)

Compiles [sass](http://sass-lang.com) files using [node-sass](https://github.com/andrew/node-sass) and optionally minifies them using [clean-css](https://github.com/GoalSmashers/clean-css).

### [wintersmith-libsass](https://github.com/rafinskipg/wintersmith-libsass)

Updated version of wintersmith-node-sass, with latests version of node-sass and clean-css, actively mantained.

Compiles [sass](http://sass-lang.com) files using [node-sass](https://github.com/andrew/node-sass) and optionally minifies them using [clean-css](https://github.com/GoalSmashers/clean-css)

### [wintersmith-node-sass-indented](https://github.com/propercursive/wintersmith-node-sass-indented)

Compiles (indention-based) sass or scss to css. Based on combining approaches of the existing wintersmith-sass and wintersmith-node-sass plugins.


### [wintersmith-sass](https://github.com/imothee/wintersmith-sass)

[Sass](http://sass-lang.com/) plugin that renders `.scss` to `.css` using the sass ruby gem.


### [wintersmith-showdown](https://github.com/lhagan/wintersmith-showdown)

Renders markdown content using [a modified version of Showdown](https://github.com/lhagan/showdown) instead of [marked](https://github.com/chjj/marked). Pure JS and has 'extra' features similar to the Pandoc plugin.


### [wintersmith-stylus](https://github.com/jnwng/wintersmith-stylus)

[Stylus](https://github.com/learnboost/stylus) plugin that renders `.styl` files to `.css`


### [wintersmith-csv](https://github.com/alnorth29/wintersmith-csv)

Parses `.csv` files and adds the data in them to the content tree.


### [wintersmith-yaml](https://github.com/tlvince/wintersmith-yaml)

Parses `.yaml` files and adds the data in them to the content tree.


### [wintersmith-uglifyjs](https://github.com/magicmonty/wintersmith-uglifyjs)

Combines and compresses all configured `.js` files into a single file.


### [wintersmith-redirect](https://github.com/jnordberg/wintersmith-redirect)

Plugin that provides url redirections where headers cannot be modified.

### [wintersmith-robots](https://github.com/mitchchn/wintersmith-robots)

Plugin that generates a 'robots.txt' file for search engines and indexers.

### [wintersmith-jsbundler](https://github.com/jnordberg/wintersmith-jsbundler)

Plugin that follows require calls in javascript and coffeescript files and bundles them.

Uses [commonjs-everywhere](https://github.com/michaelficarra/commonjs-everywhere) and [escodegen](https://github.com/Constellation/escodegen).

### [wintersmith-tag](https://github.com/weiribao/wintersmith-tag)

Plugin that allows you to add tags to articles and list articles by tag. ([source](https://github.com/weiribao/weiribao.github.io))

### [wintersmith-nunjucks-content](https://github.com/mattly/wintersmith-nunjucks-content)

Content plugin that lets you use nunjucks templates for your body content.

### [wintersmith-feed](https://github.com/valantonini/wintersmith-feed)

Plugin to generate feed.xml for rss.
 
### [wintersmith-paginator](https://github.com/valantonini/wintersmith-paginator)

A JS implementation of paginator.coffee with additional pageCount variable
  
### [wintersmith-search](https://github.com/valantonini/wintersmith-search)

Plugin to generate a search.json to be used with [Simple-Jekyll-Search](https://github.com/christian-fei/Simple-Jekyll-Search)


## Template Plugins

### [wintersmith-nunjucks](https://github.com/jbuck/wintersmith-nunjucks)

Adds support for [nunjucks](http://nunjucks.jlongster.com/)

### [wintersmith-swig](https://github.com/jnordberg/wintersmith-swig)

Adds support for [Swig](https://github.com/paularmstrong/swig) templates

### [wintersmith-ejs](https://github.com/stephenallred/wintersmith-ejs)

Adds support for [ejs](https://github.com/visionmedia/ejs) templates

### [wintersmith-haml](https://github.com/sigil66/wintersmith-haml)

Adds support for [haml](https://github.com/creationix/haml-js) templates

### [wintersmith-hogan](https://github.com/sfrdmn/wintersmith-hogan)

Adds support for [Hogan.js](https://github.com/twitter/hogan.js) templates

### [wintersmith-poptags](https://github.com/8legd/wintersmith-poptags)

Adds support for [poptags](https://github.com/webpop/poptags) templates

### [wintersmith-xmlb](https://github.com/stantont/wintersmith-xmlb)

Adds support for [xmlb](https://github.com/jaredhanson/xmlb) templates

### [wintersmith-siml](https://github.com/wooorm/wintersmith-siml)

Adds support for [siml](https://github.com/padolsey/SIML) templates

### [wintersmith-handlebars](https://github.com/tnguyen14/wintersmith-handlebars)

Adds support for [handlebars](https://github.com/wycats/handlebars.js/) templates

### [wintersmith-liquid](https://bitbucket.org/xorcode/wintersmith-liquid)

Adds support for [liquid](https://github.com/Shopify/liquid) templates

### [wintersmith-tally](https://github.com/raphm/wintersmith-tally)

Adds support for [Tally](https://github.com/aral/tally) templates

## 1.0 plugins

Plugins not compatible with Wintersmith 2.x. Go bug the authors about it ;) ([Plugin migration guide](https://github.com/jnordberg/wintersmith/wiki/2.0-plugin-migration))

### [wintersmith-snockets](https://github.com/RayViljoen/wintersmith-snockets)
[Snockets](https://github.com/TrevorBurnham/snockets) concatenation and minification plugin for both `.coffee` & `.js` files.

### [wintersmith-kelvin](https://github.com/christophercliff/wintersmith-kelvin)
A production-ready asset management plugin.

### [wintersmith-perian](https://github.com/DAddYE/wintersmith-perian)
All in one: Browserify, Stylus, Coffee with UglifyJS and CleanCSS

### [wintersmith-sibilant](https://github.com/joefiorini/wintersmith-sibilant)
[Sibilant.js](http://sibilantjs.info/) plugin that renders `.sibilant` to `.js`. Get some Lisp in your Javascript!

### [wintersmith-clean-css](https://github.com/bcowdery/wintersmith-clean-css)
Minifies `.css` files using [Clean-CSS](https://github.com/GoalSmashers/clean-css), ignoring already minified files (ending in `.min.css`).

### Tools

### [wp-to-wintersmith](https://github.com/davidbanham/wp-to-wintersmith)
Will take a Wordpress dump file and make a fair fist of converting it to a Wintersmith blog.

### [run-wintersmith](https://github.com/vanjacosic/run-wintersmith)
Small Node module for controlling Wintersmith actions. Allows you to use Wintersmith with your task runner e.g. [gulp](https://github.com/gulpjs/gulp) or [Grunt](https://github.com/gruntjs/grunt).