To clarify our discussions. This is how Dethe been referring to different components of waterbear and how the names work in the code. I'm totally open to changing these if there's a good reason (better terms, or existing terms are confusing), but until then:


## Block: 
Any block, whether in the block menu or on the workspace, including triggers, steps, containers and value blocks.

##Block Menu: 
The accordion section on the left where blocks are listed and can be dragged from (to instantiate a block) or dragged to (to remove a block).

## Workspace:
 The area where you assemble blocks into scripts. Has the potential to host multiple workspaces/scripts, but there are no examples of that so far.

## Stage: 
In the Javascript version (and potentially others), the area where graphics scripts display their output, and listen for input.

## Trigger: 
An event handler start block. These behave similarly to containers without the visual containment, and have no tab for attaching to a previous block, since they are always (and only) the first block in a script. Block groups that do not start with a trigger will not be executed.    
![Sample Trigger Block](http://blake.metheus.org/techwizworld/img/hosted/Blocks/trigger.jpg)

## Steps: 
Sequential blocks, particularly simple blocks which are not containers, triggers, or value blocks.    
![Sample Step Block](https://github.com/TechplexEngineer/waterbear/raw/master/docs/step.jpg)

## Containers: 
Blocks which contain one or more groups of other blocks, used for conditionals, loops, and other flow control.    
![Example Container Block](http://blake.metheus.org/techwizworld/img/hosted/Blocks/ContainerBlock.JPG)

## Value blocks: 
Blocks which return a value, used as arguments to other blocks. Value blocks are strongly typed and fit into colour-coded sockets (or the Any socket which can take any type of value block).    
![Example Value Block](http://blake.metheus.org/techwizworld/img/hosted/Blocks/ValueBlock.JPG)

## Socket:
A placeholder for a value block, can also have values typed in directly (except Any blocks). Some sockets are selection lists when they don't contain a value block rather than text entry fields.    
![Example Step with socket](http://blake.metheus.org/techwizworld/img/hosted/Blocks/StepWSocket.JPG)

## Tab: 
A UI affordance at the top of a block for snapping together with the slots of other blocks. A block can have zero (trigger, value) or one tabs.

## Slot: 
A UI affordance for snapping a block together with the tab of another block. Slots can hold the next step in a sequence, or contained blocks in a control flow. A block can have zero (value, some steps), one (trigger, step) or more (container) slots.