## HTTP

	autc.http(method, url, parameterDictionary, successCallback, errorCallback)

Plugins can use AJAX for web request but this has the limitation of needing the endpoint to have cross-origin enabled for all sites or the Audiotica sandbox.

To make it easier for developers the SDK has `autc.http`, which bypasses the Cross-Origin policy.

* Each request made by `autc.http` uses the user-agent *Audiotica-Plugin-Bot/v1.0*.

  Name        |  Description
------------- | -------------
`method`        |  Supports *GET*, *POST*, *PUT*, *DELETE* and *HEAD*.
`url`           |  The request url.
`parameterDictionary` (optional)  |  A key-value pair that will be parsed as a Form-Encoded string placed in the body or query string (for *GET* requests). ie: `{ q:"something" }`
`successCallback(responseText, headers)` (optional)  |  Called if the response of the request indicates a success code.
`errorCallback(responseText, headers)` (optional)  |  Called if the response of the request indicates an error code. 

## Example

	autc.http("GET", "http://example", null, function(responseText) {
		// response text is the body of the request parsed as a string.
	});

	autc.http("HEAD", "http://example", { q:"maroon 5" }, function(responseText, headers) {
		// The headers object is key-value pair dictionary.
		if (headers["Content-Length"] != 0) {
			// code
		}
	});