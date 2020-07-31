Screens and transitions offer a lot of different methods (`show()`, `hide()`, `render()`, `reset()`, etc.). It is not always easy to figure out, when each method is invoked and who calls whom. The following paragraphs detail what would happen in a normal game loop.

Imagine the game `game` is currently displaying `screenA`. Then, `screenB` is pushed using the transition `transition`. While this is happening, the following is going on internally:
* `game.getScreenManager().pushScreen("b", "t")`
* In the first render pass (`game.render(1F)`) after that: <sup>[1](#1-note-1)</sup>
	* the input handlers of `screenA` are unregistered
	* `screenB.show()`<sup>[2](#2-note-2)</sup>
	* `transition.reset()`
	* `transition.render(1F, ...)` - the transition is rendered (and is given textures of `screenA.render(1F)` and `screenB.render(1F)`)
* From then on in every render pass  (`game.render(1F)`) the transition is rendered:
	* `transition.render(1F, ...)`  (textures of `screenA.render(1F)` and `screenB.render(1F)` are given to the transition)
* ...until the transition is done:
	* `screenA.hide()`
	* the input handlers of `screenB` are registered
	* a new transition is polled (it is checked whether there was another call to `pushScreen()` while the transition was going on)<sup>[3](#3-note-3)</sup>
	* if there is no new transition queued: `screenB.render(1F)`
* And from then on, in every render pass (`game.render(1F)`) the new screen is rendered:
	* `screenB.render(1F)`

<br/>

***

#### <sup>1</sup> Note 1:
After a screen was pushed, the actual change of the screen happens in the first `game.render(...)` call after that. This ensures that `Screen#show()` and `Screen#hide()` are only called on the rendering thread and thus the OpenGL context is available.

#### <sup>2</sup> Note 2:
If `screenB` was never shown before nor manually initialised, this will also call `screenB.create()` and right after that `screenB.resize(width, height)`).

#### <sup>3</sup> Note 3:
If there is a transition still going on while a new one is pushed, the new one is queued until the current one is finished. 