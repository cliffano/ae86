<!-- BEGIN:AVATAR -->
![Avatar](avatar.jpg)
<!-- END:AVATAR -->

<!-- BEGIN:BADGES -->
[![Build Status](https://github.com/cliffano/ae86/workflows/CI/badge.svg)](https://github.com/cliffano/ae86/actions?query=workflow%3ACI)
[![Code Scanning Status](https://github.com/cliffano/ae86/workflows/CodeQL/badge.svg)](https://github.com/cliffano/ae86/actions?query=workflow%3ACodeQL)
[![Coverage Status](https://coveralls.io/repos/github/cliffano/ae86/badge.svg?branch=main)](https://coveralls.io/r/cliffano/ae86?branch=main)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/cliffano/ae86/badge)](https://scorecard.dev/viewer/?uri=github.com/cliffano/ae86)
[![Published Version](https://img.shields.io/npm/v/ae86.svg)](https://www.npmjs.com/package/ae86)
[![Dependencies Status](https://img.shields.io/badge/dependencies-npmgraph-blue)](https://npmgraph.js.org/?q=ae86#color=outdated)
[![Security Status](https://snyk.io/test/github/cliffano/ae86/badge.svg)](https://snyk.io/test/github/cliffano/ae86)
<!-- END:BADGES -->

# AE86

AE86 is an old school static website generator written in Node.js .

You can create a static website by specifying simple templates, along with custom variables and template functions. All you need to know is standard HTML, JavaScript, CSS, and a bit of simple Jazz templating, nothing fancy.

## Installation

```shell
npm install -g ae86
```

## Usage

Create example AE86 project:

```shell
ae86 init
```

An AE86 project has the following structure:

* partials/ - directory containing partial templates
* layouts/ - directory containing layout templates
* pages/ - directory containing page templates
* params.js - file containing custom variables and template functions

Generate website (written to out/ directory):

```shell
ae86 gen
```

Watch for changes and automatically regenerate website:

```shell
ae86 watch
```

Or, for AE86 historians, use this alias for watch:

```shell
ae86 drift
```

Remove website:

```shell
ae86 clean
```

To use custom directory for the generated website:

```shell
ae86 gen --out-dir public
ae86 watch --out-dir public
ae86 clean --out-dir public
```

## Template & Parameters

AE86 uses [shinetech/jazz](https://github.com/shinetech/jazz) as its template engine, checkout Jazz documentation for further syntax documentation.

### Partials

Partial templates can be used for fragments of the website, e.g. website header, footer, and navigation, which appear on multiple pages. Partial templates can be included in other templates using {include('partial.html')} template function.

### Layouts

Layout templates are applied to each page. By default, all pages use layouts/default.html unless otherwise specified in params.js' sitemap. Page content is rendered in layout using {content} variable.

### Pages

Each page template will be applied a layout, and evaluated into a static HTML page.

### Static

Place all static files (e.g. images, scripts, styles, robots.txt) in static directory. The directory structure of static files will be kept as-is. If there's any conflict with the page templates, the page template will overwrite the static file.

### Custom Variables

Website custom variables and template functions can be specified in exports.params object in params.js file:

```javascript
exports.params = {
  subtitle: 'Small, lightweight, since 1983.',
  team: ['Keiichi Tsuchiya', 'Mitsu Ide', 'Dori-Kin']
}
```

These parameters can then be used in a template file:

```html
<h2>{subtitle}</h2>
<ul>
{foreach person in team}
  <li>{person}</li>
{end}
</ul>
```

You also need to specify the sitemap in params.js file. The key should match the page file names under the pages directory, title and layout can optionally be specified as the value. Layout value must be relative to layouts directory, e.g. layout: brochure.html uses layouts/brochure.html . If layout is not specified, then layouts/default.html will be used.

```javascript
exports.params = {
  sitemap: {
    'index.html': { title: 'Home Page' },
    'products/corolla.html': { title: 'Toyota Corolla', layout: 'brochure.html' },
    'products/sprinter.html': { title: 'Toyota Sprinter', layout: 'brochure.html' },
    'contact.html': { title: 'Contact Us' }
  }
}
```

Note that params.js is a Node.js module, so it can require other modules accordingly.

### Custom Template Functions

Custom template functions can be specified in params.js :

```javascript
exports.params = {
  copyright: function (year, name, cb) {
    cb('Copyright &copy; ' + year + ' ' + name + '. Some Rights Reserved.');
  }
}
```

Note that a custom template function must have a callback(result) as the last argument, result will then be rendered on the template.

The custom copyright template function above can then be used in a template file:

```html
<div id="footer">
  {copyright('2011', 'Toyota Motor Corporation')}
<div>
```

### Built-in Variables & Template Functions

AE86 comes with a number of built-in variables and template functions:

* include(file)
* title()
* date(format)
* relative(path)
* __genId

#### include(file)

This template function includes a partial template within another template. The file argument is relative to partials directory. E.g. include('header.html') includes partials/header.html file.

```html
<div id="header">
  {include('header.html')}
</div>
```

A partial template can also be included in another partial template.

#### title()

This template function displays the current page's title as configured in sitemap param in params.js file.

```html
<title>{title()}</title>
```

#### date(format)

This template function displays the current time with a specified format. Check out [felixge/node-dateformat](https://github.com/felixge/node-dateformat) README page for date format examples.

```html
<div class="date">{date('dddd dd/mm/yyyy hh:MM:ssTT')}</div>
```

#### relative(path)

This template function renders a path relative to the location of the page template.

```html
<script type="text/javascript" src="{relative('scripts/global.js')}"></script>
```

Which will be rendered as ../scripts/global.js from templates under the subdirectories of pages directory, but it will be rendered as scripts/global.js from templates right under the pages directory.

Note that each JavaScript and CSS file has a corresponding minified version, i.e. a somescript.js has a corresponding somescript.min.js, somestyle.css has somestyle.min.css .

```html
<strong>__genId</strong>
```

This variable is an ID unique for each website generation (currently a timestamp). It's handy when you want to force the client browser to request a resource that should only be cached once for each version of the generated website, e.g. JavaScript, CSS, or image files.

```html
<script type="text/javascript" src="{relative('scripts/global.js')}?{__genId}"></script>
```

## Upgrade

From 1.x.x to 2.x.x .

Update params.js to use `export` to make the params available:

```javascript
const params = {
  site: {
    name: "AE86",
    url: "https://github.com/cliffano/ae86"
  }
}
export {
  params as params
}
```

## Bob Integration

AE86 support is included in [Bob](http://github.com/cliffano/bob) build tool.

Configure AE86 in `.bob.json` file:

```json
{
  "site": {
    "type": "ae86"
  }
}
```

And generate the web site with `bob site` command.

## Colophon

<!-- BEGIN:DEVELOPERS_GUIDE -->
[Developer's Guide](https://cliffano.github.io/developers-guide-nodejs.html)
<!-- END:DEVELOPERS_GUIDE -->

<!-- BEGIN:BUILD_REPORTS -->
Build reports:

* [Code complexity report](https://cliffano.github.io/ae86/complexity/plato/index.html)
* [Unit tests report](https://cliffano.github.io/ae86/test/mocha.txt)
* [Test coverage report](https://cliffano.github.io/ae86/coverage/c8/index.html)
* [Integration tests report](https://cliffano.github.io/ae86/test-integration/cmdt.txt)
* [API Documentation](https://cliffano.github.io/ae86/doc/jsdoc/index.html)

<!-- END:BUILD_REPORTS -->
