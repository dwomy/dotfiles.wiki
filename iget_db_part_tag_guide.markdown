## part_tag_guide
パーツとタグガイドのリレーション

```
CREATE TABLE `part_tag_guide` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `part_id` int(11) DEFAULT NULL COMMENT 'Part id',
 `emoji_guide` tinyint(1) NOT NULL DEFAULT '0' COMMENT '絵文字タグガイド',
 `link_guide` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'リンクタグガイド',
 `site_guide` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'サイトタグガイド',
 `color_guide` tinyint(1) NOT NULL DEFAULT '0' COMMENT '色タグガイド',
 `advertisement_guide` tinyint(1) NOT NULL DEFAULT '0' COMMENT '広告タグガイド',
 `user_guide` tinyint(1) NOT NULL DEFAULT '0' COMMENT 'ユーザタグガイド',
 `image_guide` tinyint(1) NOT NULL DEFAULT '0' COMMENT '画像タグガイド',
 `movie_guide` tinyint(1) NOT NULL DEFAULT '0' COMMENT '動画タグガイド',
 `reserve_guide1` tinyint(1) NOT NULL DEFAULT '0' COMMENT '予約タグガイド1',
 `reserve_guide2` tinyint(1) NOT NULL DEFAULT '0' COMMENT '予約タグガイド2',
 PRIMARY KEY (`id`),
 KEY `part_id_idx` (`part_id`),
 CONSTRAINT `part_tag_guide_part_id_part_id` FOREIGN KEY (`part_id`) REFERENCES `part` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
/dev/enterのタグ編集ー＞パーツ編集で表示されるタグガイドを登録するテーブル。
特に気にせず全てのタグガイドを入れる形で問題ない。