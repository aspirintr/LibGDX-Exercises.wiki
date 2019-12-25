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

## Taros! a new particle editor (2019)
I found another particle editor compatible with libgdx: https://youtu.be/aXse8XQ1IQQ  
https://github.com/rockbite/talos/releases

As of now (Dec 2019), there is no documentation of this particle editor. No tutorial about libgdx integration what so ever. It took some time for me to figure out things. Here, I will share my way of
* exporting from Taros
* importing Taros runtime library to libgdx,
* running the particle that I have created

### Running the editor
You can download Talos source code or jar file `[here](https://github.com/rockbite/talos/releases)`. I have first downloaded jar file but `java -jar talos.1.0.6.jar` gave an error about thread priority or something like that. I solved that by running the command with `-XstartOnFirstThread` option:  
* run `java -XstartOnFirstThread -jar talos.1.0.6.jar`
* Open "fire" example from File menu
* Export it as "talos.p"  
Apart from "talos.p" file we will need "fire.png" file. It can be found in the sourcecode folders. or download from [here](https://github.com/rockbite/talos/blob/c3beadba377177db6f6198367bafd9305cd6fb97/runtimes/talos-libgdx/assets/fire.p).

### Importing Talos runtime library into LibGdx
* I have downloaded and build the sourcecode of Talos. 
* The runtime library to be imported to libgdx is named talos-libgdx-0.0.1.jar and can be found at `/../talos-v.1.0.6/runtimes/talos-libgdx/build/libs/talos-libgdx-0.0.1.jar`  
(I have watched and learned importing jars from [this](https://youtu.be/KQhgIPED--A) video.)
* Now, open the libgdx project you have created. I use Android Studio.
* In Android Studio, 
    * go to File > Project Structure. 
    * Select *modules* and click the + sign at the top to add a new module. 
    * Choose *import jar module*. It will take a while to update the gradle. So wait a minute to be sure that it is added.
    * select *dependencies* and select *core* folder. Add new dependency and choose Taros library. 
Now you should be able to add library methods to your code and compile the code without an error.

### Running the particle example
* Now you should have a "talos.p" file and "[fire.png](https://github.com/rockbite/talos/blob/c3beadba377177db6f6198367bafd9305cd6fb97/runtimes/talos-libgdx/assets/fire.p) file. 
Copy those two files into android/assets folder.

As I said, there is no documentation of Talos (Not that I know of) so I have checked out demo codes in the sourcecode of Talos ([here](https://github.com/rockbite/talos/tree/master/runtimes/talos-libgdx/test/com/talosvfx/talos/runtime/test)). The following is the code that runs the Talos example:

```java
package com.mygdx.game;

import com.badlogic.gdx.ApplicationAdapter;
import com.badlogic.gdx.Gdx;
import com.badlogic.gdx.graphics.GL20;
import com.badlogic.gdx.graphics.OrthographicCamera;
import com.badlogic.gdx.graphics.Texture;
import com.badlogic.gdx.graphics.g2d.ParticleEffect;
import com.badlogic.gdx.graphics.g2d.Sprite;
import com.badlogic.gdx.graphics.g2d.SpriteBatch;
import com.badlogic.gdx.graphics.g2d.TextureAtlas;
import com.badlogic.gdx.graphics.g2d.TextureRegion;
import com.rockbite.tools.talos.runtime.ParticleEffectDescriptor;
import com.rockbite.tools.talos.runtime.ParticleEffectInstance;
import com.rockbite.tools.talos.runtime.ScopePayload;
import com.rockbite.tools.talos.runtime.assets.BaseAssetProvider;
import com.rockbite.tools.talos.runtime.render.ParticleRenderer;
import com.rockbite.tools.talos.runtime.render.SpriteBatchParticleRenderer;

public class MyParticles extends ApplicationAdapter {
	SpriteBatch batch;
	ParticleEffectInstance particleEffect;
	ParticleRenderer particleRenderer;
	ParticleEffectDescriptor particleEffectDescriptor;
	//private static ScopePayload scope = new ScopePayload();
	OrthographicCamera particleCamera;



	@Override
	public void create () {
		batch = new SpriteBatch();
		particleEffectDescriptor = new ParticleEffectDescriptor();
		TextureAtlas atlas = new TextureAtlas();
		atlas.addRegion("fire", new TextureRegion(new TextureRegion(new Texture(Gdx.files.internal("fire.png")))));
		particleEffectDescriptor.setAssetProvider(new TestAssetProvider(atlas));
		particleEffectDescriptor.load(Gdx.files.internal("talos.p"));
		particleEffect = particleEffectDescriptor.createEffectInstance();
		//particleEffect.setScope(scope);
		particleEffect.loopable = true;
		particleRenderer = new SpriteBatchParticleRenderer(batch);

		float particleCameraWidth=10f, particleCameraHeight=10f;

		particleCamera = new OrthographicCamera(particleCameraWidth,particleCameraHeight);
		particleCamera.position.set(Gdx.graphics.getWidth()/2, Gdx.graphics.getHeight()/2, 0);

	}

	@Override
	public void render () {
		Gdx.gl.glClearColor(0, 0, 0, 1);
		Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);

		particleEffect.update(Gdx.graphics.getDeltaTime());

		particleCamera.update();
		batch.setProjectionMatrix(particleCamera.combined);
		batch.begin();
		particleRenderer.render(particleEffect);
		batch.end();
	}
	
	@Override
	public void dispose () {
		batch.dispose();
	}
	@Override
	public  void resize(int width, int height){
		//particleEffect.restart();
		//particleEffect.resume();
		particleEffect.setPosition(width/2, height/2 - 4);
		particleCamera.position.set(Gdx.graphics.getWidth()/2, Gdx.graphics.getHeight()/2, 0);

	}

        // I copied the following class from the source code of Talos
	public class TestAssetProvider extends BaseAssetProvider {

		private final TextureAtlas atlas;

		public TestAssetProvider (final TextureAtlas atlas) {
			this.atlas = atlas;

			setAssetHandler(TextureRegion.class, new AssetHandler<TextureRegion>() {
				@Override
				public TextureRegion findAsset (String assetName) {
					return atlas.findRegion(assetName);
				}
			});

			setAssetHandler(Sprite.class, new AssetHandler<Sprite>() {
				@Override
				public Sprite findAsset (String assetName) {
					return atlas.createSprite(assetName);
				}
			});
		}
	}
}
```
We need 4 classes from Talos library,
1. ParticleEffectInstance
2. ParticleRenderer (which will be a SpriteBatchParticleRenderer instance)
3. ParticleEffectDescriptor
4. SpriteBatchParticleRenderer  
See the usage in the code above.

However, I had a major issue about the size of the particle. I couldn't find a way to scale the Talos particle object. So what I did is, I have created a camera which zoom in to 10x10 pixel. In this way the particle effect was visible.  
Another size related problem was, there is no method to give the size of the particle object.  
(But please bear in mind that I am pretty new to libgdx and also java and Android studio. Please update this file If you know a better way.)

![](https://github.com/aspirintr/LibGDX-Exercises/blob/master/wikiImages/00.54.10.gif)  
Figure: Taros! particle editor output file is imported and running on libGDX

## Download particles:  
https://github.com/raeleus/Particle-Park


