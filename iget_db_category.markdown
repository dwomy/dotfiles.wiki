## category
ページのカテゴリー

```
CREATE TABLE `category` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `taxonomy` varchar(32) NOT NULL COMMENT '分類',
  `name` varchar(255) NOT NULL COMMENT '名前',
  `is_default` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'デフォルト',
  `sort_order` int(11) NOT NULL DEFAULT '0' COMMENT '表示順',
  PRIMARY KEY (`id`),
  KEY `taxonomy_index_idx` (`taxonomy`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

管理画面のページ一覧に出てくるカテゴリー
ページ、パーツ、広告、サイトがある
