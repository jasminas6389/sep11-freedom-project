# Entry 2
##### 12/12/26

## Content 
I have been learning more about my freedom project tool. I'm learning functions that can help me add more complicated features to my game. Instead of only creating moving objects, I found ways to control the behavior of the object, manage different game events, and make the game more interactive.


## Some of the functions I learned

* `make()` creates an object without immediately adding it to the game. I learned that this is useful if I want to add a menu in the beginning or like labels.
* `readd()` changes the order of objects so one appears in front of another without destroying and recreating them.
* `destroyAll(tag)` removes every object that has a specific tag. This could help me remove multiple obstacles at once.
* `area(options)` allows me to customize an object's collision area. For example, I learned how `area({ scale: 0.6 }) makes the collision area smaller than the actual object.
* `z()` controls the layering of objects. I can use this to make sure backgrounds appear behind characters and important objects appear in front.
* `outline()` adds an outline around an object, which can help certain objects or text stand out.
* `doubleJump()` allows a character to jump more than once before landing.
* `offscreen()` controls what happens when an object leaves the screen such as automatically destroying it.
* `follow()` makes one object follow another. This could be useful if I want the screen to follow the player.
* `timer()` allows me to create timed events using functions like `wait()`,`loop()`, and `tween()`
* `stay()` allows certain objects to remain when switching between different scenes.
* `health()` gives characters health points and allows them to lose or regain health.
* `lifespan()` makes objects disappear after a certain amount of time.
* `state()` allows objects to have different states, like idle, attacking, or moving.
* `fadeIn()` makes objects gradually appear instead of showing up immediately.
* `mask()` controls which parts of an object are visible.
* `tile()` helps create levels using repeated tiles, like grass or water
* `agent()` allows characters to navigate around obstacles using pathfinding.

### One example I practiced was using `health()`
```js
const player = add([health(3)]);
player.hurt(1)
player.heal(1)
```
This helped me understand how I can give my player health and change it during the game. I also researched `timer()`, because I want to understand how to make events happen after a certain amount of time or repeat automatically. Another function that i found interesting was `follow()`, it could help me make the camera follow the player as they move through the game. 

## Engineering Design Process

## Skills


[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
