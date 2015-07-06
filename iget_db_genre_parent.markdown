## genre_parent
親ジャンル

```
CREATE TABLE `genre_parent` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `name` varchar(128) NOT NULL COMMENT '親ジャンル名',
 `sort_order` int(11) DEFAULT NULL COMMENT '表示順',
 `created` int(10) unsigned NOT NULL COMMENT '作成日時',
 `updated` int(10) unsigned NOT NULL COMMENT '更新日時',
 PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
genreテーブルの親となるレコードが入るテーブル。

ゲーム、コミック同人等が無いことから初期の頃からあるテーブルと考えられる。