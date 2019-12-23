
## Polling
```java
if (Gdx.input.isKeyPressed(Keys.Z)){
    ...;
}
```

## Event based
```java
public class BouncingBall extends InputAdapter {
    @Override
    public boolean keyDown(int keycode) {
        if (keycode == Keys.SPACE) {
            ...;
        }
        return true;
    }
}

    @Override
    public boolean touchDown(int screenX, int screenY, int pointer, int button) {
        Vector2 worldClick = viewport.unproject(new Vector2(screenX, screenY));
        ...
        return true;
    }

    @Override
    public boolean touchUp(int screenX, int screenY, int pointer, int button) {
        ...
        return true;
    }
```