# minotaur

- 見た目:ミノタウルス（強そうな牛）
- 動き方
  - 常に攻撃を繰り返す
- 使い方:いつでも使える
- コード:
```javascript
Assets.minotaur().then((self) => {
	self.hp = 10;
	self.atk = 1;
	self.locate(7, 5, 'map1');
	self.scale(2, 2);
	self.onbecomeidle = () => {
		self.attack();
	};
});
```


