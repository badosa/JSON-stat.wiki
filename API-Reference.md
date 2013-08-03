> [Wiki](Home) ▸ **API Reference**

## Reading

### JSONstat()
<div><strong>Parent</strong>: none</div>
<div><strong>Description</strong>: <code><i>object</i> JSONstat ( <i>object</i> or <i>string</i> json [, <i>function</i> callback] )</code></div>
<div><strong>Public properties</strong>: version, length, id</div>

***

#### Parameters
##### json (required)
It can be an object in the JSON-stat format or a string representing a URI.

When a URI is specified, JSONstat() will try to connect to it to retrieve an object in the JSON-stat format. The JSON-stat connection capabilities are limited to modern browsers: if you need to support very old browsers, use an object in the JSON-stat format instead of a URI string.

When the URI is absolute, JSONstat() will attempt a cross-domain http request. This requires CORS support on the provider's server. To avoid possible connection issues in older browsers, use a relative URI whenever possible.

If no **callback** is specified, the connection will be synchronous.

##### callback

When a callback function is specified, the connection will be asynchronous. The callback will be executed after the connection has successfully finished and the resulting object of class *jsonstat* will be assign to the *this* keyword.

<pre>
JSONstat( "http://json-stat.org/samples/oecd-canada.json" , 
   function() { 
      console.log( this.length );
   }
)
</pre>

#### Returned Value

It returns an object of class *jsonstat*. When a **callback** is specified, the object returned by JSON-stat() will be empty (the actual object is only accessible inside the callback function, in the *this* keyword).

##### Public properties

###### version

Version of the JSON-stat Javascript Toolkit. String.

###### length

Number of datasets. Integer.

You should always check for length>0 before continue processing the response.

###### id

Datasets IDs. Array of strings.

## Traversing

### Dataset()
<div><strong>Parent</strong>: JSONstat()</div>
<div><strong>Description</strong>: <code><i>object</i> or <i>array</i> Dataset ( [<i>integer</i> or <i>string</i> dsid] )</code></div>
<div><strong>Public properties</strong>: label, n, value, updated, source, length, id</div>

***

#### Parameters
##### dsid
It can be a positive integer (access by index in the JSONstat().id array) or a string (access by ID). If no **dsid** is specified, it will return information for every dataset.

#### Returned Value

When a valid **dsid** is specified, it returns an object of class *jsonstat*. If a not valid **dsid** is specified, a null is returned.

If **dsid** is not specified, it will return an array of objects of class *jsonstat*: one for each dataset. 

##### Public properties

###### label

Dataset label. String.

###### n

Number of values in the dataset. Integer.

It is the number of cells in the cube, even if they are empty (missing values).

###### value

Values included in the dataset. Array or object.

**Important**: Currently, this property returns the JSON-stat format "value" property without any normalization. According to the [JSON-stat format documentation](http://json-stat.org/format/#value), it can be an array or an object (sparse cube). If you need a normalized form, use .Data().

###### updated

It is the update date of the dataset. String representing a date in an ISO 8601 format recognized by the Javascript Date.parse method.

###### source

Dataset source. String.

###### length

Number of dimensions of the dataset. Integer.

###### id

IDs of the dimensions in the dataset. Array.

### Dimension()

### Category()

### Data()

## Transforming

### toTable()