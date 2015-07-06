## page_tag
ページとタグのリレーション

```
CREATE TABLE `page_tag` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `page_id` int(11) DEFAULT NULL COMMENT 'Page id',
 `tag_id` int(11) NOT NULL COMMENT 'TAG_ID',
 `description` varchar(255) DEFAULT NULL COMMENT '説明',
 `argument` varchar(255) DEFAULT NULL COMMENT '引数',
 PRIMARY KEY (`id`),
 KEY `page_id_idx` (`page_id`),
 KEY `tag_id_idx` (`tag_id`),
 CONSTRAINT `page_tag_page_id_page_id` FOREIGN KEY (`page_id`) REFERENCES `page` (`id`) ON DELETE CASCADE,
 CONSTRAINT `page_tag_tag_id_tag_id` FOREIGN KEY (`tag_id`) REFERENCES `tag` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
作成されたページに対して、タグ（{#tag#}）をひもづけるテーブル。
特に気にせずとも問題ない。