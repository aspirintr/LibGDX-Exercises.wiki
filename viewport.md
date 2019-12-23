# Viewport
In the camera tutorial, I have tried to keep aspect ratio of the image to be shown, fitted image to the screen or show the image in its original size. Actually, viewports can do that for us. We can decide:
* showing image in original size or fit it into the window,
* What happens if aspect ratio of the image is different than the window? Should it draw black bars to the short sides, or should it crop the large side of the image, or should it stretch the image,

I have added the full code below:

```java
package com.exercises.viewport;

import com.badlogic.gdx.ApplicationAdapter;
import com.badlogic.gdx.Gdx;
import com.badlogic.gdx.graphics.GL20;
import com.badlogic.gdx.graphics.OrthographicCamera;
import com.badlogic.gdx.graphics.Texture;
import com.badlogic.gdx.graphics.g2d.Sprite;
import com.badlogic.gdx.graphics.g2d.SpriteBatch;
import com.badlogic.gdx.utils.viewport.ExtendViewport;
import com.badlogic.gdx.utils.viewport.FillViewport;
import com.badlogic.gdx.utils.viewport.FitViewport;
import com.badlogic.gdx.utils.viewport.ScreenViewport;
import com.badlogic.gdx.utils.viewport.StretchViewport;
import com.badlogic.gdx.utils.viewport.Viewport;

public class viewportExercise extends ApplicationAdapter {
    SpriteBatch batch;
    Sprite img;
    OrthographicCamera ortCamera;
    Viewport viewport;

    @Override
    public void create () {
        batch = new SpriteBatch();
        img = new Sprite (new Texture("isometric_map.jpg"));
        ortCamera = new OrthographicCamera();
        viewport = new ScreenViewport(ortCamera);
        //viewport = new ExtendViewport(img.getTexture().getWidth(), img.getTexture().getHeight(),ortCamera);
        //viewport = new StretchViewport(img.getTexture().getWidth(), img.getTexture().getHeight(),ortCamera);
        //viewport = new FitViewport(img.getTexture().getWidth(), img.getTexture().getHeight(),ortCamera);
        //viewport = new FillViewport(img.getTexture().getWidth(), img.getTexture().getHeight(),ortCamera);
        viewport.setScreenBounds(0,0,
                Gdx.graphics.getWidth(), Gdx.graphics.getHeight());
    }

    @Override
    public void render () {
        Gdx.gl.glClearColor(1, 0, 0, 1);
        Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);
        viewport.apply();
        batch.setProjectionMatrix(ortCamera.combined);
        batch.begin();
        img.draw(batch);
        batch.end();
    }

    @Override
    public void dispose () {
        batch.dispose();
        img.getTexture().dispose();
    }

    @Override
    public void resize(int width, int height) {
        viewport.update(width, height, true ); // the 3rd parameter centers the view
                                                            // However, if it is centered, you cannot move the camera
    }
}
```
The code above tests different types of viewports (Extended, stretched, fit, fill, screen).
In order to use viewports, we first declare and initiate it 
```java
Viewport viewport;
...
viewport = new ScreenViewport(ortCamera); // feed it with the camera to be used. Screen does not require width height.
//or
viewport = new ExtendViewport(img.getTexture().getWidth(), img.getTexture().getHeight(),ortCamera);
``` 
In the resize part we update the viewport. In the render method, we call viewport apply. **If you use multiple viewports, you need to call viewport apply to switch between them**.
```java
viewport.update(width, height, true ); // the 3rd parameter centers the view
                                                            // However, if it is centered, you cannot move the camera
...
viewport.apply();
```
ScreenViewport output:
![](https://github.com/aspirintr/LibGDX-Exercises/blob/master/wikiImages/09.52.12.png)

ScreenViewport when the window is resized. Note that image is not stretched.
![](https://github.com/aspirintr/LibGDX-Exercises/blob/master/wikiImages/09.52.56.png)

ExtendedViewport output. Note the red bar appear on top. If you squeeze the window from bottom, this bar will appear on the left:
![](https://github.com/aspirintr/LibGDX-Exercises/blob/master/wikiImages/09.53.34.png)

StretchViewport output (see the next image to clearly see the stretching): 
![](https://github.com/aspirintr/LibGDX-Exercises/blob/master/wikiImages/09.54.07.png)

StretchViewport. The output is stretched when I resize the window:
![](https://github.com/aspirintr/LibGDX-Exercises/blob/master/wikiImages/09.54.18.png)

Fit viewport. Bars appear in both sides.
![](https://github.com/aspirintr/LibGDX-Exercises/blob/master/wikiImages/09.54.35.png)

Fill viewport crops the image if it does not fit:
![](https://github.com/aspirintr/LibGDX-Exercises/blob/master/wikiImages/09.55.13.png)