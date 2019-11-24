> [Wiki](Home) ▸ **Installation**

<blockquote>This is the documentation of JSON-stat Javascript Toolkit version 0. Version 1 has slightly different features and installation procedures that are documented <a href="https://github.com/jsonstat/toolkit/blob/master/docs/INSTALL.md">elsewhere</a>.</blockquote>

JJT can be run on a server as a Node.js module. Type the following command to install:

```
npm install jsonstat
```

JJT can also be run on a browser as a library and as an ECMAScript module. 

To include the JJT library in your webpage, download the latest version of [json-stat.js](https://github.com/badosa/JSON-stat/blob/master/json-stat.js) and link to your own copy of the file:

```html
<script src="/your-js-dir/json-stat.js"></script>
```

json-stat.js is also available from several CDNs ([jsDelivr](https://www.jsdelivr.com/), [unpkg](https://unpkg.com)):

```html
<script src="https://cdn.jsdelivr.net/npm/jsonstat"></script>
```

```html
<script src="https://unpkg.com/jsonstat"></script>
```

Or using a particular version in production:

```html
<script src="https://cdn.jsdelivr.net/npm/jsonstat@0.13.13"></script>
```

```html
<script src="https://unpkg.com/jsonstat@0.13.13"></script>
```

The JJT library works on any browser.

To import the JJT ECMAScript module in your webpage, download the latest version of [export.mjs](https://github.com/badosa/JSON-stat/blob/master/export.mjs) and link to your own copy of the file:

```html
<script type="module">
  import { JSONstat } from "/your-js-dir/export.mjs";
  //Or if for some reason you need to check the JJT version:
  //import { JSONstat, version as JSONstatVersion} from "/your-js-dir/export.mjs";
</script>
```

export.mjs is also available from several CDNs ([jsDelivr](https://www.jsdelivr.com/), [unpkg](https://unpkg.com)):

```html
<script type="module">
  import { JSONstat } from "https://cdn.jsdelivr.net/npm/jsonstat/export.mjs";
</script>
```

```html
<script type="module">
  import { JSONstat } from "https://unpkg.com/jsonstat/export.mjs";
</script>
```

Or using a particular version in production:

```html
<script type="module">
  import { JSONstat } from "https://cdn.jsdelivr.net/npm/jsonstat@0.13.13/export.mjs";
</script>
```

```html
<script type="module">
  import { JSONstat } from "https://unpkg.com/jsonstat@0.13.13/export.mjs";
</script>
```

The JJT ECMAScript module works on any browser that support ECMAScript modules.

The JSON-stat Javascript Toolkit (JJT) can be complemented with the [JSON-stat Javascript Utilities Suite](https://www.npmjs.com/package/jsonstat-utils) (JJUS), a high level library built on top of it.

### Notes

#### Module versions

The module versions (CommonJS and ECMAScript) have all the functionality of the library version except the connection capabilities (JSONstat() accepts only a JSON-stat response object, not a URI string). Use Node.js&rsquo;s built-in *http* module, or a module with a similar functionality (like *request* or *got*) to retrieve a remote JSON-stat response. See [nodejs.js](https://github.com/badosa/JSON-stat/blob/master/nodejs.js) or our [Tonic + npm code](https://tonicdev.com/badosa/56f2e64d41e89c180010cb17) as an example.

#### Library version

When developing locally, your browser may enforce strict permissions for reading files out of the local file system. If you use [JSONstat()](https://github.com/badosa/JSON-stat/wiki/API-Reference#resp-required) with a URI string that points to a local file, you will need to set up a local web server first. When passing a URI string, take also into account that JSONstat() has limited old browsers support. Whenever you can, use an object instead.
