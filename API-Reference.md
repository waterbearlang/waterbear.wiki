> [Wiki](Home) ▸ **API Reference**

This is the implementation of Waterbear. It pulls the libraries and the plugins together, implements the IDE and script writing, etc.

## Waterbear Scripts

### [[Ajax]]

* [ajax.x](Ajax#x)
* [ajax.serialize](Ajax#serialize)
* [ajax.send](Ajax#send)
* [ajax.get](Ajax#get)
* [ajax.gets](Ajax#gets)
* [ajax.post](Ajax#post)
* [ajax.update](Ajax#update)
* [ajax.submit](Ajax#submit)

### [[Block]]

Initialize both menu (template) blocks and instance (script) blocks, maintain their state, serialize and deserialize them.

* [wb.blockRegistery](Block#blockRegistery)
* [wb.Block](Block#Block)
* [wb.blockDesc](Block#blockDesc)
* [wb.registerSeqNum](Block#registerSeqNum)
* [wb.resetSeqNum](Block#resetSeqNum)
* [wb.cloneBlock](Block#cloneBlock)
* [wb.codeFromBlock](Block#codeFromBlock)
* [wb.changeName](Block#changeName)
* [wb.getSockets](Block#getSockets)
* [wb.getSocketValue](Block#getSocketValue)

### [[Drag]]

Waterbear has some fairly specific drag-and-drop requirements, and has to work across both desktop and mobile browsers, so it has its own custom dragging library for this. Since the time of writing this library, some libraries have added support across desktop and mobile browsers, so we should investigate using a more standard library at some point.

* [wb.initializeDragHandlers](Drag#initializeDragHandlers)

### [[Event]]

Utilities for handling event delegation, normalization between touch and mouse/trackpad events, custom events, and tying events to blocks.

* [Event.on](Event#on)
* [Event.off](Event#off)
* [Event.once](Event#once)
* [Event.trigger](Event#trigger)

### [[File]]

* [wb.saveCurrentScripts](File#saveCurrentScripts)
* [wb.saveCurrentScriptsToGist](File#saveCurrentScriptsToGist)
* [wb.loadRecentGists](File#loadRecentGists)
* [wb.createDownloadUrl](File#createDownloadUrl)
* [wb.loadScriptsFromGistId](File#loadScriptsFromGistId)
* [wb.loadScriptsFromFilesystem](File#loadScriptsFromFilesystem)
* [wb.loadCurrentScripts](File#loadCurrentScripts)
* [wb.getFiles](File#getFiles)

### [[Menu]]

* [wb.toggleState](Menu#toggleState)

### [[QueryParams]]

Parse the URL queries and make them available to the rest of the code. Used to determine embed mode, to load from gists, etc.

* [wb.urlToQueryParams](QueryParams#urlToQueryParams)
* [wb.queryParamsToUrl](QueryParams#queryParamsToUrl)

### [[UI]]

Support for various generic UI features in the IDE: buttons, accordion view, tab switching. Also has nascent support for the coming context menus. The block menus are built here.

* [wb.menu](UI#menu)

### [[Undo]]

* [wb.history.add](Undo#history_add)
* [wb.history.undo](Undo#history_undo)
* [wb.history.redo](Undo#history_redo)
* [wb.history.clear](Undo#history_clear)

### [[Util]]

Simple utility methods and helpers. Some jQuery-ish replacements.
* [wb.makeArray](Util#makeArray) - turns an array-like into a true array
* [wb.reposition](Util#reposition) - moves an absolutely positioned element
* [wb.hide](Util#hide)
* [wb.show](Util#show)
* [wb.resize](Util#resize) - resizes a text input based on the length of its content
* [wb.dist](Util#dist) - distance between two points using Pythagorean theorem
* [wb.overlapRect](Util#overlapRect): the area of overlap between two rects
* [wb.rect](Util#rect) - utility for calling elem.getBoundingClientRect()
* [wb.overlap](Util#overlap) returns the area of overlap between two elements
* [wb.area](Util#area) - returns the area of an element
* [wb.containedBy](Util#containedBy) - returns whether the rect of target is at least 90% contained by the rect of container
* [wb.closest](Util#closest) - find nearest parent, or self, which matches selector, because this is one thing I really missed from jQuery
* [wb.indexOf](Util#indexOf) - what is the index of this element in a list of its parents children?
* [wb.find](Util#wb.find) - return the first decendant that matches selector
* [wb.findAll](Util#findAll) - returns a (true) array of all decendants that match selector
* [wb.findChildren](Util#findChildren) - find direct children which match selector as an array
* [wb.findChild](Util#findChild) - find the first child which matches selector
* [wb.elem](Util#elem) - utility for dynamically creating DOM elements and structures
* [wb.matches](Util#matches) - does elem match selector?
* [wb.jsonp](Util#jsonp) - minimal support for jsonp, should probably be replaced by a better library
## Note: global variable wb is initialized in the HTML before any javascript files are loaded (in template/template.html)

### [[UUID]]

* [uuid](UUID#uuid) - returns a universally unique identifier as a string
* [isUuid](UUID#isUuid)

### [[Workspace]]

This is where the IDE is defined and implemented, built around the framework provided by HTML in the [language].html file. Event handlers, load and save, switching views, downloading code, etc. are handled here.

* [wb.language](Workspace#language)
* [wb.loaded](Workspace#loaded)
* [wb.clearScripts](Workspace#clearScripts)
* [wb.historySwitchState](Workspace#historySwitchState)
* [wb.createWorkspace](Workspace#createWorkspace)
* [wb.wireUpWorkspace](Workspace#wireUpWorkspace)