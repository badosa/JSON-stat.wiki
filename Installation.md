> [Wiki](Home) ▸ **Installation**

## Installation

Download the latest version if [json-stat.js](<https://github.com/badosa/JSON-stat/blob/master/json-stat.js>).

Then include a link in your webpage to your copy of the json-stat.js file:

```html
<script src="/your-js-dir/json-stat.js"></script>
```

You can also [download the full repository with tests](https://github.com/badosa/JSON-stat/zipball/master).

**Warning:**

When developing locally, your browser may enforce strict permissions for reading files out of the local file system. If you use the [JSONstat](wiki/API-Reference#resp-required) method specifying a URI string that points to a local file, you will need to set up a local web server first. Take also into account the older browsers&rsquo; limited support of the JSONstat method when passing a URI string (use an object instead).