# OUTDATED: This page needs to be updated and does not reflect the current state of Waterbear.

***

> [Wiki](Home) ▸ [[API Reference]] ▸ **Workspace**

This is where the IDE is defined and implemented, built around the framework provided by HTML in the [language].html file. Event handlers, load and save, switching views, downloading code, etc. are handled here.

***

<a name="clearScripts" href="Workspace#wiki-clearScripts">#</a>
wb.__clearScripts__(*event*, *force*)

Clears the scripts workspace.

* *event*: The event that triggered this function.
* *force*: `true` for clearing the script without prompt; `false` otherwise.

===

<a name="createWorkspace" href="Workspace#wiki-createWorkspace">#</a>
wb.__createWorkspace__(*name*)

Creates a new empty workspace.

* *name*: Name of the workspace.

===

<a name="historySwitchState" href="Workspace#wiki-historySwitchState">#</a>
wb.__historySwitchState__(*state*, *clearFiles*)

Stores the current state and switches to the new state.

* *state*: The new state to switch to.
* *clearFiles*: A boolean value for clearing the existing Gist and example.

===

<a name="wireUpWorkspace" href="Workspace#wiki-wireUpWorkspace">#</a>
wb.__wireUpWorkspace__(*workspace*)

Sets the workspace to a specific value.

* *workspace*: The new workspace object.

===
