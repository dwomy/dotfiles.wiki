## game_content_buy
ゲームコンテンツ購入

```
CREATE TABLE `game_content_buy` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `member_id` int(11) NOT NULL COMMENT 'メンバーID',
 `buy_id` varchar(32) NOT NULL COMMENT '購入識別文字列',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```
会員ID、購入識別文字を持っているが、現在は一切使われていないテーブル
存在意味は無い