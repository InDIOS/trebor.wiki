## Introduction

### Overview

[TreborJS](https://npmjs.org/package/trebor) is a [NodeJS](http://nodejs.org) module to compile `component declarated files` into `stand-alone web component` javascript files to be used
in the browser. The format of a [component declaration file](https://github.com/InDIOS/trebor/wiki/Component-declaration) is specified be the module and described 
in the it's [documentation](https://github.com/InDIOS/trebor/wiki).

### Why?

In this days front-end frameworks are very populars comming to be an important part of a web application. Almost all of then have a runtime library that is part of the application, [Vue](https://github.com/vuejs/vue), [React](https://github.com/facebook/react), [Angular](https://github.com/angular/angular), but what if we can do a component that no need a runtime lib? 
what if can create all components without useless code and can run it self?. That is what `TreborJS` do, a module that compile an structured html file in a javascript file with just the code you need and nothing more.

### Installation

The recommended installation method is through npm who pairs nicely with Webpack or Rollup

```bash
~$ npm i trebor
```

### Usage with bundlers

`TreborJS` have a loader for `webpack` that it is integrated with the module, all you need to do is just import the loader from the local installation like this:

```js
// webpack.config.js
{
  // other configurations...
  resolveLoader: {
    alias: {
      'trebor-loader': resolve(__dirname, 'node_modules/trebor/loader.js')
    }
  },
}
```
Also it have a plugin for `rollup` that it is integrated with the module too, all you need to do is just import the plugin from the local installation like this:

```js
// commonjs
const trebor = require('trebor/plugin');
// or
// es2015 and beyond
import trebor from 'trebor/plugin';
```

Or it can be used as a `CLI` to compile stand-alone components

```bash
~$ npm i trebor -g
```

### Options

#### Loader and Plugin

* `comments`: <`boolean`> Whether or not put comments in generated code.
* `include`: <`string`> Pattern for files to include. **Rollup plugin only**.
* `exclude`: <`string`> Pattern for files to exclude. **Rollup plugin only**.

#### CLI
Type `-help` in the console to look the cli options
```bash
~$ trebor -help
```

Now you can go to the next section for learn how to work with this compiler and do awesome things. 
