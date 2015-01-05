**While using OversimplifiedJS, there are a couple of little things to keep in mind:**

* OversimplifiedJS exists to make your game development process simpler by giving easy access to basic game development objects, so you'll definitely still need to know your way around JavaScript and be comfortable with text editors if you want to make a game with it.

* OversimplifiedJS has not been stress tested with lots of objects that all have complicated `Do()` functions! Be careful and report bugs to the issue tracker (or fix them yourself and send a pull request! That would be wonderful!).

* You never need to include a game-relevant script manually on the `.html` page. Using the `AddScript()` function is the best way to add a new script to the game load.

* If an animation on a sprite sheet needs multiple rows, all rows must have the same number of columns in order to animate correctly (staggered rows _will_ leave blank spaces in the animation frames). Otherwise, it is best to simply keep each animation on its own row.

* You'll want to need to have each separate direction for a character as a separate animation set on your sprite sheet(s) in order to indicate direction (facing left, right, up, down, etc.). This is because inverting images in any direction (using scale) is outrageously inefficient on HTML5 canvas and is not friendly to video games.

* When using multiple files to separate/organize your work, never reference any variables or objects created in another file outside of the file's main function (i.e. the function with the same name as the `.js` file). If you create a `PremadeObject` in one file and try to add it to a `Room` in another file outside of the main function, there is a good chance that the `PremadeObject` is not yet loaded and will cause errors. Adding the `PremadeObject` to the `Room` within the file's main function prevents this problem because the main functions are kept from running until all added files are loaded.

* Mouse controls are already a global `mouse` object and do not need to be manually added to the `Controls` namespace. Only keyboard controls need to be added this way.

* The `camera` does not leave the current `Room`'s specified borders/size, but `GameObjects` can. When a `GameObject` is outside of the `Room` or `camera`'s view, it is not drawn, but it still exists. You need to manually destroy your objects.

* All `Room`s are persistent. If you change to a new `Room` the objects in that room stop running and being drawn, but they still exist in memory, meaning that all variables and positions of the objects remain the same and are not reset. If you want the objects to reset, you will need to reset the values manually. (To make things easier for you, you can use your `Room.DoLast()` function to do this when your room changes, but you'll need to specify each object's properties manually.

* Make sure you always Destroy unused objects or else they'll stick around in the Room for the whole game session. Destroy is used with  `object.Destroy()`.

* There is no built-in audio support yet (as of release v0.61), so you'll have to do that yourself using your own HTML5 knowledge. It's not hard, but it's complicated and it falls outside of the time limit I restricted myself to for this first version. Feel free to build your own and send a pull request if you want it sooner. :)

* Basic browser mouse and keyboard scrolling controls are disabled on the canvas. You can right click and scroll outside of the canvas, but these default actions are disabled when hovering over the canvas! Likewise, the arrow keys and space bar will not scroll the page, period. Keep this in mind when choosing your camera size.

* Don't make rooms that are smaller than your camera! I haven't tested this, but I think it'll just make things display weird...

* OversimplifiedJS is _currently not 100% safe to use with other libraries_, as it uses global namespaces instead of its own. There's a chance that most of the full namespaces are safe (like `Settings`, `Rooms`, etc.), but the aliases (eg. `S`, `R`, etc.) may not be because they are so vague and may interfere with other libraries. I've been thinking of creating a separate safe-to-mingle version sometime in the future when I'm sure that its code base is solid enough, but until then I'm not going to do it simply because of the hassle of maintaining multiple nearly-identical-but-slightly-different files. It will likely not be a problem (for example, jQuery _should_ be fine), but at least be aware of any potentially overlapping namespaces/objects if you use multiple libraries on the same page.

* OversimplifiedJS adds a few useful functions to the base `MATH` object that are helpful for game development. This should be nothing but helpful and should not cause any problems, but it is good to at least be aware of this.