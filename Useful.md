# Filtering the texture
```java
linear = new Texture("standing-right.png");
linear.setFilter(TextureFilter.Linear, TextureFilter.Linear);
```
# Nine patch
```java
private static final int EDGE = 8;
NinePatch platformNinePatch;
// TODO: Load the platform texture (Look for the file in android/assets)
platformTexture = new Texture("platform.png");

// TODO: Initialize the NinePatch using the texture and the EDGE constant
platformNinePatch = new NinePatch(platformTexture, EDGE, EDGE, EDGE, EDGE);

// TODO: Draw the nine patch at TEST_SIZE_2  
platformNinePatch.draw(batch,  
    WORLD_SIZE * 3 / 4 - TEST_SIZE_2 / 2, WORLD_SIZE * 3 / 4 - TEST_SIZE_2 / 2,
    TEST_SIZE_2, TEST_SIZE_2);
```