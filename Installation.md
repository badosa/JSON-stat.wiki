> [Wiki](Home) ▸ **Installation**

Download the latest version of [json-stat.js](<https://github.com/badosa/JSON-stat/blob/master/json-stat.js>).

Then include a link in your webpage to your copy of the json-stat.js file:

```html
<script src="/your-js-dir/json-stat.js"></script>
```

The JSON-stat Javascript Toolkit (JJT) can be complemented with the [JSON-stat Javascript Utilities Suite (JJUS)](https://github.com/badosa/JSON-stat/tree/master/utils), a high level library built on top of it. If you need the functionality provided by the JJUS, download the latest version of [json-stat.utils.js](https://github.com/badosa/JSON-stat/blob/master/utils/json-stat.utils.js).

Then include links in your webpage to your copies of the json-stat.js and json-stat.utils.js files:

```html
<script src="/your-js-dir/json-stat.js"></script>
<script src="/your-js-dir/json-stat.utils.js"></script>
```

You can also [download the full repository with tests](https://github.com/badosa/JSON-stat/zipball/master).

**Warning:** When developing locally, your browser may enforce strict permissions for reading files out of the local file system. If you use [JSONstat](wiki/API-Reference#resp-required) with a URI string that points to a local file, you will need to set up a local web server first. When passing a URI string, take also into account that JSONstat has limited old browsers support. Whenever you can, use an object instead.

The JJT can also be run on the server as a **[Node.js](http://nodejs.org/) module**. Type the following command to install:

```
npm install jsonstat
```

Once installed, you can run the test suite:

```
npm test jsonstat
```

This module has all the functionality of the client version except the connection capabilities (JSONstat accepts only a JSON-stat response object, not a URI string). Use Node.js&rsquo;s built-in *http* module, or a module with a similar functionality (like *got*) to retrieve a remote JSON-stat response. See [nodejs.js](https://github.com/badosa/JSON-stat/blob/master/nodejs.js) or our [Tonic + npm code](https://tonicdev.com/badosa/56f2e64d41e89c180010cb17) as an example.
