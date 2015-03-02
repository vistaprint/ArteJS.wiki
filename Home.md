ArteJS is a client Rich Text Editor that was designed to create and render consistent markup across browsers in a performant way.  ArteJS is designed to be extensible while maintaining as minimal of a footprint as possible.

Authors: See [Authors.txt](https://github.com/vistaprint/ArteJS/blob/master/AUTHORS.txt)

License: Apache 2

## Usage, Demos, Docs

ArteJS [Examples](http://vistaprint.github.io/ArteJS/#Examples) / [Detailed Documentation](http://vistaprint.github.io/ArteJS/)

### Basic Usage

To use ArteJS in your project, you’ll need to load the following files:

jQuery 1.7.3 up to 1.9.1 (1.10+ support is currently in-progress) and either `dist/arte.js` (for development) or the minified version `dist/arte.min.js` (for production):

```html
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.9.1/jquery.min.js"></script>
<script src="dist/arte.min.js"></script>
```

Then, invoke the script as follows:

```js
jQuery(function($) {
    var arte = $('#my-editor').Arte();
});
```

## Issues

If you find a bug in ArteJS, please add it to the [issue tracker](https://github.com/vistaprint/ArteJS/issues).

## Browser Support

TK

## Contributing

For detailed information on contributing to ArteJS, check out our [CONTRIBUTING.md](https://github.com/vistaprint/ArteJS/blob/master/CONTRIBUTING.md)

### Quickstart Guide

First, ensure that you have the latest [Node.js](http://nodejs.org/) and [npm](http://npmjs.org/) installed.

Test that Grunt's CLI is installed by running `grunt --version`.  If the command isn't found, run `npm install -g grunt-cli`.  For more information about installing Grunt, see the [getting started guide](http://gruntjs.com/getting-started).

1. Fork and clone the repo.
1. Run `npm install` to install all dependencies (including Grunt).
1. Run `grunt` to build the project.