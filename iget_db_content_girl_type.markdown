## content_girl_type
コンテンツに登場する女の子の情報

```
CREATE TABLE `content_girl_type` (
 `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
 `content_id` int(10) unsigned DEFAULT NULL,
 `age` int(11) DEFAULT NULL,
 `height` int(11) DEFAULT NULL,
 `bust` int(11) DEFAULT NULL,
 `waist` int(11) DEFAULT NULL,
 `hip` int(11) DEFAULT NULL,
 `cup` varchar(10) DEFAULT NULL,
 `created_at` datetime NOT NULL,
 `updated_at` datetime NOT NULL,
 PRIMARY KEY (`id`),
 KEY `content_id_idx` (`content_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```
コンテンツに対する女の子の情報を登録してあるテーブル
リレーションのような命名規則だがそんなことはない

コンテンツに対して1対1となるようだが、コンテンツテーブルに複数出演者がいたとしてもこれは変わらない。
つまり一人分しか登録できない欠陥を抱えたテーブル。