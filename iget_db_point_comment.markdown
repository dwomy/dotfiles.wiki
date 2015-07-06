## point_comment
ポイント当選者コメント

```
CREATE TABLE `point_comment` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `rank` int(11) NOT NULL DEFAULT '0' COMMENT '等',
 `member_id` int(11) DEFAULT NULL COMMENT 'member_id',
 `comment` longtext COMMENT '本文',
 `public_flg` tinyint(1) NOT NULL DEFAULT '1' COMMENT '公開フラグ',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1484 DEFAULT CHARSET=utf8;
```
ポイント抽選に当選した人が書き込んだコメントが入っているテーブル。