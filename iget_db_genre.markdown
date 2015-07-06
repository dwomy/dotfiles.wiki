## genre
ジャンル

```
CREATE TABLE `genre` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `viewid` smallint(5) NOT NULL DEFAULT '0' COMMENT '表示ID',
 `parent_id` int(11) DEFAULT NULL COMMENT '親ID',
 `name` varchar(128) NOT NULL COMMENT 'ジャンル名',
 `sort_order` int(11) DEFAULT NULL COMMENT '表示順',
 `del_flg` tinyint(1) NOT NULL DEFAULT '0' COMMENT '削除フラグ',
 `created` int(10) unsigned NOT NULL COMMENT '作成日時',
 `updated` int(10) unsigned NOT NULL COMMENT '更新日時',
 PRIMARY KEY (`id`),
 KEY `id_idx` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

現在はtag_categoryテーブルが使用されている部分が多いが、一部こちらのテーブルも使用されている。
基本的にコメントに書いてあるとおりの動きをする。