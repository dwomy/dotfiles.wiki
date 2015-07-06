## comic_dojin_genre
同人コミックのジャンル

```
CREATE TABLE `comic_dojin_genre` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `viewid` smallint(5) NOT NULL DEFAULT '0' COMMENT '表示ID',
  `name` varchar(128) NOT NULL COMMENT 'コミック同人誌ジャンル名',
  `sort_order` int(11) DEFAULT NULL COMMENT '表示順',
  `del_flg` tinyint(1) NOT NULL DEFAULT '0' COMMENT '削除フラグ',
  `created` int(10) unsigned NOT NULL COMMENT '作成日時',
  `updated` int(10) unsigned NOT NULL COMMENT '更新日時',
  PRIMARY KEY (`id`),
  KEY `id_idx` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=43 DEFAULT CHARSET=utf8
```
ジャンル名として使われていただろうテーブルだが、
現在はtag_categoryテーブルが使用されている。

処理の中には入っているようだが、不必要であれば消しても良いと思われる。
