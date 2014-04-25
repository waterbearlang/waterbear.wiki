> [Wiki](Home) ▸ **API Reference**

This is the implementation of Waterbear. It pulls the libraries and the plugins together, implements the IDE and script writing, etc.

## Waterbear Scripts

### [[Ajax]]

* [ajax.get()](Ajax#get) - Loads data from the server using a HTTP GET request.
* [ajax.gets()](Ajax#gets) - Loads data from the server using a HTTP GET request and returns the response text.
* [ajax.post()](Ajax#post) - Loads data from the server using a HTTP POST request.
* [ajax.send()](Ajax#send) - Perform an asynchronous HTTP (Ajax) request.
* [ajax.serialize()](Ajax#serialize) - Encodes a set of form elements as a string for submission.
* [ajax.submit()](Ajax#submit) - Serializes a form, loads data from the server using a HTTP POST request, and replaces the content of the element with the data.
* [ajax.update()](Ajax#update) - Loads data from the server using a HTTP GET request and replaces the content of the element with the data.
* [ajax.x()](Ajax#x) - Returns a browser-dependent Ajax object.

### [[Block]]

* [wb.Block()](Block#Block) - Registers a block and returns a HTML string for the block.
* [wb.blockDesc](Block#blockDesc) - Returns the descriptor for the block.
* [wb.blockRegistery](Block#blockRegistery) - Registers a block with the block descriptor.
* [wb.changeName](Block#changeName) - Renames a block.
* [wb.cloneBlock](Block#cloneBlock) - Makes a copy of the block.
* [wb.codeFromBlock](Block#codeFromBlock) - Returns the code for a specific block.
* [wb.getSockets](Block#getSockets) - Returns an array of all the sockets in a block.
* [wb.getSocketValue](Block#getSocketValue) - Returns the value in a socket.
* [wb.registerSeqNum](Block#registerSeqNum) - Sets sequence number to a specific value.
* [wb.resetSeqNum](Block#resetSeqNum) - Resets sequence number to 0.

### [[Drag]]

* [wb.initializeDragHandlers](Drag#initializeDragHandlers) - Registers events for dragging blocks.

### [[Event]]

* [Event.off()](Event#off) - Removes an event handler.
* [Event.on()](Event#on) - Attaches an event handler function for one or more events to the selected elements.
* [Event.once()](Event#once) - Registers an event handler on the event target and removes it immediately after the event is fired.
* [Event.trigger()](Event#trigger) - Executes all handlers and behaviors attached to the matched elements for the given event type.

### [[File]]

* [wb.createDownloadUrl](File#createDownloadUrl) - Creates a URL for the current scripts.
* [wb.getFiles](File#getFiles) - Gets the existing scripts from drag-and-drop event and loads the first scripts.
* [wb.loadCurrentScripts](File#loadCurrentScripts) - Loads the scripts from a parsed query object.
* [wb.loadRecentGists](File#loadRecentGists) - Populates the gist submenu with recent gists.
* [wb.loadScriptsFromFilesystem](File#loadScriptsFromFilesystem) - Loads the existing scripts from filesystem.
* [wb.loadScriptsFromGistId](File#loadScriptsFromGistId) - Loads the existing scripts from gist.
* [wb.saveCurrentScripts](File#saveCurrentScripts) - Saves the current scripts to local storage.
* [wb.saveCurrentScriptsToGist](File#saveCurrentScriptsToGist) - Saves the current scripts to gist.

### [[Menu]]

* [wb.toggleState](Menu#toggleState) - A read-only object containing the toggle state of the toggleable items.

### [[QueryParams]]

* [wb.queryParamsToUrl](QueryParams#queryParamsToUrl) - Returns an encoded URL string from query parameters.
* [wb.urlToQueryParams](QueryParams#urlToQueryParams) - Returns an object containing the query parameters from a URL.

### [[UI]]

* [wb.menu](UI#menu) - A HTML element representing the menu.
* [wb.populateMenu](UI#populateMenu) - Initializes the menu with the default localization data.
* [wb.l10nHalfDone](l10nHalfDone) - A boolean value representing whether the system has finished initializing localization data.

### [[Undo]]

* [wb.history.add()](Undo#history_add) - Adds an action to the undo stack.
* [wb.history.clear()](Undo#history_clear) - Clears the undo stack.
* [wb.history.redo()](Undo#history_redo) - Redoes an action.
* [wb.history.undo()](Undo#history_undo) - Undoes an action.

### [[Util]]

* [wb.area()](Util#area) - Returns the area of an element.
* [wb.closest()](Util#closest) - Finds the nearest parent, or self, which matches selector.
* [wb.containedBy()](Util#containedBy) - Returns true if the rect of target is at least 90% contained by the rect of container
* [wb.dist()](Util#dist) - Returns the distance between two points using Pythagorean theorem.
* [wb.elem()](Util#elem) - Utility for dynamically creating DOM elements and structures.
* [wb.find()](Util#wb.find) - Returns the first descendant that matches selector.
* [wb.findAll()](Util#findAll) - Returns a (true) array of all descendants that match selector.
* [wb.findChildren()](Util#findChildren) - Finds all direct children which match selector as an array.
* [wb.findChild()](Util#findChild) - Finds the first child which matches selector.
* [wb.hide()](Util#hide) - Hides an element.
* [wb.indexOf()](Util#indexOf) - Returns the index of this element in a list of its parent's children.
* [wb.jsonp()](Util#jsonp) - minimal support for jsonp, should probably be replaced by a better library
## Note: global variable wb is initialized in the HTML before any javascript files are loaded (in template/template.html)
* [wb.makeArray()](Util#makeArray) - Turns an array-like into a true array.
* [wb.matches()](Util#matches) - Returns true if the element matches selector.
* [wb.overlap()](Util#overlap) - Returns the area of overlap between two elements.
* [wb.overlapRect()](Util#overlapRect) - Returns the area of overlap between two rects.
* [wb.reposition()](Util#reposition) - Moves an absolutely positioned element.
* [wb.show()](Util#show) - Shows a hidden element.
* [wb.rect()](Util#rect) - Utility for calling `elem.getBoundingClientRect()`.
* [wb.resize()](Util#resize) - Resizes a text input based on the length of its content.

### [[UUID]]

* [isUuid()](UUID#isUuid) - Tests if the given value has a UUID format.
* [uuid()](UUID#uuid) - Returns a universally unique identifier as a string.

### [[Workspace]]

* [wb.clearScripts](Workspace#clearScripts) - Clears the scripts workspace.
* [wb.createWorkspace](Workspace#createWorkspace) - Creates a new empty workspace.
* [wb.historySwitchState](Workspace#historySwitchState) - Stores the current state and switches to the new state.
* [wb.language](Workspace#language) - A string containing the current localization language code.
* [wb.loaded](Workspace#loaded) - A boolean value representing whether the script has been loaded.
* [wb.wireUpWorkspace](Workspace#wireUpWorkspace) - Sets the workspace to a specific value.