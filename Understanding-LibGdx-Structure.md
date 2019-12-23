In LibGdx, there are many terms, e.g, camera, viewport, screen, game, etc.

The main class in LibGdx is `ApplicationListener`. It has the following methods which are called by the game engine:

* `void	create()` Called when the Application is first created.
* `void	dispose()` Called when the Application is destroyed.
* `void	pause()` Called when the Application is paused, usually when it's not active or visible on-screen.
* `void	render()` Called when the Application should render itself.
* `void	resize(int width, int height)` Called when the Application is resized.
* `void	resume()` Called when the Application is resumed from a paused state, usually when it regains focus.

The most important one of them is `render` method. It is typically called 60 times a second. 

If you do not want to implement all the methods of `ApplicationListener` and want to use the defaults, you can use `ApplicationAdapter`. That is the difference between a `listener` and an `adapter`.

However, using ApplicationAdapter to handle all different screens such as main game screen, loading screen, menu screen, settings screen, etc. Instead, `Screen` class is used. A game might have many screens. We can switch between Screens but we need a master to that. It is called `Game` class which handles switching between screens and disposing them when necessary. Screen class has following methods:

* `void	dispose()` Called when this screen should release all resources.
* `void	hide()` Called when this screen is no longer the current screen for a Game.
* `void	pause() `
* `void	render(float delta)` Called when the screen should render itself.
* `void	resize(int width, int height) `
* `void	resume() `
* `void	show()` Called when this screen becomes the current screen for a Game.

`camera` manages how you see the world. It can move around, zoom or rotate. Viewport helps keeping the aspect ratio of the camera view.

General structure of a game is shown below:

![](https://github.com/aspirintr/LibGDX-Exercises/blob/master/wikiImages/12.50.26.png)
Figure The image is taken from Udacity course.