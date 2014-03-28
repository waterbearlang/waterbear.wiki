> [Wiki](Home) ▸ **API Reference**

This is the implementation of Waterbear. It pulls the libraries and the plugins together, implements the IDE and script writing, etc.

## Waterbear Scripts

### [[Ajax]]

* [ajax.get](Ajax#get) - Loads data from the server using a HTTP GET request.
* [ajax.gets](Ajax#gets) - Loads data from the server using a HTTP GET request and returns the response text.
* [ajax.post](Ajax#post) - Loads data from the server using a HTTP POST request.
* [ajax.send](Ajax#send) - Perform an asynchronous HTTP (Ajax) request.
* [ajax.serialize](Ajax#serialize) - Encodes a set of form elements as a string for submission.
* [ajax.submit](Ajax#submit)
* [ajax.update](Ajax#update)
* [ajax.x](Ajax#x) - Returns a browser-dependent Ajax object.

### [[Block]]

Initialize both menu (template) blocks and instance (script) blocks, maintain their state, serialize and deserialize them.

* [wb.Block](Block#Block)
* [wb.blockDesc](Block#blockDesc)
* [wb.blockRegistery](Block#blockRegistery)
* [wb.changeName](Block#changeName)
* [wb.cloneBlock](Block#cloneBlock)
* [wb.codeFromBlock](Block#codeFromBlock)
* [wb.registerSeqNum](Block#registerSeqNum)
* [wb.resetSeqNum](Block#resetSeqNum)
* [wb.getSockets](Block#getSockets)
* [wb.getSocketValue](Block#getSocketValue)

### [[Drag]]

Waterbear has some fairly specific drag-and-drop requirements, and has to work across both desktop and mobile browsers, so it has its own custom dragging library for this. Since the time of writing this library, some libraries have added support across desktop and mobile browsers, so we should investigate using a more standard library at some point.

* [wb.initializeDragHandlers](Drag#initializeDragHandlers)

### [[Event]]

Utilities for handling event delegation, normalization between touch and mouse/trackpad events, custom events, and tying events to blocks.

* [Event.on](Event#on) - registers an event handler on the event target
* [Event.once](Event#once) - removes an event handler from the event target
* [Event.off](Event#off) - registers an event handler on the event target and removes it immediately after the event is fired
* [Event.trigger](Event#trigger)

### [[File]]

* [wb.createDownloadUrl](File#createDownloadUrl)
* [wb.getFiles](File#getFiles)
* [wb.loadCurrentScripts](File#loadCurrentScripts)
* [wb.loadRecentGists](File#loadRecentGists)
* [wb.loadScriptsFromFilesystem](File#loadScriptsFromFilesystem)
* [wb.loadScriptsFromGistId](File#loadScriptsFromGistId)
* [wb.saveCurrentScripts](File#saveCurrentScripts)
* [wb.saveCurrentScriptsToGist](File#saveCurrentScriptsToGist)

### [[Menu]]

* [wb.toggleState](Menu#toggleState)

### [[QueryParams]]

Parse the URL queries and make them available to the rest of the code. Used to determine embed mode, to load from gists, etc.

* [wb.queryParamsToUrl](QueryParams#queryParamsToUrl)
* [wb.urlToQueryParams](QueryParams#urlToQueryParams)

### [[UI]]

Support for various generic UI features in the IDE: buttons, accordion view, tab switching. Also has nascent support for the coming context menus. The block menus are built here.

* [wb.menu](UI#menu)

### [[Undo]]

* [wb.history.add](Undo#history_add)
* [wb.history.clear](Undo#history_clear)
* [wb.history.redo](Undo#history_redo)
* [wb.history.undo](Undo#history_undo)

### [[Util]]

Simple utility methods and helpers. Some jQuery-ish replacements.
* [wb.area](Util#area) - returns the area of an element
* [wb.closest](Util#closest) - find nearest parent, or self, which matches selector, because this is one thing I really missed from jQuery
* [wb.containedBy](Util#containedBy) - returns whether the rect of target is at least 90% contained by the rect of container
* [wb.dist](Util#dist) - distance between two points using Pythagorean theorem
* [wb.elem](Util#elem) - utility for dynamically creating DOM elements and structures
* [wb.find](Util#wb.find) - return the first decendant that matches selector
* [wb.findAll](Util#findAll) - returns a (true) array of all decendants that match selector
* [wb.findChildren](Util#findChildren) - find direct children which match selector as an array
* [wb.findChild](Util#findChild) - find the first child which matches selector
* [wb.hide](Util#hide) - hides an element
* [wb.indexOf](Util#indexOf) - what is the index of this element in a list of its parents children?
* [wb.jsonp](Util#jsonp) - minimal support for jsonp, should probably be replaced by a better library
## Note: global variable wb is initialized in the HTML before any javascript files are loaded (in template/template.html)
* [wb.makeArray](Util#makeArray) - turns an array-like into a true array
* [wb.matches](Util#matches) - does elem match selector?
* [wb.overlap](Util#overlap) returns the area of overlap between two elements
* [wb.overlapRect](Util#overlapRect) - the area of overlap between two rects
* [wb.reposition](Util#reposition) - moves an absolutely positioned element
* [wb.show](Util#show) - shows a hidden element
* [wb.rect](Util#rect) - utility for calling elem.getBoundingClientRect()
* [wb.resize](Util#resize) - resizes a text input based on the length of its content

### [[UUID]]

* [isUuid](UUID#isUuid) - tests if the given value has a UUID format
* [uuid](UUID#uuid) - returns a universally unique identifier as a string

### [[Workspace]]

This is where the IDE is defined and implemented, built around the framework provided by HTML in the [language].html file. Event handlers, load and save, switching views, downloading code, etc. are handled here.

* [wb.clearScripts](Workspace#clearScripts)
* [wb.createWorkspace](Workspace#createWorkspace)
* [wb.historySwitchState](Workspace#historySwitchState)
* [wb.language](Workspace#language)
* [wb.loaded](Workspace#loaded)
* [wb.wireUpWorkspace](Workspace#wireUpWorkspace)