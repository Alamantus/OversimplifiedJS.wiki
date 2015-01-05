The `mouse` object contains important information about the mouse like its position and button states.

#### `mouse.x` &ndash; Number    
Contains the mouse's current x position in the room. This coordinate takes into account the mouse's position in relation to the area of the room the camera is showing, meaning the mouse's position on the canvas + `camera.x` (i.e. if the camera is moved 100 pixels to the right, the `mouse.x` value is mouse's canvas x position + 100).

#### `mouse.y` &ndash; Number    
Contains the mouse's current y position in the room. This coordinate takes into account the mouse's position in relation to the area of the room the camera is showing, meaning the mouse's position on the canvas + `camera.x` (i.e. if the camera is moved 100 pixels down, the `mouse.y` value is mouse's canvas y position + 100).

#### `mouse.leftDown` &ndash; Boolean    
Returns `true` when the left mouse button is clicked. It only contains `true` for the one frame that the button is clicked.

#### `mouse.left` &ndash; Boolean    
Returns `true` for as long as the left mouse button is held.

#### `mouse.leftUp` &ndash; Boolean    
Returns `true` when the left mouse button is released. It only contains `true` for the one frame that the button is released.

#### `mouse.middleDown` &ndash; Boolean    
Returns `true` when the middle mouse button is clicked. It only contains `true` for the one frame that the button is clicked.

#### `mouse.middle` &ndash; Boolean    
Returns `true` for as long as the middle mouse button is held.

#### `mouse.middleUp` &ndash; Boolean    
Returns `true` when the middle mouse button is released. It only contains `true` for the one frame that the button is released.

#### `mouse.rightDown` &ndash; Boolean    
Returns `true` when the right mouse button is clicked. It only contains `true` for the one frame that the button is clicked.

#### `mouse.right` &ndash; Boolean    
Returns `true` for as long as the right mouse button is held.

#### `mouse.rightUp` &ndash; Boolean    
Returns `true` when the middle mouse button is released. It only contains `true` for the one frame that the button is released.

#### `mouse.wheel` &ndash; Number    
Returns `1` when the mouse wheel is scrolled up and `-1` when scrolled down. Returns `0` when not scrolling.