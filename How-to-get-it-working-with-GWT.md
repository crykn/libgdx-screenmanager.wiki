Support for GWT was added in version 0.5.0. libgdx-screenmanager can be used like any other lib in GWT, as long as the source for screenmanager's dependencies is added as well. See the following example:

### Core project
(1) Requires the following dependency (_build.gradle_): 
```
api "com.github.crykn:libgdx-screenmanager:$screenManagerVersion"
```


### HTML project
(2) Add these dependencies (_build.gradle_):
```
implementation project(':core')

implementation "com.github.crykn.guacamole:core:$guacamoleVersion:sources"
implementation "com.github.crykn.guacamole:gdx:$guacamoleVersion:sources"
implementation "com.github.crykn.guacamole:gdx-gwt:$guacamoleVersion"
implementation "com.github.crykn.guacamole:gdx-gwt:$guacamoleVersion:sources"
implementation "com.github.crykn:libgdx-screenmanager:$screenManagerVersion:sources"
implementation "com.github.tommyettinger:formic:$formicVersion:sources"
```

(3) Add this entry to your module file (_GdxDefinition.gwt.xml_):
```
<inherits name="libgdx_screenmanager" />	
```

**Note:** to obtain libdx-screenmanager via Gradle, Jitpack has to be added as a repository (see the guide [["Where to get the library"|Where to get the library]]) .