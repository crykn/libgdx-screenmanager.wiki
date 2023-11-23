After you have added libgdx-screenmanager as a [[dependency|Where to get the library]] you can start using it.

There are **three simple steps** involved in doing so:
1. Your game has to extend `ManagedGame`.
2. All screen have to inherit from `ManagedScreen`.
3. New screens can be pushed like this: `game.getScreenManager().pushScreen(screen, transition)`. If no transition should be used, just call `pushScreen(screen, null)`.

In practice, this is how a game class could look like:

```java
public class MyGdxGame extends ManagedGame<ManagedScreen, ScreenTransition> {

	@Override
	public final void create() {
		super.create();

		// Do some basic stuff
		this.batch = new SpriteBatch();

		// Push the first screen using a blending transition
		this.screenManager.pushScreen(new GreenScreen(), new BlendingScreenTransition(batch, 1F));

		Gdx.app.debug("Game", "Initialization finished.");
	}

}
```

A full example can be found [here](https://github.com/crykn/libgdx-screenmanager/tree/master/src/example).

### Some other notes:
* Input processors should be added in a screen via `#addInputProcessor(...)`. This has the advantage that they are automatically registered/unregistered when the screen is shown/hidden. This also means that there is no need to use any InputMultiplexers yourself, as this is all done automatically behind the scenes. If you rely on this behaviour, don't use `Gdx.input.setInputProcessor(...)` yourself!
* Screens and transitions can be reused as often as you like, just push them again. If your screens are single-use, i.e. they should be disposed after they were shown once, you can use `ScreenManager#setAutoDispose`.
* ManagedScreens do _not_ need to call `Gdx.gl.glClearColor(0, 0, 0, 0);`in their `render()` method. The screen is automatically cleared by the screen manager. To set a specific color, override `getClearColor()`.
* If you are planning on using `FrameBuffer`s inside of a screen, please take a look [here](https://github.com/crykn/libgdx-screenmanager/wiki/Custom-FrameBuffer-implementation).
* If you are using [viewports](https://github.com/libgdx/libgdx/wiki/Viewports) in your screens (as you should!), be sure to apply them first. Also, if you're using the same SpriteBatch as some of your transitions, don't forget to update the projection matrix:
```java
public class GreenScreen extends ManagedScreen {

	// ...

	@Override
	public void render(float delta) {
		viewport.apply(); // you need to apply your viewport first
		batch.setProjectionMatrix(viewport.getCamera().combined); 

		// Render your stuff
		batch.begin();
		/* [...] */
		batch.end();
	}
}
```
