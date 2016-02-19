In Collision2D we use Bounding Boxes for testing when two rectangular shapes collide.

![Rectangle vs Bounding Box](https://github.com/RichardMarks/Collision2D/blob/wiki/wiki/rect_vs_bbox.png)

You can create a bounding box collider using the following code.
```javascript
// assume that block is an EaselJS DisplayObject (Sprite, Container, etc...)
const bbox = c2d.createBoxCollider({displayObject: block});
```

If you want, you can override the bounding box created for a collider by passing in the optional width and height parameters.
```javascript
// assume that block is an EaselJS DisplayObject (Sprite, Container, etc...)
// which is 24x32 pixel in size
// but our bounding box will be twice that size for sake of an example
const bbox = c2d.createBoxCollider({displayObject: block, width: 48, height: 64});
```

Testing collision between two bounding boxes may be performed using the `c2d.collided` function once you import the `api` or `fullAPI`.

The `fullAPI` may be imported using 
```javascript
import {fullAPI as c2d} from 'path/to/Collision2D';
```

and this exposes the function `collidedBox` which is used to test if two bounding boxes collided.

```javascript
// assume bboxA and bboxB are both c2d.Collider instances with the box collider type set
if (c2d.collidedBox(bboxA, bboxB)) {
  console.log(`There was a collision`);
}
```
