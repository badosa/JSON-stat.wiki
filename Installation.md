> [Wiki](Home) ▸ **Installation**

## Installation

Download the latest version if (json-stat.js) [<https://github.com/badosa/JSON-stat/blob/master/json-stat.js>].

Then include a link in your webpage to your copy of the json-stat.js file:

```html
<script src="/your-js-dir/json-stat.js"></script>
```

You can also (download the full repository with tests)[https://github.com/badosa/JSON-stat/zipball/master].

Warning: when developing locally, your browser may enforce strict permissions for reading files out of the local file system. If you use [JSONstat](wiki/API-Reference#resp-required) method specifying a URI string that points to a local file, you will need first to set up a local web server. Take also into account the JSONstat method limited support of older browsers when using a URI string.