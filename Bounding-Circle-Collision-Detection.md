![Bounding Circles: No Collision](https://github.com/RichardMarks/Collision2D/blob/wiki/wiki/circle_no_collision.png)

![Bounding Circles: Collision](https://github.com/RichardMarks/Collision2D/blob/wiki/wiki/circle_collision.png)

You can create a bounding circle collider using the following code.
```javascript
// assume that puck is an EaselJS DisplayObject (Sprite, Container, etc...)
const bc = c2d.createCircleCollider({displayObject: puck});
```

If you want, you can override the bounding circle created for a collider by passing in the optional radius parameter.
```javascript
// assume that puck is an EaselJS DisplayObject (Sprite, Container, etc...)
// which is a 24x24 pixel circular image of a hockey puck
// but our bounding circle will be twice that size for sake of an example
const bc = c2d.createCircleCollider({displayObject: puck, radius: 48});
```

Testing collision between two bounding boxes may be performed using the `c2d.collided` function once you import the `api` or `fullAPI`.

The `fullAPI` may be imported using 
```javascript
import {fullAPI as c2d} from 'path/to/Collision2D';
```

and this exposes the function `collidedCircle` which is used to test if two bounding circles collided.

```javascript
// assume bcA and bcB are both c2d.Collider instances with the circle collider type set
if (c2d.collidedCircle(bcA, bcB)) {
  console.log(`There was a collision`);
}
```
