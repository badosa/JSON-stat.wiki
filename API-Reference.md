> [Wiki](Home) ▸ **API Reference**

## Reading

### JSONstat()
<div><strong>Parent</strong>: none</div>
<div><strong>Description</strong>: <code>object JSONstat ( <i>object</i> or <i>string</i> json [, <i>function</i> callback] )</code></div>
<div><strong>Public properties</strong>: version, length, id</div>

***

#### Parameters
##### json (required)
It can be an object in the JSON-stat format or a string representing a URI.

When a URI is specified, JSONstat() will try to connect to it to retrieve an object in the JSON-stat format. The JSON-stat connection capabilities are limited to modern browsers: if you need to support very old browsers, use an object in the JSON-stat format instead of a URI string.

When the URI is absolute, JSONstat() will attempt a cross-domain http request. This requires CORS support on the provider's server. To avoid possible connection issues in older browsers, use a relative URI whenever possible.

If no **callback** is specified, the connection will be synchronous.

##### callback

When a callback function is specified, the connection will be asynchronous. The callback will be executed after the connection has successfully finished and the resulting object of class jsonstat will be assign to the *this* keyword.

<pre>
JSONstat( "http://json-stat.org/samples/oecd-canada.json" , 
   function() { 
      console.log( this.length );
   }
)
</pre>

#### Returned Value

It returns an object of class jsonstat. When a *callback* is specified, the object returned by JSON-stat() will be empty (the actual object is only accessible inside the callback function, in the *this* keyword).

## Traversing

### Dataset()
*Description*: object J.Dataset(
*Parent*: JSONstat()
*Parameters*: json, callback
#### Returned Values

### Dimension()

### Category()

### Data()

## Transforming

### toTable()