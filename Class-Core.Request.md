One of the necessities nowadays is to connect with external API services or retrieve external information. Normally CURL is the most extended library but it has many challenges with Google APPENGINE. Visit [/appengine/docs/php/issue-requests](https://cloud.google.com/appengine/docs/php/issue-requests) for further information.

The solution in CloudFramework-io is `$this->core->request` object and it solves many of your necessities for GET, POST, PUT, DELETE calls..

Then you will use `->get`, `->post` etc.. methods but also `->get_json_decode`, `->post_json_decode` etc.. can be used if you want a transformed result into an array.

## Common vars
* `$data` is an array [$key1=>$value1, $key2=>$value2] to send in the call as data
* `$extra_headers` is an array [$key1=>$value1, $key2=>$value2] to send in the call as extra headers
* `$send_in_json` is a boolean (false by default) to send the info in RAW JSON transformed code.

## GET
* `(string) $this->core->request->get($rute, $data = null, $extra_headers = null, $send_in_json = false);`
* `(array) $this->core->request->get_json_decode($rute, $data = null, $extra_headers = null, $send_in_json = false);`

## POST
* `(string) $this->core->request->post($rute, $data = null, $extra_headers = null, $send_in_json = false);`
* `(array) $this->core->request->post_json_decode($rute, $data = null, $extra_headers = null, $send_in_json = false);`

## PUT
* `(string) $this->core->request->put($rute, $data = null, $extra_headers = null, $send_in_json = false);`
* `(array) $this->core->request->put_json_decode($rute, $data = null, $extra_headers = null, $send_in_json = false);`

## DELETE
* `(string) $this->core->request->delete($rute, $extra_headers = null);`
Delete method does not allow to send data.

## Error control
After a call you can as control de error:
```
if($this->core->request->error) {
    return($this->core->request->errorMsg);
}
```

## Access Response Headers
Some times you need to access the responded headers.
* (Array) $this->core->request->responseHeaders
* (String|null) $this->core->request->getResponseHeader('header to search');