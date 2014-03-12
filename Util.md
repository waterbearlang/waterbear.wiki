> [Wiki](Home) ▸ [[API Reference]] ▸ **Util**

<a name="makeArray" href="Util#wiki-makeArray">#</a> wb.<b>makeArray</b>(<i>arrayLike</i>)

Turns an array-like into a true array.

<a name="reposition" href="Util#wiki-reposition">#</a> wb.<b>reposition</b>(<i>elem</i>, <i>pos</i>)

Moves an absolutely positioned element.

<a name="hide" href="Util#wiki-hide">#</a> wb.<b>hide</b>()

<a name="show" href="Util#wiki-show">#</a> wb.<b>show</b>()

<a name="resize" href="Util#wiki-resize">#</a> wb.<b>resize</b>(<i>elem</i>)

Resizes a text input based on the length of its content.

<a name="dist" href="Util#wiki-dist">#</a> wb.<b>dist</b>(<i>x1</i>, <i>y1</i>, <i>x2</i>, <i>y2</i>)

Distance between two points using Pythagorean theorem.

<a name="overlapRect" href="Util#wiki-overlapRect">#</a> wb.<b>overlapRect</b>(<i>r1</i>, <i>r2</i>)

The area of overlap between two rects.

<a name="rect" href="Util#wiki-rect">#</a> wb.<b>rect</b>(<i>elem</i>)

Utility for calling `elem.getBoundingClientRect()`.

<a name="overlap" href="Util#wiki-overlap">#</a> wb.<b>overlap</b>(<i>elem1</i>, <i>elem2</i>)

Returns the area of overlap between two elements.

<a name="area" href="Util#wiki-area">#</a> wb.<b>area</b>(<i>elem</i>)

Returns the area of an element.

<a name="containedBy" href="Util#wiki-containedBy">#</a> wb.<b>containedBy</b>(<i>target</i>, <i>container</i>)

Returns whether the rect of target is at least 90% contained by the rect of container.

<a name="closest" href="Util#wiki-closest">#</a> wb.<b>closest</b>(<i>elem</i>, <i>selector</i>)

Find nearest parent, or self, which matches selector, because this is one thing I really missed from jQuery.

<a name="indexOf" href="Util#wiki-indexOf">#</a> wb.<b>indexOf</b>(<i>elem</i>)

What is the index of this element in a list of its parents children?

<a name="find" href="Util#wiki-find">#</a> wb.<b>find</b>(<i>elem</i>, <i>selector</i>)

Return the first decendant that matches selector.

<a name="findAll" href="Util#wiki-findAll">#</a> wb.<b>findAll</b>(<i>elem</i>, <i>selector</i>)

Returns a (true) array of all decendants that match selector.

<a name="findChildren" href="Util#wiki-findChildren">#</a> wb.<b>findChildren</b>(<i>elem</i>, <i>selector</i>)

Find direct children which match selector as an array.

<a name="findChild" href="Util#wiki-findChild">#</a> wb.<b>findChild</b>(<i>elem</i>, <i>selector</i>)

Find the first child which matches selector.

<a name="elem" href="Util#wiki-elem">#</a> wb.<b>elem</b>(<i>name</i>, <i>attributes</i>, <i>children</i>)

Utility for dynamically creating DOM elements and structures.

<a name="matches" href="Util#wiki-matches">#</a> wb.<b>matches</b>(<i>elem</i>, <i>selector</i>)

Does elem match selector?

<a name="jsonp" href="Util#wiki-jsonp">#</a> wb.<b>jsonp</b>(<i>url</i>, <i>callback</i>)

Minimal support for jsonp, should probably be replaced by a better library ## Note: global variable wb is initialized in the HTML before any javascript files are loaded (in template/template.html)