This is a rough work in progress at the moment that is neither complete nor final, but as it is being updated I will keep it visible for anyone to comment on if they feel I can be going in a better direction or just have tips/opinions.
(One key missing thing is that pictures will eventually be added of some steps to make them clearer and the block adding process easier to understand)

**Table of Contents**

1. [Getting Started / Making the paddle](Breakout-Tutorial#getting-started)
  1. [Explaining Sprites](Breakout-Tutorial#explaining-sprites)
  1. [The main loop and drawing objects](Breakout-Tutorial#the-main-loop-and-drawing-objects)
  1. [Getting user input and using messages](Breakout-Tutorial#getting-user-input-and-using-messages)
2. [Adding the ball](Breakout-Tutorial#adding-the-ball)
  1. [Using bounce](Breakout-Tutorial#using-bounce)
  1. [Using direction and speed](Breakout-Tutorial#using-direction-and-speed)
3. [Make the ball bounce off the paddle](Breakout-Tutorial#make-the-ball-bounce-off-the-paddle)
  1. [Collision detection](Breakout-Tutorial#collision-detection)
4. [Adding the blocks](Breakout-Tutorial#adding-the-blocks)
  1. [Using arrays](Breakout-Tutorial#using-arrays)
5. [Adding points and lives](Breakout-Tutorial#adding-points-and-lives)
  1. [Custom variables](Breakout-Tutorial#custom-variables)
6. [Adding sounds](Breakout-Tutorial#adding-sounds)
  1. [Sound blocks](Breakout-Tutorial#sound-blocks)

## Getting Started

In any programming language it’s key to break down problems into their basic components. In Waterbear this is even more true, as those basic components will translate into the blocks that you will join together to form your program. In this case we will be building up the classic game “Breakout!”, and the finished program is available within the examples on the Waterbear website. 

## Explaining Sprites

Breakout has a lot of bells and whistles, but if we strip out the lives, points, music, and even the blocks we’re left with a simple paddle and bouncing ball. We can even start with just a paddle. The paddle will need to be a rectangle drawn on the screen and controlled by the left and right arrows, and not allowed to leave the edges of the screen. In Waterbear we have several sections related to drawing shapes on the screen: Sprites, Images, Rects, and Shapes. Images, Rects, and Shapes all deal with static images which are drawn at a certain point and are intended to largely stay there. Sprites however possess extra traits of direction, movement, and even collision. For a game like Breakout, this is the section we will use for the majority of our objects.

To create our paddle we will drag in our sprite creation block, “rectangle sprite ___ big at ___ with color _____”. When it’s dragged in Waterbear will automatically assign it a name, and add it to the collection of global objects at the top of the playground, in the area called the Workspace. The automatic name is just the type of object and unique number, but we can rename it to something more meaningful by double clicking on the workspace block and changing the name, which will automatically update the references. 

The rectangle sprite has three variables which need to have initial values, namely the size, location, and colour. These go in the holes in the block, which are called sockets. When you dragged in the block they were automatically filled with default values. The size is another object which contains the width and height, and we will simply change these values to what our paddle needs. Points are also objects, and here we do want to make a bigger change, because the paddle should not be at a random point. We will grab this point block and pull it out of our sprite block, and delete it by dropping it off the left of the screen. Now that we have an empty socket, we go into the Points menu and grab the block that will let us specify a point in x and y values. Our x will be what the player controls, but to start with we want it to be in the centre of the screen. Luckily, instead of having the measure the width of our screen, Waterbear makes this easy by providing a block. Inside the Sensing menu is the “centre x” block, and we will drag that in.

Notice now that blocks tend to have a few different basic types demonstrated by appearance. Some blocks have the bump on top and whole on the bottom which lets them link with other similar blocks. These are called step blocks, and take actions. They link together because our program will be a series of actions that the program moves through. Some blocks however, like centre x, do not have these bumps. This is to show that they cannot stand alone as steps, but are rather variables. They return and signify some value, and are placed in the sockets of other blocks to add information to steps which need it. There is one third kind of block which we have not yet encountered but will eventually for the backbone of our program, which is the control block, found within the Control menu. These blocks are smooth and curved on the top, but have a space for a step block to connect underneath them. When you drag them into the playground they encompass the step blocks added within them, and this lets these steps be dependent on the control block. This will be the case when we want blocks to only happen if some other condition is true, or if we want to repeat the steps some number of times without having to drag them out over and over again.

Now let’s go back to our program. We’ve gotten our x, but what is the y? We want the paddle to be near the bottom of the screen. We could use a constant value, but then we’d have to make some assumption regarding the vertical size of the screen and it’s better to let Waterbear figure that out for us in case it changes. If we look through the Sensing menu we can see that the stage height is close to what we want, but since the location to draw a sprite is from the top left corner using that as our y value would draw our paddle off the bottom. We need to subtract our paddle height plus a little wiggle room. To do this we need to look into the Math menu. Math contains blocks for most mathematical operations we could need to compute, and contain sockets which let us drop in variables to apply the math to. So we drag in a subtraction block, the stage height in the first socket, and a little more than the height in the second socket. 

Our final initial variable is the colour, which we could leave as random but it’d be nice to have some consistency so let’s drag that out and discard it. This leaves a little square of colour, which when we click on lets us select a colour. (Does this depend on OS? Work on Mobile?) Now we are finished defining our block, and need to draw it. For a sprite this is simple, there is a draw block which takes as a socket a sprite to draw. This is where our workspace comes in, because we will grab our paddle variable block and drag it down, which creates a copy or reference which we can place in as many blocks as we want. Once this is placed in the draw sprite block we have enough basic steps that we can run the program. 

### The main loop and drawing objects

Now that we’ve got the paddle drawing we need to move it. To do this we will need to be updating the x and y values of the paddle and redrawing it when it changes. Later on there will be other objects which need to move and draw, as well as game logic that has to be figured out, so we’re going to take this chance to create the main loop of our game that will be responsible for updating all of these things. We’re also going to save ourselves some trouble later by keeping in mind that we won’t want our game to last forever, it should end when we’re out of lives. So looking under the Control menu, the block we need is “repeat __ times a second until ___”. The first socket is used to control how fast the loop runs. The second is the condition while causes the game to exit, and for now we’ll leave make it “false” to make our loop run forever. 

Now we can drag our draw sprite block into this main loop. If we run it again things don’t look any different, but we can add a new block which will be useful and also make the change more apparent. Right now we’re just drawing our pixels on the default white background, but let’s say we want to make it black instead. Inside the Sprite group there is a “clear stage to color ___” block. Let’s drag that into our main loop, before our “draw sprite paddle” block. The one socket for this block is a color, and it defaults to using the color creation block which takes in red/blue/green/alpha values. This will do for now, since red 0, blue 0, green 0 is black. Run the program to see how it looks. You’ll notice that there’s a nice fade in effect, which is due to the alpha being 0.1 at default, which means slightly transparent. It takes a few cycles for the transparent black to layer up to a solid color, resulting in the fade. If you change the alpha to 1.0, you’ll see that it just goes straight to solid black. Note that we placed the stage clearing before our paddle drawing. The stage clearing will always have to be first because the drawing happens in the order of our blocks, and having the stage clear at the end would have it draw over top of all of our other sprites, making everything black.

### Getting user input and using messages

Now that we’re drawing every frame we can update the position of the paddle to see it move. We will need to detect two different inputs, left and right arrow, and react accordingly. This is a chance to introduce another idea in programming, that of functions. Sometimes we have a complicated set of steps which we’ll use over and over. Instead of having to keep dragging in those blocks, we’re going to give that grouping a name and just refer to that name instead, which will cause that group of blocks to run. In Waterbear this is handled with messages, under the Control menu. There are two necessary blocks, “broadcast ___ message” and “when I receive ___ message”. The broadcast is what will be in our main program and the socket will be filled with the name of whatever function we want to call. The receive is a container block, and will have all of the steps we want to be taken when a message with that particular function name is sent out. We are going to put user input in a function, so that we can keep our main loop cleaner. So first we will define what our function does by dragging in a “when I receive ___ message” block underneath our main loop, and we’ll change the name from “ack” to “userInput”. 

User input is covered in the Sensing menu, and keyboard input is done via the “key ___ pressed?” block. This block will return true what the selected key is pressed, and to make it so that we can dictate what to do when this is true we’ll use an if statement, which is done via the “If ___” block in Control. An if statement simply says “if ___ is true, take the following steps”, and we drag in any block which will return true/false to get our condition. So we drag an “if ___” block into our userInput function container, and then drag the “key ____ pressed?” block into the socket of the if block. We’ll use the drag down of the key pressed block to select “right” for the right arrow key, and now we’re ready to move the paddle. We know we want to move by some fixed amount in the x direction, so looking through the Sprite menu we can see that there is a “move ___ by x __ y __” block which will let us do what we need. Drag that into the if container, fill the first socket with the reference to the paddle like we did with the drawing block, and then in the second socket put in how many pixels you want the paddle to move by. This will dictate the ‘speed’ of the paddle. We’ll start with just 1. 

Now we need to do the same thing, but for the left arrow. Make an if block like with the right key, but when you are putting in the x movement for the paddle you have to make it negative. The top left corner of the screen is 0, 0 so in the x direction positive is right and negative is left, and for the y direction up is negative and down is positive. Once that’s done we just need to broadcast a userInput message in our main loop with the “broadcast ____ message” block (before the draw block, since we want our paddle drawn in the updated position), then we can test it out!

## Adding the ball

### Using bounce

### Using direction and speed

## Make the ball bounce off the paddle

### Collision detection

## Adding the blocks

### Using arrays

## Adding points and lives

### Custom variables

## Adding sounds

## Sound blocks

