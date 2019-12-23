From Udacity:

Image is an umbrella term, but is usually meant to refer to a file on your computer (like a JPEG, PNG, or TIF)

A Texture is an in-memory representation of the actual rectangle of colors that make up an image. It's called a texture because, in the world of 3D graphics, a texture can be wrapped around a mesh to form a 3D object.

Finally, a sprite is an object that holds on to a texture, as well as information about where the texture should be drawn in the world.

Textures are drawn using a `SpriteBatch`, in much the same way that shapes are drawn using `ShapeRenderer`. Actually, the draw() method on `SpriteBatch` is overloaded in a very similar way to the `rect()` method on `ShapeRenderer`. Both are drawing a rectangle, but instead of drawing a rectangle of a solid color or gradient, `SpriteBatch` is drawing a rectangle containing a texture.

For more information on drawing images, refer to the Spritebatch, Textureregions, and Sprites page in the LibGDX wiki.

```java
    SpriteBatch batch;

    // TODO: Declare a Texture for the Udacity Logo
    Texture udacityLogo;
    ...
        batch = new SpriteBatch();

        // TODO: Load the Udacity logo Texture (look in android/assets)
        udacityLogo = new Texture("udacity_logo_white.png");
        batch.setProjectionMatrix(viewport.getCamera().combined);

        // TODO: Begin the sprite batch
        batch.begin();

        // TODO: First just draw the udacity logo at LOGO_SIZE in the bottom left of the screen
        // batch.draw(udacityLogo, 0, 0, LOGO_SIZE, LOGO_SIZE);

        batch.draw(udacityLogo,
                (viewport.getWorldWidth() - LOGO_SIZE) / 2, (viewport.getWorldHeight() - LOGO_SIZE) / 2,
                LOGO_SIZE, LOGO_SIZE
        );
```