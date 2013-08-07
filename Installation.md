> [Wiki](Home) ▸ **Installation**

Download the latest version of [json-stat.js](<https://github.com/badosa/JSON-stat/blob/master/json-stat.js>).

Then include a link in your webpage to your copy of the json-stat.js file:

```html
<script src="/your-js-dir/json-stat.js"></script>
```

You can also [download the full repository with tests](https://github.com/badosa/JSON-stat/zipball/master).

**Warning:** When developing locally, your browser may enforce strict permissions for reading files out of the local file system. If you use [JSONstat](wiki/API-Reference#resp-required) with a URI string that points to a local file, you will need to set up a local web server first. When passing a URI string, take also into account that JSONstat has limited old browsers support. Whenever you can, use an object instead.

The JSON-stat Javascript Toolkit can also be run on the server as a **[Node.js](http://nodejs.org/) module**. Type the following command to install:

```
npm install jsonstat
```

Once installed, you can run the test suite:

```
npm test jsonstat
```

This module has all the functionality of the client version except the connection capabilities (JSONstat accepts only a JSON-stat response object, not a URI string). Use Node.js&rsquo;s

```
require("http")
```

to retrieve a remote JSON-stat response. See [nodejs.js](https://github.com/badosa/JSON-stat/blob/master/nodejs.js) as an example.