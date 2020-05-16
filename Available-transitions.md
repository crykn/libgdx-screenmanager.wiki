libgdx-screenmanager offers a few transition effects out of the box: 

- [`BlendingTransition`](https://github.com/crykn/libgdx-screenmanager/blob/master/src/main/java/de/eskalon/commons/screen/transition/impl/BlendingTransition.java): blends two screens together over a certain time interval
- [`SlidingInTransition`](https://github.com/crykn/libgdx-screenmanager/blob/master/src/main/java/de/eskalon/commons/screen/transition/impl/SlidingInTransition.java): the new screen is sliding in
- [`SlidingOutTransition`](https://github.com/crykn/libgdx-screenmanager/blob/master/src/main/java/de/eskalon/commons/screen/transition/impl/SlidingOutTransition.java): the old screen is sliding out
- [`PushTransition`](https://github.com/crykn/libgdx-screenmanager/blob/master/src/main/java/de/eskalon/commons/screen/transition/impl/PushTransition.java): the new screen is sliding in, while the last screen is sliding out. Thus, the new screen is pushing the last screen out, so to speak.
- [`HorizontalSlicingTransition`](https://github.com/crykn/libgdx-screenmanager/blob/master/src/main/java/de/eskalon/commons/screen/transition/impl/HorizontalSlicingTransition.java): the new screen is sliding in in horizontal slices
- [`VerticalSlicingTransition`](https://github.com/crykn/libgdx-screenmanager/blob/master/src/main/java/de/eskalon/commons/screen/transition/impl/VerticalSlicingTransition.java): the new screen is sliding in in vertical slices
- [`ShaderTransition`](https://github.com/crykn/libgdx-screenmanager/blob/master/src/main/java/de/eskalon/commons/screen/transition/impl/ShaderTransition.java): a transition using a shader
- [`GLTransitionsShaderTransition`](https://github.com/crykn/libgdx-screenmanager/blob/master/src/main/java/de/eskalon/commons/screen/transition/impl/GLTransitionsShaderTransition.java): A more advanced kind of shader-based transition using GL Transition shaders; see [[here|How to use GL Transitions]] for more information
