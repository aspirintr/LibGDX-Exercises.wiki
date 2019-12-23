```java
shape_renderer = new ShapeRenderer();
...
shape_renderer.begin(ShapeRenderer.ShapeType.Point);
shape_renderer.setColor(1,0,0,1);
shape_renderer.point(100,100,0);
shape_renderer.point(101,100,0);
shape_renderer.setColor(0,0,0,1);
shape_renderer.point(100,103,0);
shape_renderer.end();
...
shape_renderer.dispose();
```