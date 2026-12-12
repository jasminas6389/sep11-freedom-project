# Tool Learning Log

## Tool: **Kaboom/VUE**

## Project: **Game/studyguide**

---

### 10/19/26:
#### Learning Kaboom 

So we have started to learn our tool that we have picked. I picked Kaboom and now it time to learn it. I don't know where to start so first I'm going to look at some examples that are on the website.

##### Links
GitHub of Kaboom -> https://github.com/replit/kaboom?tab=readme-ov-file#notice <br>
link to playground -> (https://kaboomjs.com/play?example=add<br>

    * I made a separate file in my tools folder so I can test out some code from the website.

    * I learned "setGravity()" can be used to make the character go down from the top of your screen, and depending on what number you put it is how fast or slow it will go down the screen. 

    * There is a playground in Kaboom where there is 4 characters and each time you click run, its in a different position in the output but the code doesn't change. 

This adds a rectangle, which I think can be used as an obstacle for the game I will make.
```
add([
    pos(80, 120),
    rect(20, 40),
    outline(4),
    area(),
])
```
Adding a circle 
```
add([
    pos(80, 120),
    circle(16),
])
```

I watched a video from the channel `ourcade`, and I watched the video `5 tips for getting started with Kaboom.js`. Here are some things I learned.

**Creating game objects**
* Use `k.add()` to create objects
* Add components to decide what the object looks like and what it can do
*    `k.pos()`- where the object is
*    `k.rect()`- makes a rectangle
*    `k.spite()`- gives the object an image
*    `k.body()`- lets gravity affect the object
*    `k.solid()`- stops objects from passing through each other.
*    

**Making objects collide**
* Make a player fall using gravity
* You can create a floor for the player to land on
* Use `k.body()` to make the player fall
* Use `k.solid()` to stop the player from falling through the floor

**Adding animations**
* Learning how to load images into the game
* Use `k.loadSprite()` to load a sprite sheet (an image containing many smaller images).
* Choose which images to use for your animations
* Use `player.play("run")` to make your character run.
* Make the character face left or right
* Play the idle animation when the character stops moving.

**Creating game levels**
* Build a level using rows of letters and symbols
* You have to tell kaboom what each symbol means
* For example = could mean a floor tile
* Use `k.addLevel()` to create the level.
* Add floors, platforms, and a player.
* Make the player move left and right and jump.
* Make the camera follow the player as they move.



### 11/4/26:
* So first I made a new file in my ide called, kaboom.html, and what i made is pretty simple and basic.
* I made a blue background with grass, sun, and tree. with a pink character with eyes.
* Now i'm going to figure out how to add a body / build a body for my character.

* I made the body for the character and it looks okay.  now i'm going to try and add a hospital because for the game i want to make. the patient is going to leave the hospital and try to safely get home, and avoid obstacles.

* I like doing my code in Jsbin because i find it easier because I don't have to switch back and forth between tabs.
* So I have added my hospital and I really like how it turned out, at first I was gonna do only 4 windows but it felt empty, so then I changed the layout and I added six.

* First for the background, I used width , height, and background to put the setting, for how wide the screen is and how tall the screen is.
* Using `rect()` will make a rectangle which I used to make the grass. using "`pos()`" will tell the game where you want the position will be.
* I used "`text()`" to write the word hospital on the building, and I added a black border around the building and I liked how it looked, "`outline(2, BLACK)`". I used the position, size, and color codes to make everything look realistic.

### **Beach Scene**

#### My inspiration
I really miss the summer so, I wanted to create a relaxing scene with blue skies, ocean water, and golden sand to represent the summer. I added a sun to represent the sunny weather and a palm tree to give it a tropical vibe. I also added an umbrella because it makes it look more realistic. I made this at my beach.html file.

#### HOw I made it
##### Background
* I set the width to 2040 pixels and the height to 800 pixels. I made it bigger than my scene from before because I wanted it to fully fit my chromebook.
* I used the `background: [100, 190, 255]` to make the sky  be a light blue.
##### Sand
* I used add() to add the sand to the screen.
* Then I used `rect(2040, 830)`, to make a rectangle that stretches across the bottom, and then I used `pos(0, 370)`, to place it at the bottom of the screen.
##### Ocean
* For the ocean I also used a rectangle, `rect(2040, 235)`, and a nice ocean color, `color(30, 140, 220)`,.
* I use this to choose which colors I want. [RGB Color](https://rgbcolorpicker.com/)
##### Sun
* For the sun I used, `circle(35)`
* Then I used `pos(1200, 65)`, to place it near the top-right corner.
* Set the color to yellow using `color(255, 220, 50)`.
##### Tree
* I used `rect(25, 110)` to create the tree trunk.
* I used  `pos(100, 440)`  to position the trunk, then I used `color(140, 90, 45)` to make it brown.

* Then I used, `circle(45)` to create the palm tree's leaves. Then after I used `pos(112, 420)`, to put the leaves on top of the tree trunk.


   * While doing this I came across an issue because in the code I first put the top of the tree and then I put the body of the tree. Which made the tree look weird, because you could see the body of the tree on top of the leaves.

   * Then after I realized that in JavaScript  the order you put things matter. So I switched it up and put the body of the tree first then the leaves.
  
##### Umbrella
* I used `circle(45)` to create the top of the umbrella.

   * Then I used  `pos(330, 440)`, to put it on top of the sand.
* I made the color pink using `color(5, 80, 100)`
* I used rect(8, 75) to create the umbrella pole.
   *  I set the position to `pos(326, 480)`, for it to be right on top of the sand and look like an umbrella while touching the top.

I also wanted to add a person because there were people on the beach, so I copied and pasted my character I had made in my learning-kaboom.html file, and I really like how it turned out. The next steps for learning more about my tool will be trying new codes to see what else I can make and maybe watch more videos and build more complicated things.


##### What I practiced

|Code |Output|
| --- | --- |
|  add() | adds objects to the screen|
|  rect() | makes a rectangle|
|  circle() | makes a circle|
|  pos() | controls the position|
|  color() | changing colors|
|  text() | adds words to the screen|

### 11/21/26


*  I learned how to make things move when I press keys on the keyboard. Kaboom has functions like `onKeyDown()` and `onKeyPress()` that can detect when you press or hold down a key. This is how games let you control your character.

Here is the code. 
```js
kaboom();

const box = add([
  rect(50, 50),
  pos(100, 100),
  color(0, 5, 0),
]);

onKeyDown("right", () => box.move(120, 0));
onKeyDown("left", () => box.move(-120, 0));
onKeyDown("up", () => box.move(0, -120));
onKeyDown("down", () => box.move(0, 120));
```

**Meanings of Code**


* `() => {}` = a small, quick function.

* The parentheses `()` mean “no inputs.”

* The arrow `=>` means “do this next.”

* The braces `{}` hold the code you want to run.


*  I learned how to change the shape or color of an object when I press a certain key. I already knew how to move my square with the arrow keys, but now I wanted to make it react in other ways too.


```js

onKeyPress("space", () => {
  box.color = rgb(5, 0, 0);
});
```
The blue color box to become red once the spacebar is pressed

```js
onKeyPress("s", () => {
  destroy(box);
  box = add([
    rect(80, 20),
    pos(100, 100),
    color(0, 255, 0),
  ]);
});
```

When I press “S”, the old square gets removed and a new green rectangle appears.


* You can scale and rotate objects in Kaboom using the `scale()` and `rotate()` functions. These let you change the size and orientation of an object.

* `scale(factor)` changes the size of the object. For example, scale(2) makes the object twice as big.

* `rotate(angle)` rotates the object by a specified number of degrees. For instance, `rotate(45)` turns the object 45 degrees.

* Both of these functions let you modify the appearance of your game objects without changing their basic structure.

* I made a sqaure using, scale() and rotate():

``` js
kaboom();

add([
  rect(50, 50),
  pos(100, 100),
  color(255, 0, 0),
  scale(2),
  rotate(45),
]);

```
* I created a red square with these components:

* `scale(2)` makes it twice as big.

* `rotate(45)` rotates it 45 degrees.


When I ran the code, I saw a red square that was bigger and tilted at an angle.

Then: 
* I experimented with different numbers to see how they affected the object:

* Changed the scale to `scale(0.5)` to make the square smaller.

* Used `rotate(90)` to rotate it by 90 degrees.

* Played with `scale(3)` to make it three times as big.

I learned that: 
* Scaling: If you increase the scale value, the object gets larger; if you decrease it, the object shrinks.

* Rotating: You can make the object face different directions by changing the rotate angle. Positive numbers rotate clockwise, and negative numbers rotate counterclockwise.


* The `area()` function defines the collision area of an object. It makes the object interact with other objects in the game world by detecting collisions and overlaps. 

* Without `area()`, the object won't react to anything, even if it touches another object.

**Key Uses:**

- Collision detection: To check if the object touches another.

- Click detection: You can detect mouse clicks on the object.

- Overlap detection: Detects if two objects are overlapping.


``` js
let box = add([
  rect(40, 40),      // Creates a 40x40px rectangle
  pos(100, 100),     // Position: (100, 100)
  color(0, 0, 255),  // Color: Blue
  area(),            // Adds collision detection (hitbox)
]);
```

This box will respond to things like mouse clicks or collisions with other objects that also have `area()`.


The `body()` function gives the object physics properties. It applies gravity to the object and allows it to react to forces (like jumping or falling). You need `body()` for the object to behave like a physical entity in the game world.

**Key Uses:**
- Gravity: Makes the object fall naturally.

- Movement: You can apply velocity and forces to the object.

- Collision with the ground: Stops the object from passing through the floor.

Example:

``` js
let player = add([
  rect(40, 40),      // Creates a 40x40px rectangle
  pos(100, 100),     // Position: (100, 100)
  color(0, 255, 0),  // Color: Green
  area(),            // Collision detection enabled
  body(),            // Enables gravity (the object will fall)
]);
```

With `body()`, the object will now fall due to gravity. If you want to make it jump, you can use methods like `jump()` and isGrounded().

### 11/28/26
**What is anchor in Kaboom.js?**

The anchor property in Kaboom.js defines how an object is positioned relative to its own size. By default, objects are anchored at the top-left corner, but you can change the anchor to place the object in a different part of its bounding box.

Think of the anchor as a pivot point. The anchor tells Kaboom where to "start" from when positioning an object.

Key Uses:

- Control where an object’s position is calculated from.

- Change how objects rotate or scale in relation to their position.

- Make objects align with each other in a specific way (ex: centering them on a point).

The anchor can be set to any of the following values:

`anchor("left")`: Anchor the object to its left edge.

`anchor("center")`: Anchor the object to its center.

`anchor("right")`: Anchor the object to its right edge.

`anchor("top")`: Anchor the object to its top edge.

`anchor("bottom")`: Anchor the object to its bottom edge.

`anchor("topleft")` (default): Anchor the object to its top-left corner.

`anchor("topright")`: Anchor the object to its top-right corner.

`anchor("bottomleft")`: Anchor the object to its bottom-left corner.

`anchor("bottomright")`: Anchor the object to its bottom-right corner.

Example: 
How the Anchor works
``` js
let box1 = add([
  rect(40, 40),    // A 40x40px rectangle
  pos(100, 100),   // Starting position at (100, 100)
  color(0, 0, 255),// Blue color
  anchor("center") // Anchoring the box to its center
]);

let box2 = add([
  rect(40, 40),    // A 40x40px rectangle
  pos(200, 100),   // Starting position at (200, 100)
  color(255, 0, 0),// Red color
  anchor("topright") // Anchoring the box to its top-right corner
]);
```
What Happens:

- box1 is anchored at its center, meaning the position (100, 100) is at the center of the box.

- box2 is anchored at its top-right corner, so its position (200, 100) is the top-right corner of the box.

If you move the object around, the position (100, 100) for box1 means its center will be at that point, while for box2, the top-right corner will be at (200, 100).

#### `onCollide()`
`onCollide()` is an event listener that runs a callback function when an object of a certain tag collides with another object of a different tag. The function is triggered when two objects come into contact, and you can specify what should happen when the collision occurs.


``` js
onCollide(tag1, tag2, callback)
```

- tag1: The first tag (or group) of the object that will trigger the collision detection. You can use a string to identify the object or group (e.g., "player", "enemy").

- tag2: The second tag (or group) of the object you want to check collisions with.

- callback: A function that runs when the two objects collide.

Example:
``` js
// Create the player object
let player = add([
  rect(40, 40),       // 40x40px rectangle
  pos(100, 100),      // Position (100, 100)
  color(0, 255, 0),   // Green color
  area(),             // Enable collision detection
  "player",           // Tag the object as "player"
]);

// Create the enemy object
let enemy = add([
  rect(40, 40),       // 40x40px rectangle
  pos(200, 100),      // Position (200, 100)
  color(255, 0, 0),   // Red color
  area(),             // Enable collision detection
  "enemy",            // Tag the object as "enemy"
]);

// Detect collision between player and enemy
onCollide("player", "enemy", () {
  // Actions that happen when the player collides with the enemy
  player.color = rgb(255, 255, 0); // Change player color to yellow
  destroy(enemy);                   // Destroy the enemy on collision
});
```

**What Happens:**

- Both the player and enemy objects have `area()` for collision detection.

- The player is tagged as "player", and the enemy is tagged as "enemy".

- When the player collides with the enemy, the `onCollide()` function is triggered.

- Inside the callback:  The player's color changes to yellow and the enemy is destroyed.

**What I Made**

``` js
    kaboom();

    // Create a blue box (player)
    const box1 = add([
      rect(50, 50),
      pos(100, 100),
      color(0, 0, 255),
      area(),  // Enable collision detection
      "box1"   // Tag it for identification
    ]);

    // Create a red box (enemy)
    const box2 = add([
      rect(50, 50),
      pos(300, 100),
      color(255, 0, 0),
      area(),  // Enable collision detection
      "box2"   // Tag it for identification
    ]);

    // Player movement: Arrow keys
    onKeyDown("right", ()  box1.move(120, 0));   // Move right
    onKeyDown("left", ()  box1.move(-120, 0));   // Move left
    onKeyDown("up", ()  box1.move(0, -120));     // Move up
    onKeyDown("down", () => box1.move(0, 120));    // Move down

    // Detect collision between the blue box (box1) and the red box (box2)
    onCollide("box1", "box2", () => {
      destroy(box2); // Destroy the red box (box2) when the blue box (box1) touches it
    });
```

**Summary**
- Blue Box (box1): I can move it around the screen using the arrow keys.

- Red Box (box2): This box sits at a fixed position, and when the blue box touches it, the red box disappears.

- Collision Detection: The red box gets destroyed as soon as the blue box collides with it.

- This creates a simple game mechanic where the player (blue box) moves around and destroys the enemy (red box) by touching it.

1. `make()`
- Why it's needed: To create an object but not add it to the scene immediately. This is useful when you want to prepare something, like a UI element or an enemy, before it appears in the game.

``` js
// Prepare a label object but don't add it yet
const label = make([
  text("Game Over", { size: 32 }),  // Create a text component for the label
]);

// Later, add it to the scene when the game is over
add([
  rect(200, 50),  // Create a rectangle for background
  pos(100, 100),  // Position of the label
  color(255, 0, 0), // Red color
  children(label),  // Add the label as a child of this rectangle
]);
```
**Why use `make()`?:**

You might want to build this label only when the game is over, but not before. make() lets you create the label and wait until the right moment to add it to the scene.


2. `readd(obj)`

Why it's needed: You need to reorder objects, making one appear on top of the other without triggering any add or destroy events. This is useful for stacking objects (like sprites) or controlling their z-order.

Example:

``` js
// Create two beans that overlap
const greenBean = add([
  sprite("bean"),
  pos(200, 140),
  color(0, 255, 0),  // Green color
  area(),
]);

const purpleBean = add([
  sprite("bean"),
  pos(230, 140),
  color(255, 0, 255),  // Purple color
  area(),
]);

// Switch stacking order when clicked
greenBean.onClick(() => {
  readd(purpleBean);  // Bring purpleBean to the top
});

purpleBean.onClick(() => {
  readd(greenBean);  // Bring greenBean to the top
});

```

**Why use `readd()`?**

Without readd(), if you removed and re-added the beans, you would trigger "add" or "destroy" events, which might interfere with game logic. readd() lets you just change the order without extra side effects, like event handling.

`destroyAll(tag)`

Why it's needed: To remove all objects with a specific tag from the scene. This is useful for quickly cleaning up a group of objects, like removing all enemies or bombs after an explosion or clearing all projectiles after a round ends.

**Example:**

You have bombs that explode, and after the explosion, you want to remove all bombs from the scene:

``` js
// Create several bombs
const bomb1 = add([
  sprite("bomb"),
  pos(100, 200),
  tag("bomb"),  // Tag this as a bomb
]);

const bomb2 = add([
  sprite("bomb"),
  pos(200, 200),
  tag("bomb"),  // Tag this as a bomb
]);

// When you click on any bomb, destroy all bombs
onClick("bomb", () => {
  destroyAll("bomb");  // Remove all bombs from the sceneF
});
```

**Why use destroyAll()?**

This is an efficient way to remove all bombs at once, rather than manually destroying each one. It’s especially useful if there are many objects with the same tag (e.g., enemies, bullets, etc.).


`uvquad(w, h)` → UVQuadComp

**What it does:** Basically, this is like drawing a full-screen rectangle and then adding some cool visual effects (shaders) to it. Think of it like a canvas for your effects.

**What you can do:**

- Make the screen have a crazy effect, like a spiral or wavy distortion.
-Use it to add effects to a quad or background.

Example: Fullscreen Spiral Effect

``` js
add([
    uvquad(width(), height()),  // Make the quad the same size as the screen
    shader("spiral"),  // Apply the spiral effect to the quad
])

```
What happens here:
- You’ve got a quad that fills the screen.
- It looks like a spiral is spinning in the background!

`area()` → AreaComp

**What it does:** This adds collisions to your objects, so you can detect when something hits something else. It’s like a force field around your object that says, “Hey, I’m here, and I’m ready to interact!”

**What you can do:**

- Make the player bounce off walls.
- Detect when a player hits an enemy or an object, and then do something about it.

Example 1: Player Dies When Hitting a Tree
``` js
const player = add([
    sprite("bean"),
    area(),  // Make the bean able to collide with other stuff
])

player.onCollide("tree", () => {
    destroy(player)  // Destroy player when it touches a tree
    go("lose")  // Show "lose" scene after death
})
```

What happens here:
- The player (bean) dies when it touches a tree.
- After that, it switches to a "lose" screen.

Example 2: Increase Score on Collision
``` js
player.onUpdate(() => {
    if (player.isColliding(enemy)) {
        score += 1  // Add to score if player touches an enemy
    }
})
```
**What happens here:**  Every time the player hits an enemy, the score goes up.

`area(options)` → AreaComp

**What it does:** This is like the previous one, but now you can customize how the collision area looks. You can make it bigger, smaller, or even change its shape!

**What you can do:**

- Make the player’s hitbox smaller than their sprite (so it’s more forgiving when they’re close to walls).
- Use a triangle or other weird shapes for collisions instead of just a box.

Example 1: Smaller Collision Area
``` js
add([
    sprite("flower"),
    area({ scale: 0.6 }),  // Make the collision area smaller (60% of the sprite)
    anchor("center"),  // Anchor the sprite from its center
])
```

**What happens here:** The flower’s collision area is smaller than the sprite. It’s like the sprite has a smaller hitbox.

Example 2: Custom Polygon Collision
``` js
add([
    sprite("bean"),
    area({ shape: new Polygon([vec2(0), vec2(100), vec2(-100, 100)]) }),  // Make the collision a triangle
])
```

**What happens here:** The bean has a triangle-shaped collider instead of a box. Super useful if your sprite is a weird shape!

`uvquad(w, h)` → UVQuadComp

**What it does:** Basically, this is like drawing a full-screen rectangle and then adding some cool visual effects (shaders) to it. Think of it like a canvas for your effects.

**What you can do:**

- Make the screen have a crazy effect, like a spiral or wavy distortion.
-Use it to add effects to a quad or background.

### 12/5/26

Fullscreen Spiral Effect

``` js
add([
    uvquad(width(), height()),  // Make the quad the same size as the screen
    shader("spiral"),  // Apply the spiral effect to the quad
])

```
What happens here:
- You’ve got a quad that fills the screen.
- It looks like a spiral is spinning in the background!

`area()` → AreaComp

**What it does:** This adds collisions to your objects, so you can detect when something hits something else. It’s like a force field around your object that says, “Hey, I’m here, and I’m ready to interact!”

**What you can do:**

- Make the player bounce off walls.
- Detect when a player hits an enemy or an object, and then do something about it.

Example 1: Player Dies When Hitting a Tree
``` js
const player = add([
    sprite("bean"),
    area(),  // Make the bean able to collide with other stuff
])

player.onCollide("tree", () => {
    destroy(player)  // Destroy player when it touches a tree
    go("lose")  // Show "lose" scene after death
})
```

What happens here:
- The player (bean) dies when it touches a tree.
- After that, it switches to a "lose" screen.

Example 2: Increase Score on Collision
``` js
player.onUpdate(() => {
    if (player.isColliding(enemy)) {
        score += 1  // Add to score if player touches an enemy
    }
})
```
**What happens here:**  Every time the player hits an enemy, the score goes up.

`area(options)` → AreaComp

**What it does:** This is like the previous one, but now you can customize how the collision area looks. You can make it bigger, smaller, or even change its shape!

**What you can do:**

- Make the player’s hitbox smaller than their sprite (so it’s more forgiving when they’re close to walls).
- Use a triangle or other weird shapes for collisions instead of just a box.

Example 1: Smaller Collision Area
``` js
add([
    sprite("flower"),
    area({ scale: 0.6 }),  // Make the collision area smaller (60% of the sprite)
    anchor("center"),  // Anchor the sprite from its center
])
```

**What happens here:** The flower’s collision area is smaller than the sprite. It’s like the sprite has a smaller hitbox.

Example 2: Custom Polygon Collision
``` js
add([
    sprite("bean"),
    area({ shape: new Polygon([vec2(0), vec2(100), vec2(-100, 100)]) }),  // Make the collision a triangle
])
```

**What happens here:** The bean has a triangle-shaped collider instead of a box. It is super duper useful if the sprite is a weird looking shape.


`anchor(o)` → AnchorComp

**What it does:** This sets the anchor point of the object. This is like saying, “Where do I want my object to rotate from?” It’s the point in the object where everything happens (rotation, scaling, etc.).

**What you can do:**

- Make the object rotate from its center instead of the top-left corner.
- Position things like text or UI elements in the center of the screen.

Example 1: Rotating From Center
```
add([
    rect(40, 10),  // Create a rectangle (40x10)
    rotate(45),  // Rotate by 45 degrees
    anchor("center"),  // Rotate it from its center
])
```
**What happens here:** The rectangle rotates from the center. If you didn’t set the anchor to "center", it would rotate from the top-left corner.

Example 2: Center UI Text
```
add([
    text("Score: 0"),
    pos(width() / 2, height() / 2),  // Center the text in the middle of the screen
    anchor("center"),  // Anchor the text to the center of the screen
])
```
**What happens here:** The score text is centered in the middle of the screen, no matter the screen size.

`z(n)` → ZComp

**What it does:** This controls the layering of objects. Objects with a higher z value get drawn on top of objects with a lower z value. It’s like stacking cards — the higher you go, the closer to the top of the stack!

**What you can do:**

- Make sure UI elements (like score) are always on top.
- Control the order of things being drawn, like a background, then enemies, then player, etc.

Example: Cloud Above Everything
``` js
add([
    sprite("cloud"),
    z(100),  // Make sure the cloud is on top of other things
])
```

**What happens here:** The cloud is drawn above everything else that has a lower z value. So it’ll always appear on top!

`outline(width?, color?)` → OutlineComp

**What it does:** This adds a border (outline) around an object to make it stand out. You can set the outline to any color or size you want!

**What you can do:**

- Make objects pop out more visually.
- Create glowing or neon effects by using bright colors.

Example: Text with Outline
``` js
add([
    text("hello"),
    outline(4, rgb(0, 0, 0)),  // Black outline with a width of 4px
])
```

**What happens here:**  The text “hello” has a black outline around it, making it easier to see.

`body(options?)` → BodyComp

**What it does:** This adds physics to your object, like gravity, jumping, and collisions. It makes the object fall, jump, and interact with other objects physically.

**What you can do:**
- Add jumping to your player.
- Make objects affected by gravity (fall to the ground).

Example: Player Jumping
``` js
const bean = add([
    sprite("bean"),
    pos(),  // Position the player
    area(),  // Enable collision detection
    body(),  // Add gravity and physics
])

onKeyPress("space", () => {
    if (bean.isGrounded()) {  // Check if bean is on the ground
        bean.jump()  // Make the player jump
    }
})
```
**What happens here:** The bean can jump when you press the space bar, but only if it’s standing on the ground!



`doubleJump(numJumps?)` → DoubleJumpComp

**What it does:** This lets your player double jump — jump once in the air and then again before hitting the ground.

**What you can do:**

- Make the player’s jump mechanic more fun and dynamic.
- Control the number of mid-air jumps.

Example: Double Jump
``` js
add([
    sprite("bean"),
    pos(),
    area(),
    body(),
    doubleJump(2),  // Allow the player to jump twice
])
```

**What happens here:**  The bean can jump twice in mid-air before it has to touch the ground.

`move(direction, speed)` → EmptyComp

**What it does:** Makes an object move constantly in a given direction at a certain speed. This is perfect for things like bullets, enemies, or any object that needs to move automatically.

**What you can do:**
- Make bullets fly straight at an enemy.
- Make an enemy move toward the player.

Example: Bullet Firing at Enemy
``` js
add([
    sprite("bullet"),
    pos(player.pos),  // Start the bullet at the player's position
    move(player.pos.angle(enemy.pos), 1200),  // Move towards the enemy at speed 1200
    offscreen({ destroy: true }),  // Destroy the bullet when it leaves the screen
])
```

**What happens here:** A bullet is fired from the player and moves towards the enemy at speed 1200. It disappears when it goes off-screen.


`offscreen(options?)` → OffScreenComp

**What it does:** Defines what happens when an object goes off the screen. You can have it destroyed, reset, or do something else.

**What you can do:**

- Automatically remove bullets or objects once they leave the screen.
- Keep the game from being cluttered with off-screen objects.

Example: Destroy Bullet Off-Screen
``` js
add([
    sprite("bullet"),
    offscreen({ destroy: true }),  // Destroy the bullet once it leaves the screen
])
```

**What happens here:** The bullet is destroyed as soon as it goes off the screen, so it doesn’t stay around forever.


 `follow(obj: GameObj | null, offset?: Vec2) => FollowComp`

#### **What It Does:**
This function makes one object follow another in your game. So like, if you want a camera to follow the player’s character, you’d use this. You can also set an **offset** if you want the follower object to be a little bit to the side or above the target.

#### **Parameters:**

- **`obj: GameObj | null`**:
  - This is the thing your object will follow (like another character or object). If you pass `null`, it means the object won’t follow anyone anymore.

- **`offset?: Vec2`** (optional):
  - This is like a "shift" in position. If you want the camera to follow the player but be higher or to the side, you can set this offset.

#### **How to Use It:**

```javascript
// Let's say we have a player and a camera:

const player = new GameObj(); // The player character
const camera = new GameObj(); // The camera

// Camera follows the player, 50 units above:
camera.follow(player, { x: 0, y: -50 });
```


`timer()` => TimerComp

#### What It Does:
The `timer()` function lets you control timed events for your game objects. You can make things happen after a delay, or repeat actions at set intervals. It also allows you to animate objects and smoothly change their properties over time.

#### Here's what it lets you do:
- **`wait()`**:
  Make something happen after waiting for a certain amount of time (e.g., after 2 seconds).
- **`loop()`**:
  Perform an action repeatedly at a set interval (e.g., every 0.5 seconds).
- **`tween()`**:
  Smoothly move or change an object's properties (e.g., moving a character or fading something in or out).

**EXAMPLE**:
``` js
  // Wait 2 seconds before doing something
obj.wait(2, () => console.log("2 seconds passed!"));

// Repeat every 0.5 seconds
obj.loop(0.5, () => console.log("This happens every 0.5 seconds"));
```

### 12/7/26

 `stay(scenesToStay?: string[])` => StayComp

#### What It Does:
The `stay()` function ensures that an object doesn’t get destroyed when switching scenes. Normally, when you change a scene (e.g., going from the main menu to gameplay), everything gets wiped out. But if you want certain objects (like explosions or UI elements) to persist, you use `stay()`.

You can also specify which scenes the object should remain in. If you don’t provide any scenes, it will stay through all scenes.

**EXAMPLE**:
``` js
add([sprite("explosion"), stay()]);
```

 `health(hp: number, maxHP?: number)` => HealthComp

#### What It Does:
The `health()` function lets you add health to your objects (like a player). You can set the starting health and the maximum health, and then the health can decrease or increase when interacting with other objects. If the health reaches 0, you can trigger a death event (e.g., ending the game).

### Here's what it does:
- **`hurt()`**:
  Decreases health (e.g., when an enemy hits the player).
- **`heal()`**:
  Increases health (e.g., when the player picks up a health pack).
- **`on()`**:
  Allows you to listen for events like getting hurt or dying to trigger other actions (e.g., playing a sound or switching scenes).

**EXAMPLE**:
``` js
const player = add([health(3)]);

// Hurt the player by 1 health
player.hurt(1);

// Heal the player by 1 health
player.heal(1);
```

### 12/12/26

`lifespan(time: number, options?: LifespanCompOpt)` => EmptyComp

#### What It Does:
The `lifespan()` function makes a game object disappear after a set amount of time. You can also add cool effects like fading before it vanishes.

- **`time`**:
  How long the object stays around before it’s destroyed.
- **`options`**:
  Extra options for effects, like making the object fade out before it disappears.

**EXAMPLE**:

``` js
  // Create an explosion that lasts 1 second and fades away in the last 0.5 seconds
add([
  sprite("explosion", { anim: "burst" }),  // Explosion animation
  lifespan(1, { fade: 0.5 })               // Destroy after 1 second, fade out in last 0.5 seconds
]);
```

**`state()`**

**What it does:**
This function is like setting up rules for how your object changes behavior. You can have it in different states like "`idle`", "`attack`", or "`move`". It also lets you define what happens when you switch from one state to another.

**How it works:**
You tell it what states the object can be in, and what happens when it switches between them. Like if a character is `idle`, you can make it go to `attack`, and then after that, it can go to `move`.

**Example:**
``` js
state("idle", ["idle", "attack", "move"], {
    "idle": "attack",  // Idle goes to attack
    "attack": "move",  // Attack goes to move
    "move": "idle",    // Move goes back to idle
});
```

**`state()`**

**What it does:**
This function is like setting up rules for how your object changes behavior. You can have it in different states like "`idle`", "`attack`", or "`move`". It also lets you define what happens when you switch from one state to another.

**How it works:**
You tell it what states the object can be in, and what happens when it switches between them. Like if a character is `idle`, you can make it go to `attack`, and then after that, it can go to `move`.

**Example:**
``` js
state("idle", ["idle", "attack", "move"], {
    "idle": "attack",  // Idle goes to attack
    "attack": "move",  // Attack goes to move
    "move": "idle",    // Move goes back to idle
});
```


`fadeIn(time: number)` => Comp

**What it does:**
It makes your object `fade` in from invisible to visible over a certain time (in seconds). Super useful for smooth effects when something first appears in the game.

**How it works:**
If you add this to an object, it'll gradually become visible over the time you set. For example, if you set it to 2 seconds, the object will slowly fade into view.

**Example**:
``` js
fadeIn(2);  // Fades in over 2 seconds
```

`mask(maskType?: Mask)` => MaskComp

**What it does:**
This is like putting a mask on your object to hide parts of it. You can make it show only within certain shapes, like a circle or rectangle.

**How it works:**
When you apply a mask, only the area inside the mask is visible. If you use a circular mask, the object looks like it’s inside a circle, and the rest is hidden.

**Example:**
``` js
mask();  // Applies a basic shape mask (probably rectangle or circle)

```

`tile(opt: TileCompOpt)` => TileComp

**What it does:**
This is for tile-based games. It lets you add individual tiles (like grass, water, etc.) to the game. It’s perfect for building levels in a grid format.

**How it works:**
Each tile is like a small piece of a bigger map. You place tiles based on their position and size. It helps you create game maps with repeated elements, like a forest or dungeon.

**Example:**
``` js
tile({ sprite: "grass", pos: vec2(0, 0), width: 32, height: 32 });
```

`agent(opt?: AgentCompOpt)`

**What it does:**
An agent is like a little AI that can move around your game world. It can navigate through tile maps, find paths, and avoid obstacles. It’s perfect for enemies or NPCs that need to walk around by themselves.

**How it works:**
You give it the ability to move, and it will use pathfinding to figure out how to get around. You can also set its speed and make it smart enough to avoid things in the way.

**Example:**
``` js
agent({ speed: 100, pathfinding: true });  // Adds an agent that moves and avoids obstacles
```


`on(event: string, tag: Tag, action: (obj: GameObj, args: ...) => void) => EventController`

**What it does:**
This function registers a custom event that triggers for any game object with a specific tag when that event happens. For example, you could make a bomb explode when it hits the ground.

**How it works:**
You define the event (like "ground"), pick a tag (like "bomb"), and create a callback that gets triggered when the event occurs for the tagged object. The callback lets you control what happens when the event triggers.

Example:
```js
on("ground", "bomb", (bomb) => {
    destroy(bomb); // Destroy the bomb when it hits the ground
    addKaboom(bomb.pos); // Create an explosion at the bomb's position
});
```

In this case, whenever a bomb hits the ground, it’s destroyed, and an explosion is triggered where the bomb was.


`on(event: string, action: (message, posX, posY) => void) => EventController`

-------------------------------------------------------------------------------------------------------------------------------------

**What it does:**
This sets up a custom event that can display a message at a specific position. It’s great for things like showing text or dialogues in your game.

**How it works:**
You create an event (e.g., “talk”) and pass in a message with coordinates. When the event is triggered, the message will be displayed at those coordinates.

Example:
```js
on("talk", (message, posX, posY) => {
    add([text(message), pos(posX, posY - 100)]); // Display the message above the NPC
});

onKeyPress("space", () => {
    npc.trigger("talk", "Hello World!", npc.pos.x, npc.pos.y); // Trigger "talk" when space is pressed
});
```

When you press the spacebar, the NPC will say "Hello World!" at its position.




<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->

