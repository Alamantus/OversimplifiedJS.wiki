# Camera Object

The camera object is what controls the size of the HTML5 canvas and what moves the view within Rooms larger than the camera. The camera always stays within the current Room's boundaries (if the current room is larger than the camera's size). Only objects within the camera's current boundaries will run through their `Draw()` functions. Below are camera's properties:

* `camera.x`: Camera's x position in the room. Defaults to 0.
* `camera.y`: Camera's y position in the room. Defaults to 0.
* `camera.width`: Camera's width, which determines the width of the canvas on the HTML page. Defaults to 900.
* `camera.height`: Camera's height, which determines the height of the canvas on the HTML page. Defaults to 650.
* `camera.following`: A string value of the name of the object the camera is currently following. Defaults to "".
* `camera.hBorder`: The Horizontal Border, i.e. the distance in number of pixels from the left or right border that the currently followed object must be in order to move the camera in that direction.
* `camera.vBorder`: The Vertical Border, i.e. the distance in number of pixels from the top or bottom border that the currently followed object must be in order to move the camera in that direction.

The camera has one function attached to it:    
* `camera.Follow(object)`: Takes an object and assigns its name to the `camera.following` property. It is recommended that you always use this function for switching camera focus, especially when using `PremadeObjects` (`Prefabs`) because new objects created from this namespace are given the name of the PremadeObject plus that instance's id rather than just the name of the prefab.

The camera can be easily edited all at once using the `Settings.SetCamera()` function. See the [[Settings]] page for usage information.