# OUTDATED: This page needs to be updated and does not reflect the current state of Waterbear.

***

> [Wiki](Home) ▸ [[API Reference]] ▸ **Util**

Simple utility methods and helpers. Some jQuery-ish replacements.

***

<a name="area" href="Util#wiki-area">#</a>
wb.__area__(*elem*)

Returns the area of an element.

* *elem*: The element which area will be calculated.

===

<a name="closest" href="Util#wiki-closest">#</a>
wb.__closest__(*elem*, *selector*)

Finds the nearest parent, or self, which matches selector.

* *elem*: The parent element.
* *selector*: A selector for filtering out elements with specific patterns.

===

<a name="containedBy" href="Util#wiki-containedBy">#</a>
wb.__containedBy__(*target*, *container*)

Returns true if the rect of target is at least 90% contained by the rect of container.

* *target*: The target element.
* *container*: The container element.

===

<a name="dist" href="Util#wiki-dist">#</a>
wb.__dist__(*x1*, *y1*, *x2*, *y2*)

Returns the distance between two points using Pythagorean theorem.

* *x1*: X coordinate of the first point.
* *y1*: Y coordinate of the first point.
* *x2*: X coordinate of the second point.
* *y2*: Y coordinate of the second point.

===

<a name="elem" href="Util#wiki-elem">#</a>
wb.__elem__(*name*, *attributes*, *children*)

Utility for dynamically creating DOM elements and structures.

* *name*: The tag name.
* *attributes*: An array of attributes in the element.
* *children*: The children elements.

===

<a name="find" href="Util#wiki-find">#</a>
wb.__find__(*elem*, *selector*)

Returns the first descendant that matches selector.

* *elem*: The parent element.
* *selector*: A selector for filtering out elements with specific patterns.

===

<a name="findAll" href="Util#wiki-findAll">#</a>
wb.__findAll__(*elem*, *selector*)

Returns a (true) array of all descendants that match selector.

* *elem*: The parent element.
* *selector*: A selector for filtering out elements with specific patterns.

===

<a name="findChild" href="Util#wiki-findChild">#</a>
wb.__findChild__(*elem*, *selector*)

Finds the first child which matches selector.

* *elem*: The parent element.
* *selector*: A selector for filtering out elements with specific patterns.

===

<a name="findChildren" href="Util#wiki-findChildren">#</a>
wb.__findChildren__(*elem*, *selector*)

Finds all direct children which match selector as an array.

* *elem*: The parent element.
* *selector*: A selector for filtering out elements with specific patterns.

===

<a name="hide" href="Util#wiki-hide">#</a>
wb.__hide__()

Hides an element.

===

<a name="indexOf" href="Util#wiki-indexOf">#</a>
wb.__indexOf__(*elem*)

Returns the index of this element in a list of its parents children.

* *elem*: The element in the list.

===

<a name="makeArray" href="Util#wiki-makeArray">#</a>
wb.__makeArray__(*arrayLike*)

Turns an array-like into a true array.

* *arrayLike*: The array-like to be converted to a true array.

===

<a name="matches" href="Util#wiki-matches">#</a>
wb.__matches__(*elem*, *selector*)

Returns true if the element matches selector.

* *elem*: The element to be checked.
* *selector*: The selector to be compared with element.

===

<a name="overlap" href="Util#wiki-overlap">#</a>
wb.__overlap__(*elem1*, *elem2*)

Returns the area of overlap between two elements.

* *elem1*: The first element.
* *elem2*: The second element.

===

<a name="overlapRect" href="Util#wiki-overlapRect">#</a>
wb.__overlapRect__(*r1*, *r2*)

Returns the area of overlap between two rects.

* *r1*: The first rectangle.
* *r2*: The second rectangle.

===

<a name="reposition" href="Util#wiki-reposition">#</a>
wb.__reposition__(*elem*, *pos*)

Moves an absolutely positioned element.

* *elem*: The element to be moved.
* *pos*: The new position for the element.

===

<a name="show" href="Util#wiki-show">#</a>
wb.__show__()

Shows a hidden element.

===

<a name="rect" href="Util#wiki-rect">#</a>
wb.__rect__(*elem*)

Utility for calling `elem.getBoundingClientRect()`.

* *elem*: The element for calling `getBoundingClientRect`.

===

<a name="resize" href="Util#wiki-resize">#</a>
wb.__resize__(*elem*)

Resizes a text input based on the length of its content.

* *elem*: The text input element to be resized.
