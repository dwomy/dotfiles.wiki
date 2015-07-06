## content_recommend
おすすめコンテンツ

```
CREATE TABLE `content_recommend` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `content_id` int(11) unsigned NOT NULL,
 `viewid` smallint(5) NOT NULL DEFAULT '0' COMMENT '表示ID',
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `content_id_idx` (`content_id`),
 KEY `viewid_idx` (`viewid`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```

管理画面のコンテンツタイトル管理のオススメ管理で登録、削除が可能。
フロントエンドでおすすめ動画として表示される。