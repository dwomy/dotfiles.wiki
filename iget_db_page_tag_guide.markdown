## page_tag_guide
ページとタグガイドのリレーション

```
CREATE TABLE `page_tag_guide` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `page_id` int(11) DEFAULT NULL COMMENT 'Page id',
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
 KEY `page_id_idx` (`page_id`),
 CONSTRAINT `page_tag_guide_page_id_page_id` FOREIGN KEY (`page_id`) REFERENCES `page` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
ページ作成時にガイドを表示させるかどうかを入力し、それを保存するテーブル。
クライアントにどこまで触らせるかを考えてチェックを入れる必要がある。