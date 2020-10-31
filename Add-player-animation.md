## so now you might wan't to create animation for your player

to do that you will first create a varible for the animated sprite
```java
AnimatedSprite playerAnimatedSprite = new AnimatedSprite();
```
this animated sprite will replace the `entity.addModule(new Sprite(new ImageBuilder("image path")), 1);` and you just need to replace new Sprite by your playerAnimatedSprite
```java
entity.addModule(playerAnimatedSprite);
```
now you can load the animation by two way the first you just need to make a Sprite Animation and create it with a array list of Image that you can get with the ImageBuilder, we will use the second way by doing a sprite sheet loader
```java
SpriteSheetLoader ssl = new SpriteSheetLoader("image path");
```
that will load the image now you need to set the cell size
```java
ssl.setCellSize(100, 100);
ssl.load();
```
that will set the cell size to 100 by 100 and load the sprite sheet </br> </br>

now you need to create an sprite animation and in his constructor add the sprite of the sprite sheet
```java
animation = new SpriteAnimation(ssl.getSprites());
```
now you need to set the start frame in the sprite sheet and the end frame and the tick rate
```java
runRight.setTickRate(6);
runRight.setStartIndex(0);
runRight.setEndIndex(5);
```
in this exemple the animation will start at the first image and end a the fifth image and the tick rate is that every six tick the image of animation will change </br> </br>

and now you just have to play the animation like this
```java
playerAnimatedSprite.play(animation);
```