## Installation

The easiest way to install Collision2D is to simply clone this repository to your local machine and then copy `Collision2D.js` into your project.

You may also install Collision2D using **npm** 

using the command `npm install RichardMarks/Collision2D`

## Imports

Collision2D was designed for use in ECMAScript 6 projects, and should be able to be imported using one of the following statements.

If you installed by cloning and copying into your project then try this
```javascript
import {api as c2d} from 'path/to/Collision2D';
```

If you installed using npm then try this
```javascript
import {api as c2d} from 'com-ccpssolutions-collision2d';
```
If that doesn't work for you, let me know, so that I can update these instructions.

## Create Colliders

Before you can test if two objects collide, you need to create `Collider`s for each object. Below is a snippet of code to create a box collider type collider for two objects.

```javascript
// assuming that objA and objB are EaselJS DisplayObject instances (Container, Sprite, etc...)
const colA = c2d.createBoxCollider({displayObject: objA});
const colB = c2d.createBoxCollider({displayObject: objB});
```

There are other collider types you can create other than box colliders. 
* [[Box Collision|Bounding-Box-Collision-Detection]]
* [[Circle Collision|Bounding-Circle-Collision-Detection]]
* [[Pixel Perfect Collision|Pixel-Perfect-Collision-Detection]]

## Test Collisions

After you have created colliders, you can test if they collided using the `c2d.collided` function.

```javascript
// assume that colA and colB are `c2d.Collider` instances
if (c2d.collided(colA, colB)) {
  console.log('There was a collision');
}
```

You can test collisions between any type of collider object.