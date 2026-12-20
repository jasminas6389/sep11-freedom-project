# Entry 2
##### 12/12/26

## Content 
I have been learning more about my freedom project tool, [**Kaboom.js**](https://kaboomjs.com/). I'm learning functions that can help me add more complicated features to my game. Instead of only creating moving objects, I found ways to control the behavior of the object, manage different game events, and make the game more interactive. In my [**IDE**](https://redesigned-space-succotash-69xvwgr9xwqjf4x4j.github.dev/), I keep track of everything I have been learning with my tool and all the functions I've learned. 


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

### One example 
I practiced using `health()`
```js
const player = add([health(3)]);
player.hurt(1)
player.heal(1)
```
This helped me understand how I can give my player health and change it during the game. I also researched `timer()`, because I want to understand how to make events happen after a certain amount of time or repeat automatically. Another function that i found interesting was `follow()`, it could help me make the camera follow the player as they move through the game. 

### Another example 
I practiced making objects move using keyboard controls. 
```js
onKeyDown("right", () => box.move(120, 0));
onKeyDown("left", () => box.move(-120, 0));
onKeyDown("up", () => box.move(0, -120));
onKeyDown("down", () => box.move(0, 120));
```
This code allows me to move a square in different directions using the arrow keys. I also experimented with `onKeyPress()` to change an object's color when I pressed the space bar and replaced a square with a green rectangle when I pressed **"S"**. 

#### Collision and Area
Another thing I practiced was collision detection. I learned how `area()` and `onCollide()` work together. I created two boxes, one blue and one red, and made it so that when the blue box touched the red box, the red box disappeared. I can use this in my game to make it so when the character bumps into an obstacle the color of the obstacle will change red, and reset the character. 

## Goal for winter break
My goal for winter break is to slowly start putting together my code to make it turn out into the game I want to build. I want to start combining the functions I have learned and use them to create different parts of my game. I also want to work on adding obstacles, player movement, collisions, and health so the game becomes more interactive. By the end of winter break, I want to have a basic version of my game made so I can improve it and make it better in some way.

## Engineering Design Process
Right now, we still haven't fully started making our project. We are still learning our tool, we’re focusing on getting a good understanding of the tools we’ll be using. So we will be ready when we start the actual project later. I’ve been learning everything I can from the Kaboom.js website, like how to set up the game, work with sprites, handle player input, and manage the game loop. To make sure we don't forget what we have been learning for the past month, we are writing down what we learned in our [**learning log**](https://github.com/jasminas6389/sep11-freedom-project/blob/main/tool/learning-log.md). The next step of the Engineering Design Process is for us to actually start making our game, and have an MVP then improve it to make it better. During this process, I have also been experimenting with different functions to understand how I can use them in my game. For example, I practiced using `health()` to give the player health points and `onCollide()` to make objects interact when they touch. I also researched other functions, such as `timer()` and `follow()`, that I might use in the future. Testing these functions separately helps me understand how they work before putting them all together. Even though we haven't started building the actual game yet, learning these skills now will make it easier for us when we do start. 

## Skills
* **Problem-Solving**: I practiced problem-solving by testing different functions to see how they worked. When something wouldn't work how I wanted it to, I tried different ways to fix it. I experimented with collision detection and changed how objects behaved. I used `area()` and `onCollide()` together to make one box disappear when it touched another box.. This helped me understand how to solve coding problems on my own.

* **Research** : I practiced researching by looking up functions I had not used before. For example, I wanted to figure out how to make the camera follow the player, so I researched the `follow()` function. I also looked into the `timer()` to learn how to make events happen after a certain amount of time. This helped me find new functions that I can use when building my game.

* **Creativity** : I used my creativity by thinking of different features I could add to my game. For example, I experimented with changing an object's color when I pressed the space bar and replacing a square with a green rectangle when I pressed "S." I also explored functions like doubleJump() and fadeIn() to come up with more ways to make my game interesting and fun for the character. This helped me think beyond basic player movement and make them jump around.

* **Critical Thinking**: I used my critical thinking by figuring out which functions would work best together. For example, I thought about how I could use `health()` to give my player three lives and allow the player to lose or regain health. I also thought about how `area()` and `onCollide()` could work together to make obstacles interact with the player. This helped me plan how to use different coding concepts to build my final game.


[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
