![Alpha Intro](https://github.com/RichardMarks/Collision2D/blob/wiki/wiki/alpha_intro.png)

![Alpha Intro2](https://github.com/RichardMarks/Collision2D/blob/wiki/wiki/alpha_intro2.png)

![Alpha Detail](https://github.com/RichardMarks/Collision2D/blob/wiki/wiki/alpha_detail.png)

![Alpha Detail2](https://github.com/RichardMarks/Collision2D/blob/wiki/wiki/alpha_detail2.png)

Okay, that is all fine and good, but where do we get the pixel data from?

We render the objects to an off-screen canvas and then use the `getImageData` method from the `CanvasRenderingContext2D` object obtained from the canvas to get an `ImageData` object which is then used for all this pixel testing goodness. 

Sounds like a lot of work? That's okay because Collision2D handles this stuff for you. All you need to do is create an alpha collider and you are good to go.
