The background `Frame()` function is run once every [[step]], executing each action in the current room in a specific and predictable order. It is not intended to be accessed, but there are functions that can be added to [[Room]]s and [[GameObject]]s to take advantage of the `Frame()`'s order.

First, it runs the `Update()` functions:    
1. Checks the current status of all [[Control]]s currently in the `Controls` namespace, whether they are pressed, held, or released.    
2. Runs `Rooms.AllBeforeDo()` (see [[Rooms Namespace]] for `Rooms` functions)    
3. Runs `Rooms.AllDo()`    
4. Runs the current Room's `BeforeDo()` (see [[Room]] for all details about `Room` objects)    
5. Runs the current Room's `Do()`    
6. Runs each object's `BeforeDo()` in the order the objects were added to the current Room (see [[GameObject]] for all details about `GameObject` objects)    
7. Runs each object's `Do()` in the order the objects were added to the current Room    
8. Runs each object's `AfterDo()` in the order the objects were added to the current Room    
9. Runs the current Room's `AfterDo()`    
10. Runs `Rooms.AllAfterDo()`    
11. Adjusts camera position to stay within the current Room's boundaries    

Next, it runs through the `Draw()` functions, each instance drawing over the previous:    
1. Clears the canvas for the current frame's drawing    
2. Draw's the current Room's background image (if there is one)    
3. Runs the current Room's `DrawBelow()`    
4. Runs each object's `DrawBelow()` function, draws the object, and then the object's `DrawAbove()` function in the Room's depth order (i.e. each object runs through its full `Draw()` sequence before moving to the next object in the depth order)    
  * If objects have the same depth, they are drawn in the order they were created, oldest to newest, with newest on top.    
5. Runs the current Room's `DrawAbove()`

Finally, the Frame clears out all of the [[mouse]] and [[Control]] down/up flags and then repeats.