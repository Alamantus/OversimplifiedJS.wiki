**While using OversimplifiedJS, there are a couple of little things to keep in mind:**

* You never need to include a game-relevant script manually on the `.html` page. Using the `AddScript()` function is the best way to add a new script to the game load.

* If an animation on a sprite sheet needs multiple rows, all rows must have the same number of columns in order to animate correctly (staggered rows _will_ leave blank spaces in the animation frames). Otherwise, it is best to simply keep each animation on its own row.

* When using multiple files to separate/organize your work, never reference any variables or objects created in another file outside of the file's main function (i.e. the function with the same name as the `.js` file). If you create a `PremadeObject` in one file and try to add it to a `Room` in another file outside of the main function, there is a good chance that the `PremadeObject` is not yet loaded and will cause errors. Adding the `PremadeObject` to the `Room` within the file's main function prevents this problem because the main functions are kept from running until all added files are loaded.

* Mouse controls are already a global `mouse` object and do not need to be manually added to the `Controls` namespace. Only keyboard controls need to be added this way.

* The `camera` does not leave the current `Room`'s specified borders/size, but `GameObjects` can. When a `GameObject` is outside of the `Room` or `camera`'s view, it is not drawn, but it still exists. You need to manually destroy your objects.

* All `Room`s are persistent. If you change to a new `Room` the objects in that room stop running and being drawn, but they still exist in memory, meaning that all variables and positions of the objects remain the same and are not reset. If you want the objects to reset, you will need to reset the values manually. (

* OversimplifiedJS is _currently not 100% safe to use with other libraries_, as it uses global namespaces instead of its own. There's a chance that most of the full namespaces are safe (like `Settings`, `Rooms`, etc.), but the aliases (eg. `S`, `R`, etc.) may not be because they are so vague and may interfere with other libraries. I've been thinking of creating a separate safe-to-mingle version sometime in the future when I'm sure that its code base is solid enough, but until then I'm not going to do it simply because of the hassle of maintaining multiple nearly-identical-but-slightly-different files. It will likely not be a problem (for example, jQuery _should_ be fine), but at least be aware of any potentially overlapping namespaces/objects if you use multiple libraries on the same page.

* OversimplifiedJS adds a few useful functions to the base `MATH` object that are helpful for game development. This should be nothing but helpful and should not cause any problems, but it is good to at least be aware of this.