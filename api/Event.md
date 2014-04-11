> [Wiki](Home) ▸ [[API Reference]] ▸ **Event**

Utilities for handling event delegation, normalization between touch and mouse/trackpad events, custom events, and tying events to blocks.

***

<a name="on" href="Event#wiki-on">#</a>
Event.__on__(*elem*, *eventname*, *selector*, *handler*, *onceOnly*)

Registers an event handler on the event target.

* *elem*: 
* *eventname*: 
* *handler*: 
* *onceOnly*: 

===

<a name="off" href="Event#wiki-off">#</a>
Event.__off__(*elem*, *eventname*, *handler*)

Removes an event handler from the event target.

* *elem*: 
* *eventname*: 
* *handler*: 

===

<a name="once" href="Event#wiki-once">#</a>
Event.__once__(*elem*, *eventname*, *selector*, *handler*)

Registers an event handler on the event target and removes it immediately after the event is fired.

* *elem*: 
* *eventname*: 
* *selector*: 
* *handler*: 

===

<a name="trigger" href="Event#wiki-trigger">#</a>
Event.__trigger__(*elemOrSelector*, *eventname*, *data*)

Executes all handlers and behaviors attached to the matched elements for the given event type.

* *elemOrSelector*: 
* *eventname*: 
* *data*: 