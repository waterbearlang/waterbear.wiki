> [Wiki](Home) ▸ [[API Reference]] ▸ **Ajax**

<a name="get" href="Ajax#wiki-get">#</a>
wb.__get__(*url*, *func*, *err*)

Loads data from the server using a HTTP GET request.

* *url*: A string containing the URL to which the request is sent.
* *func*: A callback function that is executed if the request succeeds.
* *err*: A callback function that is executed if the request fails.

===

<a name="gets" href="Ajax#wiki-gets">#</a>
wb.__gets__(*url*)

Loads data from the server using a HTTP GET request and returns the response text.

* *url*: A string containing the URL to which the request is sent.

===

<a name="post" href="Ajax#wiki-post">#</a>
wb.__post__(*url*, *func*, *args*, *err*)

Loads data from the server using a HTTP POST request.

* *url*: A string containing the URL to which the request is sent.
* *func*: A callback function that is executed if the request succeeds.
* *args*: 
* *err*: A callback function that is executed if the request fails.

===

<a name="send" href="Ajax#wiki-send">#</a>
wb.__send__(*url*, *func*, *method*, *args*, *err*)

* *url*: 
* *func*: 
* *method*: 
* *args*: 
* *err*: 

===

<a name="serialize" href="Ajax#wiki-serialize">#</a>
wb.__serialize__(*f*)

Encodes a set of form elements as a string for submission.

* *f*: The form element.

===

<a name="submit" href="Ajax#wiki-submit">#</a>
wb.__submit__(*url*, *elm*, *frm*)

* *url*: 
* *elm*: 
* *frm*: 

===

<a name="update" href="Ajax#wiki-update">#</a>
wb.__update__(*url*, *elm*)

* *url*: 
* *elm*: 

===

<a name="x" href="Ajax#wiki-x">#</a>
wb.__x__()

Returns a browser-dependent Ajax object.