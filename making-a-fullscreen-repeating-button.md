Sometimes you might have a simple game where you want to be able to hold down the spacebar or press down on the screen to perform an action. This could be done with the following code which calls the move function in response to either the spacebar or the `gameArea` being pressed; the `gameArea` variable in this code is an instance of [GameArea](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_domTools.GameArea.html):

```js
  const keyboard = new hcjeLib.device.Keyboard();
  keyboard.addDownListener(" ", {
    callback: () => move(),
    noRepeat: false
  });
  gameArea.addEventListener("pointerdown", () => hcjeLib.device.Keyboard.simulateKeydown(" "));
```

The one serious limitation of this code is that the spacebar will repeat, but _pointerdown_ events do not. To get around this, we can place an invisible [Button](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_domTools.Button.html) over the entire game area.

Remove the `gameArea.addEventListener` line and replace with a button:

```js
new hcjeLib.domTools.Button({
  parentElement: gameArea,
  url: "",
  label: "",
  onClick: () => hcjeLib.device.Keyboard.simulateKeydown(" "),
  className: "cover-gamearea-button",
  interval: hcjeLib.domTools.SIM_KBD_INTERVAL 
});
```

Then add the following styling to your css file:

```css
.cover-gamearea-button {
  border: none;
  height: 100%;
  margin: 0;
  max-width: 100%;
  opacity: 0;
  position: absolute;
  top: 0px;
  width: 100%;
}
```

Tapping or holding down your pointer on the game area should now respond in the same way as pressing the spacebar. It's still not really a jump though. Let's fix that.

# Adding dynamics

To make our sprite more dynamic we need to add a [Dynamics](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_sprites.Dynamics.html) object. This will make the sprite respond to its velocity and acceleration if it is being updated by an [Animator](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_sprites.Animator.html).

Modify the `playGame` function so that just after `mySprite` is created, you add the following line:

```js
mySprite.dynamics = new hcjeLib.sprites.Dynamics();
```

The sprite will now have velocity and acceleration. Now change the `jump` function so that instead of changing the position of the sprite, it gives it a vertical velocity.

```js
function jump(sprite) {
  sprite.dynamics.vy = -200;
}
```
Now when you tap the spacebar, the sprite will move up. Unfortunately, it will keep rising. Let's add some gravity to pull it back down. Modify the jump function:

```js
function jump(sprite) {
  sprite.dynamics.vy = -200;
  sprite.dynamics.ay = 300;
}
```
OK! It's better, but now it will fall off the bottom of the game. When we created the [Dynamics](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_sprites.Dynamics.html) we could have passed a [DynamicLimiter](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_sprites-DynamicsLimiter.html) to the constructor. Let's do that now. 

Above the line in `playGame` where we set the `mySprites.dynamics` property, create a `DynamicLimiter` and then pass it into the constructor of the `Dynamics` object.

```js
  const limiter = {
    limit: (target, dynamics) => {
      let position = target.position;
      const bounds = target.bounds; 
      if (position.y + bounds.height > GAME_DIMENSIONS.height) {
        position.y = GAME_DIMENSIONS.height - bounds.height;
        dynamics.vy = 0;
        dynamics.ay = 0;
      }
    }
  };
  mySprite.dynamics = new hcjeLib.sprites.Dynamics(limiter);
```

The sprite should now stop falling when it hits the bottom of the game area. In a real game you might want to add a bit of bounce of course.

That concludes the getting started tutorial. There are a lot more pages covering other topics that you might like to take a look at.

