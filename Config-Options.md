### Has Depth

The screen manager can be set to use depth via `ScreenManager#setHasDepth(boolean)`. This takes care of attaching a depth buffer to the internally used framebuffers. 

### Change the framebuffer implementation

If you need more control over the framebuffers used within screenmanager (for example to modify the builder), you can override `ScreenManager#createFrameBuffer`. For example, if you want to use a 24 bit depth buffer (which is often times needed for 3D games to look good), you can do this as follows:

```java
public class MyGdxGame extends ManagedGame<ManagedScreen, ScreenTransition> {

	public MyGdxGame() {
		super(new ScreenManager<ManagedScreen, ScreenTransition>() {
			@Override
			protected NestableFrameBuffer createFrameBuffer() {
				NestableFrameBuffer.NestableFrameBufferBuilder frameBufferBuilder = new NestableFrameBuffer.NestableFrameBufferBuilder(
						HdpiUtils.toBackBufferX(currentWidth),
						HdpiUtils.toBackBufferY(currentHeight));
				frameBufferBuilder.addBasicColorTextureAttachment(Pixmap.Format.RGBA8888);
				frameBufferBuilder.addDepthRenderBuffer(GL30.GL_DEPTH_COMPONENT24);
				return (NestableFrameBuffer) frameBufferBuilder.build();
			}
		});
	}

}
``` 

