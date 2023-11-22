### Has Depth

The screen manager can be set to use depth via `ScreenManager#setHasDepth(boolean)`. This takes care of attaching a depth buffer to the internally used framebuffers. You need this if your screens are utilising 3D mechanics. 

If you need more control over the framebuffers used within screenmanager (for example to modify the builder), you can override `ScreenManager#initBuffers`. 