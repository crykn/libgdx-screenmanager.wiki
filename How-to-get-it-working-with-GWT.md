Support for GWT was added in version 0.5.0. Libgdx-screenmanager can be used like any other lib in gwt, as long as the [libgdx-screenmanager-gwt](https://github.com/crykn/libgdx-screenmanager-gwt) extension was added as a dependency as well. See the following example:

### Core project
(1) Requires the following dependency (_build.gradle_): 
```
api "com.github.crykn:libgdx-screenmanager:X.Y.Z"
```


### HTML project
(2) Add these dependencies (_build.gradle_):
```
api "com.github.crykn:libgdx-screenmanager:X.Y.Z:sources"
api "com.github.crykn:libgdx-screenmanager-gwt:X.Y.Z:sources"
api "com.google.guava:guava-gwt:A.B-jre:sources"
```

The right version for guava can be found [here](https://github.com/crykn/libgdx-screenmanager/blob/master/build.gradle#L57).

(3) Add these entries to your module file (_GdxDefinition.gwt.xml_):
```
<inherits name="libgdx_screenmanager" />	
<inherits name="libgdx_screenmanager_gwt" />
```

**Note:** to obtain libdx-screenmanager via gradle, jitpack has to be added as an repository (see the guide ["Where to get the library"](https://github.com/crykn/libgdx-screenmanager/wiki/Where-to-get-the-library)) 