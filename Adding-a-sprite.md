Sprites will normally be animated and the individual sprite frames extracted from a texture image. We can, however, create simple sprite which are just text boxes. If you're following the [Getting started](getting-started) guide, you will have some code with the following comment in it:

```js
// game code goes here
```

Just below that comment add code to create a text sprite and then position it towards the centre of the game and rotated by 180° (&pi; radians).

```js
const mySprite = hcjeLib.sprites.createTextSprite(gameArea, "HELLO *WORLD*",
  { markdown: true,
    dimensions: {width: 64, height: 64}
  });
mySprite.position = {x: GAME_WIDTH / 2, y: GAME_HEIGHT / 2, angle: Math.PI};
```