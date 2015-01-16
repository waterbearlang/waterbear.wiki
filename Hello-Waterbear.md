# OUTDATED: This page needs to be updated and does not reflect the current state of Waterbear.

***

## Overview 

This is an overview of the interface of Waterbear. Below the image is a list of what feature each number refers to. Each feature will be detailed in the next section.

### Waterbear Interface

![](http://i.imgur.com/aLp2YJQ.png)


1. **Blocks Menu** - Categories of all blocks available in waterbear
2. **Toolbar** - Toolbar of actions for Waterbear
3. **Tutorial** - This is saved for a future feature. 
4. **Scratchpad** - You may drag blocks into and out of this space temporarily. It is helpful when rearranging blocks. 
5. **Workspace** - This is where the blocks that make up the program are placed. 
6. **Preview** - A preview window showing the programming running
7. **Text Script** - The blocks translated to the underlying programming language


### 1. Blocks Menu
The Block Menu is where all of the blocks are stored. A user can expand any section and drag the blocks out from the menu onto the workspace or into the Scratchpad. There is also a search bar that can be used to search for blocks by keyword.

The Block Menu with the "Arrays" section expanded to show all of the blocks related to arrays.
 
![](http://i.imgur.com/lBXxgwk.png)

The user has search for "array" and the only blocks showing in the Block Menu are related to arrays. 
![](http://i.imgur.com/BAWz1ID.png)

### 2. Toolbar
![](http://i.imgur.com/mSzex1a.png)
#### File
- _New_ - Creates a new workspace with a blank program
- _Open Gist_ - Opens a program that is saved within a Github Gist and populates the workspace. Accepts a URL.
- _Open File_ - Opens a program from a local file on the computer and populates the Workspace.
- _Save Gist_ - Exports the current program in the workspace to a Github Gist. Returns a URL.
- _Save File_ - Exports the current program to a local .json file on the computer. 

#### Examples
Waterbear includes a list of example projects provided by the Waterbear team. When an example is loaded, the previous script will be replaced by the example script. 

#### View

- _Blocks Menu_ - Show/hide the Block Menu
- _Scripts Workspace_ - Show/hide the Workspace
- _Tutorial_ - Show/hide the tutorial pane
- _Scratchpad_ - Show/hide the Scratchpad
- _Preview_ - Show/hide the preview window
- _Text Script_ - Show/hide the script text
- _Run Full Size_ - Run the program full screen in the browser window.

#### Undo/Redo
Undo or Redo drags or edits within the workspace.

### 3. Tutorial (Under Construction)
![](http://i.imgur.com/xaTl9A4.png)


### 4. Scratchpad
The Scratchpad is a place where one can drag and drop elements from and to the workspace. 
![](http://i.imgur.com/pKaufbn.png)

Here a usr has dragged the "fill circle..." block from the workspace into the Scratchpad. 
![](http://i.imgur.com/ZT8fVfw.png)

### 5. Workspace
The workspace is where the blocks are placed to make a working program. Here the example "Fill circles" is in the workspace. 
![](http://i.imgur.com/p4t1Uu4.png)

### 6. Preview
This is a window that displays the program in a running state. Here the example "Fill circles" is running.
![](http://i.imgur.com/96qyPGn.png)

### 7. Text Script
This shows the block script converted to script text (in this case Javascript). It is Read-Only
![](http://i.imgur.com/1NRv6xv.png)


## Hello World
We are going to make two "Hello World" programs. One is going to print "Hello World" to the preview window, and one is going to log the text to the Javascript console.

> If you are using a mobile device (phone, tablet, etc), you most likely will not be able to view the Javascript console, so that section may not be of use.

----

### Hello World - Print String

#### GOAL
![](http://i.imgur.com/RpfB588.png)

#### Step 1 - Find blocks
We search for "text" in the search box. We are going to want the "font" block and "fill text" block. The "font" block will allow us to the make the text larger than the default size, and the "fill text" will actually write the text onto the screen. 

Drag the two blocks to the Workspace.

![](http://i.imgur.com/F20HlAk.png)

#### Step 2 - Fill in sockets
Drag the two blocks mentioned above to the workspace, and fill in the appropriate values. We fill in "40" px to make the text 40 pixels tall. We filled "Hello World" into the first box, and 150,50 into the x,y slots to position the text on the screen. 
![](http://i.imgur.com/CDmgkKc.png)

#### Step 3 - Run script
If you run the script, you will see "Hello World" in your preview window and the script text below it. 
![](http://i.imgur.com/3re8ZFf.png)

----

### Hello World - Javascript Console

#### Step 1 - Find blocks
We search for "console" in the search box. We are going to want the "console log" block. This will allow us to print a string to the Javascript console. Drag the block to the Workspace. 

![](http://i.imgur.com/F20HlAk.png)

#### Step 2 - Fill in sockets
Fill in the appropriate values. We fill in "Hello World" (with surrounding ") into the socket. 
![](http://i.imgur.com/CDmgkKc.png)

#### Step 3 - Open Javascript Console

Mac Keyboard Shortcuts
Chrome: *command + alt + j*
Firefox: *command + option + k*

> Need Windows Shortcuts

#### Step 4 - Run script
If you run the script in full screen, you will see "Hello World" appear at the bottom of the Javascript console. 
![](http://i.imgur.com/3re8ZFf.png)


## The End!