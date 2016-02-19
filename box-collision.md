# Bounding Box Collision Detection

In Collision2D we use Bounding Boxes for testing when two rectangular shapes collide.
![Rectangle vs Bounding Box](https://github.com/RichardMarks/Collision2D/blob/wiki/wiki/rect_vs_bbox.png)

The `fullAPI` which may be imported using 
```javascript
import {fullAPI as c2d} from 'path/to/Collision2D';
```

exposes the function `collidedBox` which is used to test if two bounding boxes collided.

```javascript
// assume bboxA and bboxB are both c2d.Collider instances with the box collider type set
if (c2d.collidedBox(bboxA, bboxB)) {
  console.log(`There was a collision`);
}
```
