> [Wiki](Home) ▸ [[API Reference]] ▸ **Util**

Simple utility methods and helpers. Some jQuery-ish replacements.

***

<a name="area" href="Util#wiki-area">#</a>
wb.__area__(*elem*)

Returns the area of an element.

* *elem*: 

===

<a name="closest" href="Util#wiki-closest">#</a>
wb.__closest__(*elem*, *selector*)

Find nearest parent, or self, which matches selector, because this is one thing I really missed from jQuery.

* *elem*: 
* *selector*: 

===

<a name="containedBy" href="Util#wiki-containedBy">#</a>
wb.__containedBy__(*target*, *container*)

Returns whether the rect of target is at least 90% contained by the rect of container.

* *target*: 
* *container*: 

===

<a name="dist" href="Util#wiki-dist">#</a>
wb.__dist__(*x1*, *y1*, *x2*, *y2*)

Distance between two points using Pythagorean theorem.

* *x1*: 
* *y1*: 
* *x2*: 
* *y2*: 

===

<a name="elem" href="Util#wiki-elem">#</a>
wb.__elem__(*name*, *attributes*, *children*)

Utility for dynamically creating DOM elements and structures.

* *name*: 
* *attributes*: 
* *children*: 

===

<a name="find" href="Util#wiki-find">#</a>
wb.__find__(*elem*, *selector*)

Return the first decendant that matches selector.

* *elem*: 
* *selector*: 

===

<a name="findAll" href="Util#wiki-findAll">#</a>
wb.__findAll__(*elem*, *selector*)

Returns a (true) array of all decendants that match selector.

* *elem*: 
* *selector*: 

===

<a name="findChild" href="Util#wiki-findChild">#</a>
wb.__findChild__(*elem*, *selector*)

Find the first child which matches selector.

* *elem*: 
* *selector*: 

===

<a name="findChildren" href="Util#wiki-findChildren">#</a>
wb.__findChildren__(*elem*, *selector*)

Find direct children which match selector as an array.

* *elem*: 
* *selector*: 

===

<a name="hide" href="Util#wiki-hide">#</a>
wb.__hide__()

Hides an element.

===

<a name="indexOf" href="Util#wiki-indexOf">#</a>
wb.__indexOf__(*elem*)

What is the index of this element in a list of its parents children?

* *elem*: 

===

<a name="jsonp" href="Util#wiki-jsonp">#</a>
wb.__jsonp__(*url*, *callback*)

Minimal support for jsonp, should probably be replaced by a better library ## Note: global variable wb is initialized in the HTML before any javascript files are loaded (in template/template.html)

* *url*: 
* *callback*: 

===

<a name="makeArray" href="Util#wiki-makeArray">#</a>
wb.__makeArray__(*arrayLike*)

Turns an array-like into a true array.

* *arrayLike*: 

===

<a name="matches" href="Util#wiki-matches">#</a>
wb.__matches__(*elem*, *selector*)

Does elem match selector?

* *elem*: 
* *selector*: 

===

<a name="overlap" href="Util#wiki-overlap">#</a>
wb.__overlap__(*elem1*, *elem2*)

Returns the area of overlap between two elements.

* *elem1*: 
* *elem2*: 

===

<a name="overlapRect" href="Util#wiki-overlapRect">#</a>
wb.__overlapRect__(*r1*, *r2*)

The area of overlap between two rects.

* *r1*: 
* *r2*: 

===

<a name="reposition" href="Util#wiki-reposition">#</a>
wb.__reposition__(*elem*, *pos*)

Moves an absolutely positioned element.

* *elem*: 
* *pos*: 

===

<a name="show" href="Util#wiki-show">#</a>
wb.__show__()

Shows a hidden element.

===

<a name="rect" href="Util#wiki-rect">#</a>
wb.__rect__(*elem*)

Utility for calling `elem.getBoundingClientRect()`.

* *elem*: 

===

<a name="resize" href="Util#wiki-resize">#</a>
wb.__resize__(*elem*)

Resizes a text input based on the length of its content.

* *elem*: 
