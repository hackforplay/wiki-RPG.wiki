# Dragon

- 見た目: ドラゴン
- 動き方: 爆炎を吐き続ける
- 使い方: いつでも使える
- コード:
```javascript
Assets.dragon().then((self) => {
	self.hp = 10;
	self.atk = 1;
	self.locate(7, 5, 'map1');
	self.scale(2, 2);
	self.setFrame('Idle', [10]);
	self.onbecomedead = () => {
		Hack.gameclear();
	};
	self.onenterframe = () => {
		if (game.frame % 3 > 0) return;
		const flame = new RPGObject();
		flame.mod(Hack.assets.explosion);
		flame.collisionFlag = false;

		self.shoot(flame, self.forward, 6);

		const fx = self.forward.x, fy = self.forward.y;
		flame.moveBy(fx * random(64, 96), fy * random(64, 96));
		flame.velocityX += random(-0.99, 1);
		flame.velocityY += random(-0.99, 1);
		flame.scale(random(0.99, 1.5));
		flame.force(-fx * random(0, 0.199), -fy * random(0, 0.199));
		flame.destroy(20);
		flame.ontriggerenter = (event) => {
			if (event.hit !== self) {
				Hack.Attack(event.mapX, event.mapY, self.atk);
			}
		};
	};
});
```









