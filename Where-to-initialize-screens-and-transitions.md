Screens and transitions are intended as classes that are instantiated _once_ and then being reused again and again when they are pushed (`ScreenManager.pushScreen("screen-name", "transition-name")`). This minimises the instantiations and disposals of objects and has proven especially useful in games where the assets are loaded at the beginning of the game, but can be utilized in other game types as well. 

_The following is true for screens <u>and</u> transitions, but for ease of reading it will just be about screens. Some methods may be named differently for transitions, see [ScreenTransition.java](https://github.com/crykn/libgdx-screenmanager/blob/master/src/main/java/de/eskalon/commons/screen/transition/ScreenTransition.java)._

**Initialization:** Screens get initialized once. To handle this, just implement their `create()` method. The initialization is happening automatically when the screen is first shown. If it is wanted to initialize a screen manually, e.g. when all the screen's assets have been loaded by an asset screen, `ManagedScreen#initializeScreen()` can be called. 

**State reset:** If needed, the state of a screen can be reset by overriding `Screen#show()`. This is mostly needed when the UI is built at the start and then individual values change (e.g. the player's name, because he has chosen a differen one).

<br/>

## A simple example:

```java
public class TestScreen extends ManagedScreen {

	public static final String BACKGROUND_PATH = "no_thing_to_see.jpg";
	public static final String LOGO_PATH = "asdf.png";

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
		Texture logoTexture = game.getAssetManager().get(LOGO_PATH);

		Image logoImage = new Image(logoTexture);
		this.playerNameLabel = new Label(game.VERSION, skin);
		ImageTextButton startButton = new ImageTextButton("Start Game", skin);
		// startButton.addListener(...);

		Table mainTable = new Table();
		mainTable.add(logoImage).padBottom(25f).padTop(-120f).row();
		mainTable.add(playerNameLabel).padBottom(11f).row();
		mainTable.add(startButton).padBottom(11f).row();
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

		// Set the player name whenever the screen is shown,
		// because the player could have changed it by now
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


