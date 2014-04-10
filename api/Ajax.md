> [Wiki](Home) ▸ [[API Reference]] ▸ **Ajax**

<a name="get" href="Ajax#wiki-get">#</a>
ajax.__get__(*url*, *func*[, *err*])

Loads data from the server using a HTTP GET request.

* *url*: A string containing the URL to which the request is sent.
* *func*: A callback function that is executed if the request succeeds.
* *err*: A callback function that is executed if the request fails.

===

<a name="gets" href="Ajax#wiki-gets">#</a>
ajax.__gets__(*url*)

Loads data from the server using a HTTP GET request and returns the response text.

* *url*: A string containing the URL to which the request is sent.

===

<a name="post" href="Ajax#wiki-post">#</a>
ajax.__post__(*url*, *func*, *args*[, *err*])

Loads data from the server using a HTTP POST request.

* *url*: A string containing the URL to which the request is sent.
* *func*: A callback function that is executed if the request succeeds.
* *args*: Data to be sent to the server.
* *err*: A callback function that is executed if the request fails.

===

<a name="send" href="Ajax#wiki-send">#</a>
ajax.__send__(*url*, *func*, *method*, *args*[, *err*])

Perform an asynchronous HTTP (Ajax) request.

* *url*: A string containing the URL to which the request is sent.
* *func*: A callback function that is executed if the request succeeds.
* *method*: The type of request to make ("POST" or "GET").
* *args*: Data to be sent to the server.
* *err*: A callback function that is executed if the request fails.

===

<a name="serialize" href="Ajax#wiki-serialize">#</a>
ajax.__serialize__(*f*)

Encodes a set of form elements as a string for submission.

* *f*: The form element to be serialized.

===

<a name="submit" href="Ajax#wiki-submit">#</a>
ajax.__submit__(*url*, *elm*, *frm*)

Serializes a form, loads data from the server using a HTTP POST request, and replaces the content of the element with the data.

* *url*: A string containing the URL to which the request is sent.
* *elm*: An element which will contain the response from the server.
* *frm*: The form element to be serialized.

===

<a name="update" href="Ajax#wiki-update">#</a>
ajax.__update__(*url*, *elm*)

Loads data from the server using a HTTP GET request and replaces the content of the element with the data.

* *url*: A string containing the URL to which the request is sent.
* *elm*: An element which will contain the response from the server.

===

<a name="x" href="Ajax#wiki-x">#</a>
ajax.__x__()

Returns a browser-dependent Ajax object.