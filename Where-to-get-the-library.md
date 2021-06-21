This library is on jitpack ([![Release](https://jitpack.io/v/crykn/libgdx-screenmanager.svg)](https://jitpack.io/#crykn/libgdx-screenmanager) ), so can very easily be used in one's favourite dependency management framework.
## Gradle:

```
repositories {
    jcenter()
    maven { url "https://jitpack.io" }
}
```
```
dependencies {
    implementation 'com.github.crykn:libgdx-screenmanager:X.Y.Z'
}
```
Be sure to replace `X.Y.Z` with the [latest version](https://github.com/crykn/libgdx-screenmanager/releases). To get the library working with **GWT** take a look [here](https://github.com/crykn/libgdx-screenmanager/wiki/How-to-get-it-working-with-GWT).


## Maven:

```
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
```
<dependency>
    <groupId>com.github.crykn</groupId>
    <artifactId>libgdx-screenmanager</artifactId>
    <version>X.Y.Z</version>
</dependency>
```