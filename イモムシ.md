# insect

- 見た目:イモムシ
- 動き方
  - 常に「ターン」して「歩く」動作を繰り返す
  - 倒れたとき、スコアが１増える
- 使い方:いつでも使える
- コード:
```javascript
Assets.insect().then((self) => {
	self.hp = 2;
	self.atk = 1;
	self.locate(7, 5, 'map1');
	self.onbecomeidle = () => {
		self.turn();
		self.walk();
	};
	self.onbecomedead = () => {
		Hack.score += 1;
	};
});
```


