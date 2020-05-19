# HsLibGdxLibrary
## GameObject, SpriteGameObj, TextureGameObj and more
### Class
* GameObject implements Renderable, IMotionScale, IGestureInput
* SpriteGameObj extends GameObject  
* TextureGameObj extends GameObject  

### Interface
* IGestureInput
* Renderable
* IMotionScale
	* Motion 
		* move
		* rotate
	* Scale
		* scale
	* Color
		* colorR
		* colorG
		* colorB
		* transparent
### SpriteGameObject
Collision check를 위한 Polygon-or Also Rectangle, Circle 의 setter/getter가 필요하며 이는 [Intersector](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/math/Intersector.html).overlap method를 이용할 수 있다.

## No Physics world

