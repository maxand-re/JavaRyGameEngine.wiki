
## So now you have a screen but you might wan't to add a player to that.

so to start making your player create a java class named Player and open it and in the constructor parameters add `Engine engine` and now to create the player we must create an entity this entity will be the player to do that make a private variable `Entity entity;` in the player class and in the constructor do
```java
entity = new Entity(engine);
```
that will create the entity for the player now you can change settings of this entity
```java
entity.setPosition(new Vector2D(0, 0));
```
will set the entity position </br>
```java
entity.setWidth(100.0);
entity.setHeight(100.0);
```
will set the entity width and height </br> </br>

now you will add a module to your entity in this case we will add a simple sprite to do that do
```java
entity.addModule(new Sprite(new ImageBuilder("image path")), 1);
```
this line will add a new sprite module to the entity the image builder load the image from a local project path and the second parameter of add module will set the z-index of the module </br> </br>

now do the getter for the entity
```java
public Entity getEntity() {
    return entity;
}
```
</br>
now we will add the player to the game scene
```java
Player player = new Player(engine);
gameScene.addGameObject(player.getEntity(), 1);
```
that two line of code will create the player and add it to the scene with a z-index of 1 </br> </br>

and now if you launch the code you will have a player that can't move but we will do that soon