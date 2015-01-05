The `DEBUG` namespace contains a few useful functions and variables for debugging certain things like bounding boxes, counting objects on screen, and checking set controls.

#### `DEBUG.DrawBoundingBox(object)` &ndash; Function    
_Accepts a `GameObject`._    
Draws the transparent pink square around the object showing the approximate bounding box based on the object's `xBound` and `yBound` variables.

#### `DEBUG.CountObjectsInRoom(roomName)` &ndash; Function    
_Accepts either a `Room`, a string representing the name of the `Room` in question, or no argument._    
Outputs the number of objects in the `Room`'s `objects` container to the console log. If no `roomName` is given, it outputs the number of objects in the current room.

#### `DEBUG.objectsOnScreen` &ndash; Variable    
Keeps a count of the current number of visible objects as a number. Does not include objects outside of the screen's view.

#### `DEBUG.CountObjectsOnScreen()` &ndash; Function    
An accessor function for `DEBUG.objectsOnScreen`. Returns `DEBUG.objectsOnScreen`, which can then be used as a string or a number.

#### `DEBUG.ListControls()` &ndash; Function    
Lists all of the `Control`s currently in the `Controls` namespace to the console log, distinguishing between `Control` and `Axis`.