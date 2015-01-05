The `Settings` namespace has an alias `S` and contains some basic global settings information. It may be expanded to contain more useful settings in future versions, specifically audio settings like volume.

#### `Settings.defaultStep` &ndash; Variable    
_The default value is `1/30`_    
The step speed for each frame if it is not specified within the current `Room`. Its value is signified as a fraction, i.e. the default value `1/30` means 1 frame is calculated 30 times each second.

#### `Settings.SetCamera(width, height, [objectToFollow], [horizontalBorder], [verticalBorder])` &ndash; Function    
_The `objectToFollow` argument must be a `GameObject`, but can be excluded if there is no object to follow. `horizontalBorder` and `verticalBorder` are only relevant if the `camera` is following an object, and are therefore optional arguments_    
Changes the camera's (and thereby the HTML5 canvas's) size. You can also set the object that the camera should follow and adjust the horizontal and vertical borders from the edge of the screen that indicate when the camera should start moving once the objectToFollow reaches it.