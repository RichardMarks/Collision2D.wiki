You probably have wondered how you can accurately detect collisions between objects that are not rectangular or circular in shape. 

![Alpha Intro](https://github.com/RichardMarks/Collision2D/blob/wiki/wiki/alpha_intro.png)

You may have thought to just try bounding boxes or bounding circles anyway.

![Alpha Intro2](https://github.com/RichardMarks/Collision2D/blob/wiki/wiki/alpha_intro2.png)

Enter the solution. Using pixel perfect collision, or alpha-pixel testing to be more accurate.

![Alpha Detail](https://github.com/RichardMarks/Collision2D/blob/wiki/wiki/alpha_detail.png)

The process of testing the pixels is pretty simple as the image below depicts.

![Alpha Detail2](https://github.com/RichardMarks/Collision2D/blob/wiki/wiki/alpha_detail2.png)

Okay, that is all fine and good, but where do we get the pixel data from?

We render the objects to an off-screen canvas and then use the `getImageData` method from the `CanvasRenderingContext2D` object obtained from the canvas to get an `ImageData` object which is then used for all this pixel testing goodness. 

Sounds like a lot of work? That's okay because Collision2D handles this stuff for you. All you need to do is create an alpha collider and you are good to go.

You can create an alpha collider using the following code.
```javascript
// assume that star is an EaselJS DisplayObject (Sprite, Container, etc...)
const coll = c2d.createAlphaCollider({displayObject: star});
```

Testing collision between two colliders may be performed using the `c2d.collided` function once you import the `api` or `fullAPI`.

The `fullAPI` may be imported using 
```javascript
import {fullAPI as c2d} from 'path/to/Collision2D';
```

and this exposes the function `collidedAlpha` which is used to test if two objects collided using the pixel perfect method we have described above.

```javascript
// assume collA and collB are both c2d.Collider instances with the alpha collider type set
if (c2d.collidedAlpha(collA, collB)) {
  console.log(`There was a collision`);
}
```
