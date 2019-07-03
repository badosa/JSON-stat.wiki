> [Wiki](Home) ▸ **Installation**

JJT can be run on the server as a Node.js module. Type the following command to install:

```
npm install jsonstat
```

Once installed, you can run the test suite:

```
npm test jsonstat
```

JJT can also be run on a browser. Download the latest versions of [json-stat.js](https://github.com/badosa/JSON-stat/blob/master/json-stat.js).

In your webpage, link to your own copy of the json-stat.js file:

```html
<script src="/your-js-dir/json-stat.js"></script>
```

json-stat.js is also available from the [jsDelivr CDN](https://www.jsdelivr.com/):

```html
<script src="https://cdn.jsdelivr.net/npm/jsonstat/json-stat.js"></script>
```

Or use a particular version:

```html
<script src="https://cdn.jsdelivr.net/npm/jsonstat@0.13.4/json-stat.js"></script>
```

JJT works on any browser.

To check the JJT version:

```js
JSONstat.version
```

The JSON-stat Javascript Toolkit (JJT) can be complemented with the [JSON-stat Javascript Utilities Suite](https://www.npmjs.com/package/jsonstat-utils) (JJUS), a high level library built on top of it.

### Notes

#### Module version

The module version has all the functionality of the client version except the connection capabilities (JSONstat() accepts only a JSON-stat response object, not a URI string). Use Node.js&rsquo;s built-in *http* module, or a module with a similar functionality (like *request* or *got*) to retrieve a remote JSON-stat response. See [nodejs.js](https://github.com/badosa/JSON-stat/blob/master/nodejs.js) or our [Tonic + npm code](https://tonicdev.com/badosa/56f2e64d41e89c180010cb17) as an example.

#### Client version

When developing locally, your browser may enforce strict permissions for reading files out of the local file system. If you use [JSONstat()](https://github.com/badosa/JSON-stat/wiki/API-Reference#resp-required) with a URI string that points to a local file, you will need to set up a local web server first. When passing a URI string, take also into account that JSONstat() has limited old browsers support. Whenever you can, use an object instead.
