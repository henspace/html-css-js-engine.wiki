The *HCJE* allows simple collision detection by using the [CollisionDetector](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_collisions.CollisionDetector.html) class. The detector can handle simple rectangular collisions but does not allow for the rotation of objects. If you want more sophisticated collision handling, you would probably be better off with another engine. The detector is constructed using [Collider](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_collisions.html#~Collider) objects. These contain a [Sprite](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_sprites.Sprite.html), a [Shrinkage](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_utils.html#~Shrinkage) object which is used to adjust the size of a sprite for collision purposes, and a [notifyCollision](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_collisions.html#~notifyCollision) callback to call when a collision occurs. 

The detector supports the [AnimationTarget](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_sprites-AnimationTarget.html) interface, so it can be added to an [Animator](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_sprites.Animator.html) to periodically call its `update` method.

The basic usage of the collision detector is as follows:

1. Construct the `CollisionDetector`.
1. Add the targets that are to be checked.
1. Add the `CollisionDetector` to an `Animator`

> [!IMPORTANT]
> The collision detector only looks for collisions between the master collider provided in the constructor and the targets. It does not look for collisions between targets.

The following example code shows how the collision detector can be used. The `animator` variable is an instance of the [Animator](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_sprites.Animator.html) class. The `playerSprite` and `enemySprite` are instances of the [Sprite](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_sprites.Sprite.html) class.

```
const collisionDetector = new hcjeLib.collisions.CollisionDetector({
  sprite: playerSprite, 
  shrinkage: {left: 10, right: 10, top: 10, bottom: 10},
  callback: (masterSprite, targetSprite) => {
    console.log('Master sprite can handle a collision with a target here.');
  }
});

collisionDetector.addTarget({
  sprite: enemySprite
});

animator.addTarget(collisionDetector);
```

> [!NOTE]
> Only the collider passed to the `CollisionDetector` has been provided with `shrinkage` and `callback` properties, but these can also be provided in the collider provided to the `collisionDetector.addTarget` method.

If a `CollisionDetector` finds that a target contains a sprite that has been killed, the target is removed from the list of colliders to be checked.