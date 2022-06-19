## The problem
The default [`FrameBuffer`](https://github.com/libgdx/libgdx/blob/master/gdx/src/com/badlogic/gdx/graphics/glutils/FrameBuffer.java) of libGDX doesn't support nested framebuffers. This leads to weird bugs, when one framebuffer is used inside another one (see the example below).

```java
fbo0.begin();
scene.render(); // this scene is rendered into fbo0 

fbo1.begin();
scene.render(); // this scene is rendered into fbo1
fbo1.end();

scene.render(); // this scene should be rendered into fbo0 again; 
                // but the default FrameBuffer breaks here and 
                // stuff is rendered on the actual screen instead

fbo0.end();
scene.render(); // this scene is rendered on the actual screen
```

Generally, framebuffers work the following way: 
* On `begin()` OpenGL is set to draw to the framebuffer by binding the buffers handle [(`Gdx.gl20.glBindFramebuffer(GL20.GL_FRAMEBUFFER, framebufferHandle)`](https://github.com/libgdx/libgdx/blob/master/gdx/src/com/badlogic/gdx/graphics/glutils/GLFrameBuffer.java#L313)). 
* On `end()` the default framebuffer is re-bound ([`Gdx.gl20.glBindFramebuffer(GL20.GL_FRAMEBUFFER, defaultFramebufferHandle)`](https://github.com/libgdx/libgdx/blob/master/gdx/src/com/badlogic/gdx/graphics/glutils/GLFrameBuffer.java#L318)) and subsequent render passes now happen directly on the screen again. 

When framebuffers are nested, this leads to the following bug: In the example above, in the `fbo1.end()`-call the libGDX implementation of `FrameBuffer` would bind the _default_ framebuffer again. But actually fbo0 should be bound, as the rendering is supposed to happen in that framebuffer.  To fix this behaviour, the `NestableFrameBuffer` tracks what framebuffer was bound before it began to draw. So if `end()` is called on a `NestedFrameBuffer`, the _previously bound_ buffer can be re-bound again.

## Consequences for users of libgdx-screenmanager
For this reason, any framebuffer that is used inside of a screen has to be a [`NestableFrameBuffer`](https://github.com/crykn/guacamole/blob/master/gdx/src/main/java/de/damios/guacamole/gdx/graphics/NestableFrameBuffer.java), otherwise there will be problems when a transition from or to that screen is rendered. `NestableFrameBuffer`s are provided by the [guacamole](https://github.com/crykn/guacamole/) lib, which is automatically included with libgdx-screenmanager.