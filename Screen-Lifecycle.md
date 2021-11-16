## Managed Game

ManagedGame offers all the methods, that `Game`, `ApplicationAdapter` or [`ApplicationListener`](https://github.com/libgdx/libgdx/wiki/The-life-cycle#applicationlistener) would, as well. Nearly all of those method calls are handed down to the screens via the screen manager, so it is important to not forget calling the super methods when overriding any of these!

## ManagedScreen
| Method | Description |
| ------ | ----------- |
| `create()` | This method is responsible for initializing the screen. It is called once, either when the screen was manually initialzed via calling `initializeScreen()` or when the screen is first shown. |
| `resize(int width, int height)` | This method is called when the game application is resized, the screen was initialized before and the new size is different to the previous one. In addition, this method is called once right after the screen was created. <br/> The parameters are the new width and height the screen has been resized to in pixels. |
| `render()` | Called when the screen should render itself. Game logic updates are usually also performed in this method. Before this method is called, the previously rendered stuff is cleared with the `#getClearColor()`. <br/> If you are using any Viewports, be sure to apply them first! When using the same SpriteBatch as the transitions, don't forget to set the projection matrix before using it. <br/><br/> **For example:** <br/> <pre>viewport.apply(); // you need to apply your viewport first <br/>spriteBatch.setProjectionMatrix(viewport.getCamera().combined); <br/><br/>// And then render your stuff: <br/>spriteBatch.begin();<br/>// ...<br/>spriteBatch.end();</pre> |
| `show()` | Called when this screen becomes the active screen. At first, the screen may be rendered as part of a transition. |
| `hide()` | Called when this screen is no longer the active screen for a ManagedGame and a possible transition has finished. |
| `pause()` | Called when the application is paused while this screen is rendered. The game is usually paused when it is not active or visible on-screen. <u>On desktop</u>, this is the case, when the game is minimised. <u>On Android</u>, this method is called when the home button is pressed or an incoming call is received. |
| `resume()` | Called when the application is resumed from a paused state; usually when it regains focus. <u>On Android</u>, the OpenGL context is lost on pause. In general, libGDX will re-create OpenGL objects that were lost, but if, for example, there are any run-time created textures, they will have to re-created in this method. |
| `dispose()` | Is automatically called when the game is closed, without regard as to whether the screen was initialized before. |


