## Welcome to the OversimplifiedJS wiki!

This will contain all the information about OversimplifiedJS's functions, classes, and HowTos eventually, but there's only one guy with a full-time job putting it together, so you'll have to wait for the goodness. Hopefully what's here at the moment will be helpful to you!

### About OversimplifiedJS

OversimplifiedJS is a JavaScript game engine library for use with HTML5 canvas. As its name suggests, it was created with simplicity in mind, aiming to make the game making process as easy and organized as possible for game developers. OversimplifiedJS utilizes JavaScript objects to organize and maintain each element of a game so they are as easy to find and access as possible.

### Features

* Easy-to-understand-and-remember function names.    
* Logical, easy-to-remember organization for a text-only development environment.    
* Utilizes sprite sheets for animation.    
* Supports the camera following an object around a larger room so your game is not confined to one small area.    
* Easy to set up keyboard and mouse controls for your game (touch controls are still in development).    
* Designed to be modular so you can easily add scripts to expand the library or simply keep your work separated and organized among multiple files.    
* Fast and easy game production.    
* Extremely small file size.

***

### Please Note

OversimplifiedJS is _currently not 100% safe to use with other libraries_, as it uses global namespaces instead of its own. There's a chance that most of the full namespaces are safe (like `Settings`, `Rooms`, etc.), but the aliases (eg. `S`, `R`, etc.) may not be because they are so vague and may interfere with other libraries. I've been thinking of creating a separate safe-to-mingle version sometime in the future when I'm sure that its code base is solid enough, but until then I'm not going to do it simply because of the hassle of maintaining multiple nearly-identical-but-slightly-different files. It will likely not be a problem (for example, jQuery _should_ be fine), but at least be aware of any potentially overlapping namespaces/objects if you use multiple libraries on the same page.

OversimplifiedJS also adds a few useful functions to the base `MATH` object that are helpful for game development. This should be nothing but helpful and should not cause any problems, but it is good to at least be aware of this.