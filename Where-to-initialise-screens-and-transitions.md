Screens and transitions are intended as classes that are instantiated _once_ and then being reused again and again when they are pushed (`ScreenManager.pushScreen("screen-name", "transition-name")`). This minimises the instantiations and disposals of objects and has proven especially useful in games where the assets are loaded at the beginning of the game. However, it can be utilised in other types of games as well. 

_While the following only talks about screens for ease of reading, most of it is true for transitions as well. Some methods may be named differently, see [ScreenTransition.java](https://github.com/crykn/libgdx-screenmanager/blob/master/src/main/java/de/eskalon/commons/screen/transition/ScreenTransition.java)._

<br/>

**Usually the creation and usage of a screen involves two steps:**

1. **Initialisation:** Screens get initialised once. 
   * This is happening automatically when the screen is first shown. To handle the initialisation in your game, just implement the screen's `create()` method. 
   * If it is wanted to initialise a screen manually, e.g. when all the screen's assets have been loaded by an asset screen, `ManagedScreen#initializeScreen()` can be called (which internally calls #create()). 
   * Right after `create()`, the `resize(int, int)` method is called, so any operations requiring the screen size may happen there.

2. **State (re)set:** If needed, the state of a screen can be reset by overriding `Screen#show()`. This is mostly needed when the UI is built at the start (in the initialisation phase) and then individual values change, e.g. a new game is started and all of the UI's text fields (for example the player's name) have to be set to their new values.
   * **Advanced:** if needed, parameters can be given to a pushed screen (`ScreenManager#pushScreen(String, String, Object...)` -> screen_name, transition_name, params). Those arguments can be accessed in the `show()` method of the screen via the `ManagedScreen#pushParams` variable.

<br/>

## A simple example:

```java
public class TestScreen extends ManagedScreen {

	public static final String BACKGROUND_PATH = "no_thing_to_see.jpg";

	private MyGdxGame game;

	private Texture backgroundTexture;
	private Skin skin;

	private Stage stage;
	private Label playerNameLabel;

	public TestScreen(MyGdxGame game) {
		this.game = game;
	}

	@Override
	protected void create() {
		// Is called once to create the whole screen
		this.skin = game.getUISkin();
		this.stage = new Stage(new ScreenViewport(), game.getSpriteBatch());
		addInputProcessor(stage);

		this.backgroundTexture = game.getAssetManager().get(BACKGROUND_PATH); // the assets were loaded previously

		this.playerNameLabel = new Label("-- name not set --", skin);
		Table mainTable = new Table();
		mainTable.add(playerNameLabel).padBottom(25F).row();
		// ...
		stage.addActor(mainTable);
		mainTable.setFillParent(true);
	}

	@Override
	public void render(float delta) {
		// Draw the background
		game.getSpriteBatch().begin();
		game.getSpriteBatch().setProjectionMatrix(game.getUICamera().combined);
		game.getSpriteBatch().draw(this.backgroundTexture, 0, 0, game.getWidth(), game.getHeight());
		game.getSpriteBatch().end();

		// Draw the UI
		stage.getBatch().setProjectionMatrix(game.getUICamera().combined);
		stage.act(delta);
		stage.draw();
	}

	@Override
	public void show() {
		// Is called whenever the screen is pushed again
		super.show();

		// Set the player name whenever the screen is shown, because the 
		// player could have changed it since the screen was last shown
		this.playerNameLabel.setText(game.getConfig().getPlayerName());
	}

	@Override
	public void resize(int width, int height) {
		stage.getViewport().update(width, height, true);
	}

	@Override
	public void hide() {
		// not needed
	}

	@Override
	public void dispose() {
		backgroundTexture.dispose();
		stage.dispose();
	}

}
```


