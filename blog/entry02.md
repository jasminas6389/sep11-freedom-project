# Entry 2
##### 12/12/26

## Content 
I have been learning more about my freedom project tool. I'm learning functions that can help me add more complicated features to my game. Instead of only creating moving objects, I found ways to control the behavior of the object, manage different game events, and make the game more interactive.


## Some of the functions I learned

|Code |Output|
| --- | --- |
| make()  | Creates an object without immediately adding it to the game. I learned that this is useful if I want to add a menu in the beginning or like labels |
| readd()  |Changes the order of objects so one appears in front of another without destroying and recreating them. |
| destroyAll(tag)  | Removes every object that has a specific tag. This could help me remove multiple obstacles at once.|
|  area(options) |Allows me to customize an object's collision area. For example, I learned how `area({ scale: 0.6 }) makes the collision area smaller than the actual object. |
| z()  | Controls the layering of objects. I can use this to make sure backgrounds appear behind characters and important objects appear in front.|
| outline()  |Adds an outline around an object, which can help certain objects or text stand out. |
| doubleJump()  |Allows a character to jump more than once before landing. |
| offscreen()  | Controls what happens when an object leaves the screen such as automatically destroying it.|
| follow()  |Makes one object follow another. This could be useful if I want the screen to follow the player. |
| timer()  |Allows me to create timed events using functions like `wait()`,`loop()`, and `tween()` |
| stay()  | Allows certain objects to remain when switching between different scenes. |
| health()  |Gives characters health points and allows them to lose or regain health. |
| lifespan()  | Makes objects disappear after a certain amount of time.|
| state()  | Allows objects to have different states, like idle, attacking, or moving.|
| fadeIn()  | Makes objects gradually appear instead of showing up immediately. |
|  mask() | Controls which parts of an object are visible. |
| tile()  | Helps create levels using repeated tiles, like grass or water|
| agent()  |Allows characters to navigate around obstacles using pathfinding |



## Things I practiced making

### One example I practiced was using `health()`
```js
const player = add([health(3)]);
player.hurt(1)
player.heal(1)
```
This helped me understand how I can give my player health and change it during the game. I also researched `timer()`, because I want to understand how to make events happen after a certain amount of time or repeat automatically. Another function that i found interesting was `follow()`, it could help me make the camera follow the player as they move through the game. 

### Another example I practiced was making objects move using keyboard controls. 
```js
onKeyDown("right", () => box.move(120, 0));
onKeyDown("left", () => box.move(-120, 0));
onKeyDown("up", () => box.move(0, -120));
onKeyDown("down", () => box.move(0, 120));
```
This code allows me to move a square in different directions using the arrow keys. I also experimented with `onKeyPress()` to change an object's color when I pressed the space bar and replaced a square with a green rectangle when I pressed **"S"**. 

#### Collision and area
Another thing I practiced was collision detection. I learned how `area()` and `onCollide()` work together. I created two boxes, one blue and one red, and made it so that when the blue box touched the red box, the red box disappeared. I can use this in my game to make it so when the character bumps into an obstacle the color of the obstacle will change red, and reset the character. 




## Engineering Design Process

## Skills


[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
