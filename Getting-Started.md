_Copied and pasted from ReadMe file. Will be updated soon!_

You'll need to get the `index.html`, `Oversimplified.js` _(the release file contains a minified version)_, and `start.js` files in this GitHub project and put them either in a local or server directory. OversimplifiedJS is designed to be exactly that&mdash;a little bit too simple for better or worse as you'll probably see below.

Once you have your directory ready, you begin by editing the `start.js` file. When you open the file, you'll find nothing but a sad, empty `start()` function. As its name implies, however, this is the function where everything starts! It's the first function called even before the first frame of your game, and it is required in order for OversimplifiedJS to work, so always have a `start.js` file with a start function in it in the same directory as your index! _(Note, you can edit the `Oversimplified.js` file to change this expected location, but I'd recommend only doing that if you know how to read JavaScript well enough to not accidentally break something.)_

To start making your game, you'll want to make sure all the settings are in order (i.e. step speed, camera settings, controls, etc.). The `Settings` namespace (aliased by `S`) contains two useful elements: `Settings.defaultStep` and `Settings.SetCamera()`. The default step speed is `1/30`, which is to say 30 frames per second. If you want to change this, just access the `Settings.defaultStep` variable and set it to your preferred default step speed. (Note: you can set step speed per room, as you will see below.) The camera size determines the size of the canvas on the page and is set to `640x480` by default. You can change this by doing this:    
```javascript
camera.width = 1280;
camera.height = 760;
```
Just be sure that the camera size isn't inconvenient for your players! The camera also has `x` and `y` values that adjust its position in the room, though if your room isn't bigger than the camera, this won't mean anything, as the camera cannot move outside of the room's boundaries.    
As of version 0.6, however, `Settings` now has a `SetCamera()` function, which allows you to easily and safely change all of the camera's main settings:    
```javascript
//You can change just the camera's width and height
Settings.SetCamera(newCameraWidth, newCameraHeight);

//You can also set an object to follow and use the camera's current borders
//Note: the objectToFollow must be a GameObject
S.SetCamera(camera.width, camera.height, objectToFollow);

//OR you can also change its hBorder and vBorder as well if the defaults are not to your liking
S.SetCamera(camera.width, camera.height, objectToFollow, newCameraHBorder, newCameraVBorder);

//You can also specify what object the camera should follow.
//Note: this should be a GameObject
S.SetCamera(camera.width, camera.height, camera.hBorder, camera.vBorder, objectToFollow);
```    
You can learn about all of `camera`'s properties like hBorder and vBorder on the [Camera](https://github.com/Alamantus/OversimplifiedJS/wiki/Camera) page in the wiki.

Finally, you'll want to set up controls to use. Controls live in the `Controls` namespace (which has a convenient alias `C` that you can use instead) and are created using the syntax `Controls.Add(keycode)`, for example    
```javascript
var leftKey = Controls.Add(Keycode.left);
var rightKey = Controls.New(Keycode.right);
var upKey = C.Add(Keycode.up);
var downKey = C.New(Keycode.down);
```    
Note the four different ways of doing the same thing for your convenience. You can find all of the keycode shortcuts on the [Keycodes](https://github.com/Alamantus/OversimplifiedJS-Engine/wiki/Keycodes) page in the wiki. Now that you have controls, you can access them by their properties `down`, `held`, and `up`, which return 'true` or `false` based on hopefully self-explanatory conditions.    
Also, as of version 0.6, there is an `Axis` control which takes a positive and negative keycode and returns -1, 0, or 1 depending upon which key is pressed or if neither are pressed.

Next you'll want to start creating rooms. You create rooms in the `Rooms` namespace (which has a convenient alias `R`) The first room that Oversimplifed expects is called "Default", but you can create that room and access it with a variable like this.    
```javascript
var roomWidth = 4000;
var roomHeight = 2000;
var stepSpeed = Settings.defaultStep;	//Settings.defaultStep is 1/30, but this can be changed if you want.

var firstRoom = Rooms.Add("Default", roomWidth, roomHeight, "path/to/background", stepSpeed);
//You can also use Rooms.New or even R.Add or R.New to do exactly the same thing as above.
```    
To make things a little bit simpler, all of the arguments (except for the name) are optional! If you leave out width and height (i.e. `R.Add("Room Name");`), it defaults to the camera's size and prevents camera movement. If you leave out the path to the background (i.e. `R.Add("Room Name", width, height);`), then it doesn't draw a background and becomes transparent, showing the background of either the canvas or the page (specified through CSS). If you leave out the step speed, then it uses the `Settings.defaultStep` value.

Last, you'll want to add objects to the room. Each Room you create holds its own objects in its `Room.objects` property, so to add an object to a Room at the start of the game (so those objects will be there when the room is on screen), you'll use the `Room.AddObject()` function. How you created your room determines how you'll use this function. For example:    
```javascript
//If you created a room and set a variable reference...
var mainRoom = R.Add("Default");
//then you'll add objects using the variable reference:
mainRoom.AddObject("player", x, y, "path/to/image", "path/to/mask", [array, of, animations]);

//Otherwise, you'll add objects using the room's name, like so:
R.Add("Another Room");
R["Another Room"].AddObject("enemy", x, y, "path/to/image", "path/to/mask", [array, of, animations]);
```    
In the above example, "path/to/image" specifies the sprite sheet you want to use for that object. This is explained below with Animations. "path/to/mask" specifies an image whose size is used as reference for the object's bounding box. If you enter `false` instead of a valid image path, it will use the size of the default Animation.    
[array, of, animations] above refers to an array of the last kind of thing you need for your game: Animations. Animations live in the `Animations` namespace (which can be accessed using the alias `A`. Hopefully you've seen the pattern with the namespaces by now.) and can be created by, you guessed it, the `Animations.Add()` syntax. You'll want to create your animations before you create your objects so you can actually access them. For example:    
```javascript
var idleAnimation = Animations.Add("Idle", spriteWidth, spriteHeight, numberOfColumns, numberOfRows, speed, xOffsetOnSheet, yOffsetOnSheet);
var walkLeftAnimation = Animations.New("Walk Left", spriteWidth, spriteHeight, numberOfColumns, numberOfRows, speed, xOffsetOnSheet, yOffsetOnSheet);
var walkRightAnimation = A.Add("Walk Right", spriteWidth, spriteHeight, numberOfColumns, numberOfRows, speed, xOffsetOnSheet, yOffsetOnSheet);
var jumpLeftAnimation = A.New("Jump Left", spriteWidth, spriteHeight, numberOfColumns, numberOfRows, speed, xOffsetOnSheet, yOffsetOnSheet);
```
Animations are meant to be used with a sprite sheet, and if there are multiple rows, you're going to want to have just as many columns in the subsequent rows as there are in the first. Otherwise, just keep each animation in its own row. `spriteWidth` and `spriteHeight` refers to the dimensions of the individual frame while `numberOfColumns` and `numberOfRows` refers to the number of animation frames from left to right that are in each of the vertical rows of the sprite sheet. `speed` should be a number between 0 and 1 (it is automatically clamped between 0 and 1 in case you enter a higher or lower number for some reason) that scales the animation speed relative to the Room's step speed. Finally, `xOffsetOnSheet` and `yOffsetOnSheet` is the pixel offset for the animation. For example, say you have your sprite sheet set up so that "Walk Left" is right above "Walk Right". To set `walkRightAnimation` to the "Walk Right" section, you would set the `yOffsetOnSheet` to the height of the sprite so the animation would start reading at the correct spot.    
These Animations can then be added to the animations array for the object within the object's declaration like this: `[idleAnimation, walkLeftAnimation, walkRightAnimation, jumpLeftAnimation]` and can be set on the object using the Object's `SetAnimation()` function:
```javascript
if (leftKey.down) {
	player.SetAnimation("Walk Left");
}
//Or you can just put in the animation's variable:
if (rightKey.down) {
	player.SetAnimation(walkRightAnimation);
}
//OR you can access the animation directly from the Animations namespace,
//just as long as that animation is already in the object's animations array.
if (upKey.down) {
	player.SetAnimation(A["Jump Left"]);
}
```    
Note the last instance uses this syntax: `Object["property"]`. This is how you access things with spaces in their names, rather than using `Object.property`.

Once you've got your animations and objects set up in your room, you're ready to start setting the objects' actions! To do or check something every frame, use the `object.Do()` function:
```javascript
player.Do = function () {		//Due to JavaScript's syntax, you MUST either create your function ahead of time OR use this function() {} syntax to set your object's Do().
	console.log("My name is " + this.name);		//This will print out "My name is player<id>" 30 times every second in the console if it's in the current room.
}
```
If you're not experienced with game development, heed this warning: you'll mostly want to use `Do()` for things like checking controls and events rather than say creating objects or writing to the console. There are lots of other object functions that you can create and access that perform differently and at different times, like `BeforeDo()` and `DoLast()`, but those will be covered in the wiki once it is built. Until then, you'll have to dig in the source to find it all. :)

The last thing you need to know about are `PremadeObjects` (or `Prefabs`). You can create a Prefab that can then be used to easily add to Rooms or be created after the Room has been running for a while. To do this, you would create an object in the `PremadeObjects` namespace instead of directly in the room first. PremadeObjects live in the `PremadeObjects` namespace (aliased with either `Prefabs` or `P`) and can be created using the `PremadeObjects.Add()` syntax:    
```javascript
playerPrefab = PremadeObjects.Add("player", x, y, "path/to/image", "path/to/mask", [array, of, animations]);

mainRoom.AddObject(playerPrefab);

//After runtime, within a Do()
if (spaceKey.down) {
	CreateObject(playerPrefab);
}
```    
Prefabs and other methods for adding objects will be discussed further once the wiki is finished, but for now, that's what you get.    
_NOTE: If you use multiple `.js` files to separate your code and you need to refer to an object in another file, always do so within the file's main function. Adding an existing object from another file outside of this function may result in the object not loading correctly, but adding the object in from the file's main function ensures that all other `.js` files have been loaded and the object you are referring to does exist. Refer to the [Modules wiki](https://github.com/Alamantus/OversimplifiedJS/wiki/Modules "Page will be updated with more details later") for more information._