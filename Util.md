> [Wiki](Home) ▸ [[API Reference]] ▸ **Util**

<a name="area" href="Util#wiki-area">#</a>
wb.__area__(_elem_)

Returns the area of an element.

<a name="closest" href="Util#wiki-closest">#</a>
wb.__closest__(_elem_, _selector_)

Find nearest parent, or self, which matches selector, because this is one thing I really missed from jQuery.

<a name="containedBy" href="Util#wiki-containedBy">#</a>
wb.__containedBy__(_target_, _container_)

Returns whether the rect of target is at least 90% contained by the rect of container.

<a name="dist" href="Util#wiki-dist">#</a>
wb.__dist__(_x1_, _y1_, _x2_, _y2_)

Distance between two points using Pythagorean theorem.

<a name="elem" href="Util#wiki-elem">#</a>
wb.__elem__(_name_, _attributes_, _children_)

Utility for dynamically creating DOM elements and structures.

<a name="find" href="Util#wiki-find">#</a>
wb.__find__(_elem_, _selector_)

Return the first decendant that matches selector.

<a name="findAll" href="Util#wiki-findAll">#</a>
wb.__findAll__(_elem_, _selector_)

Returns a (true) array of all decendants that match selector.

<a name="findChild" href="Util#wiki-findChild">#</a>
wb.__findChild__(_elem_, _selector_)

Find the first child which matches selector.

<a name="findChildren" href="Util#wiki-findChildren">#</a>
wb.__findChildren__(_elem_, _selector_)

Find direct children which match selector as an array.

<a name="hide" href="Util#wiki-hide">#</a>
wb.__hide__()

Hides an element.

<a name="indexOf" href="Util#wiki-indexOf">#</a>
wb.__indexOf__(_elem_)

What is the index of this element in a list of its parents children?

<a name="jsonp" href="Util#wiki-jsonp">#</a>
wb.__jsonp__(_url_, _callback_)

Minimal support for jsonp, should probably be replaced by a better library ## Note: global variable wb is initialized in the HTML before any javascript files are loaded (in template/template.html)

<a name="makeArray" href="Util#wiki-makeArray">#</a>
wb.__makeArray__(_arrayLike_)

Turns an array-like into a true array.

<a name="matches" href="Util#wiki-matches">#</a>
wb.__matches__(_elem_, _selector_)

Does elem match selector?

<a name="overlap" href="Util#wiki-overlap">#</a>
wb.__overlap__(_elem1_, _elem2_)

Returns the area of overlap between two elements.

<a name="overlapRect" href="Util#wiki-overlapRect">#</a>
wb.__overlapRect__(_r1_, _r2_)

The area of overlap between two rects.

<a name="reposition" href="Util#wiki-reposition">#</a>
wb.__reposition__(_elem_, _pos_)

Moves an absolutely positioned element.

<a name="show" href="Util#wiki-show">#</a>
wb.__show__()

Shows a hidden element.

<a name="rect" href="Util#wiki-rect">#</a>
wb.__rect__(_elem_)

Utility for calling `elem.getBoundingClientRect()`.

<a name="resize" href="Util#wiki-resize">#</a>
wb.__resize__(_elem_)

Resizes a text input based on the length of its content.
