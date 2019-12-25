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

# Animation
```java
    private static final float EXPLOSION_FRAME_DURATION = 0.1f;
    ...
        // TODO: Set startTime using TimeUtils.nanoTime()
        startTime = TimeUtils.nanoTime();

        Array<TextureRegion> walkLoopTextures = new Array<TextureRegion>();

        // TODO: Add walk-1-right.png to walkLoopTextures
        walkLoopTextures.add(new TextureRegion(new Texture("walk-1-right.png")));

        // TODO: Add walk-2-right.png to walkLoopTextures
        walkLoopTextures.add(new TextureRegion(new Texture("walk-2-right.png")));

        // TODO: Add walk-3-right.png to walkLoopTextures
        walkLoopTextures.add(new TextureRegion(new Texture("walk-3-right.png")));

        // TODO: Initialize walkLoop with a new animation in LOOP_PINGPONG mode
        // Use WALK_LOOP_FRAME_DURATION
        walkLoop = new Animation(WALK_LOOP_FRAME_DURATION, walkLoopTextures, PlayMode.LOOP_PINGPONG);

        ...
        batch.begin();
        float elapsedTime = MathUtils.nanoToSec * (TimeUtils.nanoTime() - startTime);
        // TODO: Use getKeyFrame() to get the right frame from the walk loop
        TextureRegion walkLoopTexture = walkLoop.getKeyFrame(elapsedTime);

        drawRegionCentered(
                batch,
                walkLoopTexture,
                viewport.getWorldWidth() / 2,
                viewport.getWorldHeight() / 2
        );
        batch.end();
...
    private void drawRegionCentered(SpriteBatch batch, TextureRegion region, float x, float y) {
        batch.draw(
                region.getTexture(),
                x - region.getRegionWidth() / 2, // x of the rectangle to be drawn
                y - region.getRegionHeight() / 2, // y
                0,                                // origin x (offset)
                0,                                // origin y
                region.getRegionWidth(),          // width
                region.getRegionHeight(),         // height of the rectangle to be drawn
                1,                                // scale x
                1,                                // scale y
                0,                                // rotation
                region.getRegionX(),              // region x
                region.getRegionY(),              // region y
                region.getRegionWidth(),          // region width
                region.getRegionHeight(),
                false,                            // Flip x
                false);                           // Flip y
    }

```
# Creating Texture Atlas using TexturePacker GUI
See https://youtu.be/O0C9ZEdRfZI?t=1337
In TexturePacker GUI, 
* import all the sprites
* choose data format as libGdx,
* Algorithm => basic
* Trim => None
* Size => PoT power of 2
# Particles
See https://youtu.be/HXYqg3G5kCo
For some reason, the following method did not worked in my Mac air. Particle Editor GUI appeared but the preview window was black. But it should work in most computers.
* ~~Generate libgdx code (gdx-setup.jar) with tools selected.~~
* ~~Open "Project" view rather than "android" view. (A dropbox At the top bar)~~
* ~~Go to External Libraries -> Gradle: gdx-tools -> com.badlogic.gdx -> tools -> particle editor -> ParticleEditor~~
* ~~Right click and choose "build" for Particle Editor. A window will appear. Set "Use classpath module:" to "desktop".~~

If you could manage to export file from the particle editor, here is how you use it

```java
        ParticleEffect pe;
	@Override
	public void create () {
		batch = new SpriteBatch();
		pe = new ParticleEffect();
		pe.load(Gdx.files.internal("talos.p"), Gdx.files.internal(""));
		pe.getEmitters().first().setPosition(Gdx.graphics.getWidth()*0,Gdx.graphics.getHeight()/2);
		pe.start();
	}

	@Override
	public void render () {
                ...
		float pex = pe.getEmitters().first().getX();
		float pey = pe.getEmitters().first().getY();
		pe.getEmitters().first().setPosition(pex+5, pey);
		pe.update(Gdx.graphics.getDeltaTime());
		batch.begin();
		pe.draw(batch);
		batch.end();
		if (pe.isComplete()){
			pe.reset();
		}
	}
```
This code moves the particles from left to right.

![](https://github.com/aspirintr/LibGDX-Exercises/blob/master/wikiImages/19.48.04.png)

## Taros! particle editor
I found another particle editor compatible with libgdx: https://youtu.be/aXse8XQ1IQQ  
https://github.com/rockbite/talos/releases

As of now (Dec 2019), there is no documentation of this particle editor. No tutorial about libgdx integration what so ever. It took some time for me to figure out things. Here, I will share my way of
* exporting from Taros
* importing Taros runtime library to libgdx,
* running the particle that I have created

### Running the editor
You can download Talos source code or jar file `[here](https://github.com/rockbite/talos/releases)`. I have first downloaded jar file but `java -jar talos.1.0.6.jar` gave an error about thread priority or something like that. I solved that by running the command with `-XstartOnFirstThread` option:  
* run `java -XstartOnFirstThread -jar talos.1.0.6.jar`  


![](https://github.com/aspirintr/LibGDX-Exercises/blob/master/wikiImages/00.54.10.gif)
Figure: Taros! particle editor output file is imported and running on libGDX

## Download particles:  
https://github.com/raeleus/Particle-Park


