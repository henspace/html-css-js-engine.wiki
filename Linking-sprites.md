A sprite can be configured to follow another sprite by adding it to a sprites followers. This is achieved by calling the `addFollower` method of the [Sprite](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_sprites.Sprite.html) class.

In the following code a text sprite is created which follows an image sprite. The following objects are presumed to have been previously initialised in the code:

* `gameArea` is the main [GameArea](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_domTools.GameArea.html) instance
* `textureManager` is an instance of [TextureManager](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_sprites.TextureManager.html)
* `animator` is an instance of [Animator](https://henspace.github.io/html-css-js-engine/jsdoc/engine/module-hcje_sprites.Animator.html).

``` js
textureManager.spriteFactory = new hcjeLib.sprites.DomImageSpriteFactory(gameArea);

const sprite = textureManager.createSprite("rocket.png", 
  [{name:"flying", interval: 100, cycleType: hcjeLib.sprites.CycleType.OSCILLATE}]);
sprite.dynamics = new hcjeLib.sprites.Dynamics();

const labelSprite = hcjeLib.sprites.createTextSprite(gameArea, `Rocket`, {
  dimensions: {width: sprite.bounds.width, height: 0},
  markdown: false
});

sprite.addFollower(labelSprite);
animator.addTarget(sprite);
```

> [!IMPORTANT]
> The container for the label sprite is set to the same container, `gameArea` as the textureManager's `spriteFactory`. This is important to ensure the follower is positioned correctly relative to the leading sprite.

> [!IMPORTANT]
> Only the leading sprite is added to the animator. The leading sprite automatically updates its followers.