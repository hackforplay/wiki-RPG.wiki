# Bat

- 見た目: コウモリ
- 動き方: `プレイヤー`を追いかけながら攻撃する
- 使い方: いつでも使える
- コード:
```javascript
Assets.bat().then((self) => {
	self.hp = 3;
	self.atk = 1;
	self.locate(7, 5, 'map1');
	self.onbecomedead = () => {
		Hack.score += 1;
	};
	self.onbecomeidle = () => {
		const target = Hack.player;
		if (target) {
			const moveX = 32 * Math.sign(target.mapX - self.mapX);
			const moveY = 32 * Math.sign(target.mapY - self.mapY);
			self.forward = [moveX, moveY];
			self.tl.become('walk').moveBy(moveX, moveY, 30).then(() => {
				Hack.Attack.call(self, self.mapX, self.mapY, self.atk);
			}).become('attack', 20).become('idle');
		}
	};
});
```









