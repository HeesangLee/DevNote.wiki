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
  * method naming
    * move, moveX, moveY
    * rotate, rotateX, rotateY
    * paint, paintR,paintG,paintB,paintA
 
  > 작명은 힘들어
### SpriteGameObject
Collision check를 위한 Polygon-or Also Rectangle, Circle 의 setter/getter가 필요하며 이는 [Intersector](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/math/Intersector.html).overlap method를 이용할 수 있다.

## No Physics world
* hero
* body

### 충돌 체크
1. Bodies 는 hero 와의 충돌을 체크한다. 
2. 충돌이 감지되면 hero의 event listener 에 충돌 정보를 전달한다.

### 충돌에 따른 action
1. Body top에 Hero 가 이

```java
offset = constant; //body 마다 고유의 offset 를 갖으며, 충돌시에 필요한 정보들 전달
if(hero.bottom>body.top-offset)
```
_[linkTest](https://github.com/HeesangLee/DevNote/blob/master/ball_walking.svg)_

