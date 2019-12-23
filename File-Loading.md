
From Udacity:  
Games often rely heavily on file assets like images, sounds, level specifications, and so on. LibGDX provides a `Gdx.files` object to wrap access to your assets.  

Where should we put those files? You might think they would belong in the core module, since that's where our shared code goes, but it turns out that the more elegant solution (from the point of the LibGDX build process) is to put all your assets in the `android/assets` directory.

```java
FileHandle file = Gdx.files.internal("punchline");
String encrypted = file.readString();
```